# ADR architecture-016: Storing Page Views

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-004](004-streaming.md), [ADR architecture-010](010-cron-job.md), [ADR backend-035](../backend/035-redis-naming.md)

## Context

We need to count page views at high write volume (thousands per second at peak) and serve analytics:
views per page per day (minimum granularity), top pages, trends, and near-real-time counts for today.
Raw events are only useful for a short time; older data can be kept as daily and monthly summaries.

Writing one row per view synchronously in the request path would overload the database and add
latency; storing everything raw forever is wasteful. The original draft also had correctness bugs
(hour 0 aggregates written to the daily table, a batch slice reused while goroutines were still
reading it, raw IPs stored indefinitely, unique counts summed across days).

## Decision

We use a **tiered pipeline**:

1. **Ingest:** the request handler pushes the view into a bounded in-process buffer and returns
   immediately (fire-and-forget is acceptable: page views are analytics, and small loss on crash is
   tolerated). A flusher writes batches every 5 s or 1 000 events.
2. **Real-time counters:** Redis `INCR` for today's per-page counts and HyperLogLog (`PFADD`) for
   today's unique visitors, keys with TTLs.
3. **Durable aggregates:** each batch upserts hourly and daily aggregate rows in Postgres
   (`views = views + excluded.views`).
4. **Raw events (optional, short retention):** a monthly-partitioned `pageviews` table kept for 90
   days for ad-hoc analysis; old partitions are dropped, not deleted row by row.
5. **Compaction:** a scheduled job ([ADR architecture-010](010-cron-job.md)) rolls daily aggregates
   older than 13 months into monthly summaries and closes the HyperLogLog for the previous day into
   `unique_views`.

### Rules

1. **Never block the request** on page-view storage; the buffer is bounded and drops (counting
   `pageviews_dropped_total`) when full.
2. **Batches are immutable once flushed**: the flusher hands off a fresh slice; it does not reuse
   the backing array while a writer may still read it.
3. **Separate code paths for hourly and daily aggregates** — never infer granularity from
   `hour == 0`.
4. **Time buckets are computed in UTC** (`t.UTC().Truncate(time.Hour)`, `DATE(t AT TIME ZONE 'UTC')`).
5. **Unique counts are not additive.** Daily unique views come from that day's HyperLogLog; weekly or
   monthly uniques require their own HLL (or `PFMERGE` of daily HLLs kept for that period), never
   the sum of daily uniques.
6. **Privacy.** IP addresses are not stored raw; visitor identity for uniqueness is a salted hash of
   user ID or anonymous ID (salt rotated daily), and raw events are retained at most 90 days.
7. **Redis keys** follow `<env>:<service>:<entity>:<id>[:<attr>]` with a TTL on every key
   ([ADR backend-035](../backend/035-redis-naming.md)), e.g. `prod:web:pageviews:<pageId>:2026-12-06`.
8. **Redis is a cache of today's numbers**, not a source of truth; queries for completed days read
   Postgres.
9. At much higher volume, swap the Postgres aggregate tier for a columnar store (ClickHouse) behind
   the same query interface.

### Schema

```sql
CREATE TABLE pageview_hourly (
    page_id     TEXT        NOT NULL,
    hour        TIMESTAMPTZ NOT NULL,          -- UTC hour start
    views       BIGINT      NOT NULL DEFAULT 0,
    PRIMARY KEY (page_id, hour)
);

CREATE TABLE pageview_daily (
    page_id      TEXT   NOT NULL,
    day          DATE   NOT NULL,              -- UTC day
    views        BIGINT NOT NULL DEFAULT 0,
    unique_views BIGINT,                       -- filled when the day is closed
    PRIMARY KEY (page_id, day)
);
CREATE INDEX idx_pageview_daily_day ON pageview_daily (day);

CREATE TABLE pageview_monthly (
    page_id      TEXT   NOT NULL,
    month        DATE   NOT NULL,              -- first day of month
    views        BIGINT NOT NULL,
    unique_views BIGINT,
    PRIMARY KEY (page_id, month)
);

-- Optional raw events, 90-day retention, partitions created ahead by a scheduled job
CREATE TABLE pageviews (
    page_id      TEXT        NOT NULL,
    visitor_hash TEXT        NOT NULL,
    referrer     TEXT,
    occurred_at  TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (occurred_at);
```

### Buffer and flusher

```go
type PageView struct {
	PageID      string
	VisitorHash string
	OccurredAt  time.Time
}

func (s *Recorder) Record(pv PageView) {
	select {
	case s.buf <- pv:
	default:
		s.metrics.Dropped.Inc() // never block the request
	}
}

func (s *Recorder) run(ctx context.Context) {
	ticker := time.NewTicker(5 * time.Second)
	defer ticker.Stop()
	batch := make([]PageView, 0, 1000)
	flush := func() {
		if len(batch) == 0 {
			return
		}
		if err := s.flush(ctx, batch); err != nil {
			slog.ErrorContext(ctx, "flush pageviews", "count", len(batch), "error", err)
		}
		batch = make([]PageView, 0, 1000) // fresh slice: never reuse a flushed batch
	}
	for {
		select {
		case pv := <-s.buf:
			batch = append(batch, pv)
			if len(batch) == cap(batch) {
				flush()
			}
		case <-ticker.C:
			flush()
		case <-ctx.Done():
			flush() // drain on shutdown
			return
		}
	}
}
```

### Aggregation and upsert

```go
func (s *Recorder) flush(ctx context.Context, batch []PageView) error {
	type hourKey struct{ page string; hour time.Time }
	type dayKey struct{ page string; day time.Time }
	hourly := map[hourKey]int64{}
	daily := map[dayKey]int64{}
	for _, pv := range batch {
		t := pv.OccurredAt.UTC()
		hourly[hourKey{pv.PageID, t.Truncate(time.Hour)}]++
		daily[dayKey{pv.PageID, t.Truncate(24 * time.Hour)}]++
	}

	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()
	for k, n := range hourly {
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO pageview_hourly (page_id, hour, views) VALUES ($1, $2, $3)
			ON CONFLICT (page_id, hour) DO UPDATE SET views = pageview_hourly.views + EXCLUDED.views`,
			k.page, k.hour, n); err != nil {
			return fmt.Errorf("upsert hourly: %w", err)
		}
	}
	for k, n := range daily {
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO pageview_daily (page_id, day, views) VALUES ($1, $2, $3)
			ON CONFLICT (page_id, day) DO UPDATE SET views = pageview_daily.views + EXCLUDED.views`,
			k.page, k.day, n); err != nil {
			return fmt.Errorf("upsert daily: %w", err)
		}
	}
	return tx.Commit()
}
```

### Queries

```sql
-- Top pages in a date range
SELECT page_id, SUM(views) AS views
FROM pageview_daily
WHERE day BETWEEN $1 AND $2
GROUP BY page_id
ORDER BY views DESC
LIMIT $3;

-- Trend for one page
SELECT day, views FROM pageview_daily WHERE page_id = $1 AND day >= $2 ORDER BY day;
```

All range queries, including ones that cover today, read Postgres (today's row is at most one flush
interval behind). Redis is only read by "live" widgets that show today's count and unique visitors.

## Consequences

### Positive

- Request latency is unaffected; database writes are batched.
- Queries hit small, pre-aggregated tables; old data shrinks to monthly rows.
- Clear privacy and retention boundaries.

### Negative / Trade-offs

- Up to one flush interval of views can be lost on a crash (accepted for analytics).
- Counts are eventually consistent (seconds behind).
- Unique visitor counts are approximate (HLL, ~0.8% error) and only available at the granularities
  we keep HLLs for.

## Alternatives Considered

- **Row per view in Postgres, synchronous** — too many writes, adds latency.
- **Redis as the only store** — volatile, memory-bound, poor for historical queries.
- **ClickHouse/time-series DB from day one** — operationally heavier than needed at current volume;
  the designated next step.
