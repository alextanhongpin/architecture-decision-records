# ADR database-017: Deferred Computation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Uses the job queue of [ADR database-024](024-postgres-job-queue.md) (background-job canonical); related [ADR database-019](019-update.md), [ADR database-011](011-idempotency.md)

## Context

Some derived values are too expensive or too slow to compute inside a user request: sentiment
scores, image variants, enrichment from third-party APIs, recommendations, aggregates. They
depend on source data that keeps changing, so we need to:

- know which rows are stale (source changed since the last computation);
- run the computation asynchronously, with retries, without blocking the write;
- never let an old computation overwrite the result for newer data;
- recompute on demand (backfills, algorithm changes) and see progress.

The original draft built its own `computation_queue` table and worker. That duplicated the
canonical Postgres job queue and had defects:

- retries were set to status `retrying`, but the worker only selected `pending`, so retries never
  ran;
- rows stuck in `processing` after a crash were never recovered;
- a result computed from old content could overwrite the score for newer content;
- the trigger bumped `content_modified_at` on *every* update, even when the content had not
  changed;
- the cleanup query passed `%d` placeholders to `ExecContext` without formatting them.

This version keeps the tracking-column design and delegates queueing to
[ADR database-024](024-postgres-job-queue.md).

## Decision

Each deferred computation is described by **tracking columns on the source table**: an input
fingerprint, the fingerprint the current result was computed from, the result and a status.
When the input changes, we **enqueue a job on the canonical `jobs` table in the same
transaction**, deduplicated by `external_id`. The worker computes and **writes the result with a
compare-and-set on the input fingerprint**, so stale results are discarded. A periodic
**sweeper** re-enqueues anything still stale, as a safety net and for backfills.

### Rules

- **Tracking columns.** For a computation `<c>` the source table MUST have:
  - `<c>_input_hash` (hash of exactly the inputs the computation reads), maintained on write;
  - `<c>_computed_hash` (the input hash the stored result corresponds to);
  - `<c>_computed_at`, `<c>_status` (`pending | done | failed`) and the result column(s).

  A row is stale when `<c>_computed_hash IS DISTINCT FROM <c>_input_hash`.
- **Detect real changes only.** The input hash MUST be recomputed only from the relevant
  columns, so unrelated updates do not trigger work. We maintain it with a `BEFORE INSERT OR
  UPDATE OF <inputs>` trigger (or in the repository) and compare `OLD` and `NEW` hashes.
- **Enqueue.** When the hash changes, enqueue job type `compute_<c>` with payload
  `{"table": ..., "id": ...}` and `external_id = '<c>:<table>:<id>'`.
  - The active-job uniqueness of [ADR database-024](024-postgres-job-queue.md) collapses bursts
    of edits into one pending job.
  - The worker always reads the *latest* input, so this is safe.
- **Compute.** The handler loads the row and the current `input_hash`, calls the expensive
  function *outside* any transaction, then writes the result with
  `WHERE id = $id AND <c>_input_hash = $hash_read`.
  - Zero rows affected means the input changed meanwhile. The result is dropped, and the job
    already queued for the newer input will handle it.
- **Failure.** Retries, backoff, leases and dead letters come from the job queue. When the job
  fails permanently, the handler (or a `failed` hook) sets `<c>_status = 'failed'` so the UI can
  show it.
- **Sweeper.** An hourly job enqueues stale rows in keyset-paginated batches:
  - rows that are stale;
  - rows `pending` for longer than the queue SLO;
  - when `max_age` is configured, rows computed longer ago than that.

  It is also how we backfill after an algorithm change: bump the algorithm version included in
  the hash input.
- **Idempotency.** Handlers MUST be safe to run twice. The compare-and-set makes the write
  idempotent; external side effects use [ADR database-011](011-idempotency.md) keys.
- **History (optional).** When results must be audited or compared across algorithm versions,
  append to `computation_history` in the same transaction as the result write.

### Schema

```sql
CREATE TABLE articles (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title                TEXT NOT NULL,
    content              TEXT NOT NULL,

    sentiment_input_hash    TEXT NOT NULL,
    sentiment_computed_hash TEXT,
    sentiment_computed_at   TIMESTAMPTZ,
    sentiment_status        TEXT NOT NULL DEFAULT 'pending'
                            CHECK (sentiment_status IN ('pending', 'done', 'failed')),
    sentiment_score         NUMERIC(3,2) CHECK (sentiment_score BETWEEN -1 AND 1),

    version              BIGINT NOT NULL DEFAULT 1,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Sweeper path: only stale rows are indexed.
CREATE INDEX idx_articles_sentiment_stale ON articles (id)
    WHERE sentiment_computed_hash IS DISTINCT FROM sentiment_input_hash;

CREATE FUNCTION articles_sentiment_track() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE
    -- 'v2' = algorithm version; bump it to recompute everything.
    new_hash TEXT := md5('v2:' || NEW.title || E'\x1f' || NEW.content);
BEGIN
    IF TG_OP = 'INSERT' OR new_hash IS DISTINCT FROM OLD.sentiment_input_hash THEN
        NEW.sentiment_input_hash := new_hash;
        NEW.sentiment_status     := 'pending';
        INSERT INTO jobs (queue_name, job_type, payload, external_id)
        VALUES ('computations', 'compute_sentiment',
                jsonb_build_object('table', 'articles', 'id', NEW.id),
                'sentiment:articles:' || NEW.id)
        ON CONFLICT (external_id)
            WHERE external_id IS NOT NULL AND status IN ('pending', 'processing')
        DO NOTHING;
    END IF;
    RETURN NEW;
END $$;

CREATE TRIGGER trg_articles_sentiment_track
    BEFORE INSERT OR UPDATE OF title, content ON articles
    FOR EACH ROW EXECUTE FUNCTION articles_sentiment_track();

-- Optional audit of results
CREATE TABLE computation_history (
    id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name         TEXT NOT NULL,
    record_id          TEXT NOT NULL,
    computation        TEXT NOT NULL,
    input_hash         TEXT NOT NULL,
    result             JSONB NOT NULL,
    duration_ms        INTEGER NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

A trigger keeps tracking correct for every writer, including scripts and migrations. Teams that
prefer explicit code MAY compute the hash and call `jobs.Enqueue(ctx, tx, ...)` in the
repository instead. They must then do it on every write path.

### Handler (essential code)

```go
package sentiment

type Payload struct {
	Table string `json:"table"`
	ID    string `json:"id"`
}

func (h *Handler) Handle(ctx context.Context, job jobs.Job) error {
	var p Payload
	if err := json.Unmarshal(job.Payload, &p); err != nil {
		return fmt.Errorf("decode payload: %w: %w", jobs.ErrPermanent, err)
	}

	var content, inputHash string
	err := h.db.QueryRowContext(ctx,
		`SELECT title || E'\n' || content, sentiment_input_hash FROM articles WHERE id = $1`,
		p.ID).Scan(&content, &inputHash)
	if errors.Is(err, sql.ErrNoRows) {
		return nil // article deleted; nothing to do
	}
	if err != nil {
		return fmt.Errorf("load article %s: %w", p.ID, err)
	}

	start := time.Now()
	score, err := h.analyzer.Score(ctx, content) // slow external call, no transaction open
	if err != nil {
		return fmt.Errorf("score article %s: %w", p.ID, err) // retried by the queue
	}

	res, err := h.db.ExecContext(ctx, `
		UPDATE articles
		SET sentiment_score = $1, sentiment_computed_hash = $2,
		    sentiment_computed_at = now(), sentiment_status = 'done'
		WHERE id = $3 AND sentiment_input_hash = $2`,
		score, inputHash, p.ID)
	if err != nil {
		return fmt.Errorf("store sentiment %s: %w", p.ID, err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		h.metrics.staleResults.Inc() // input changed meanwhile; newer job will recompute
		return nil
	}
	h.metrics.duration.Observe(time.Since(start).Seconds())
	return nil
}
```

The result write deliberately does not bump `version`. Derived columns are not part of the
user-editable aggregate. The compare-and-set on the input hash is the concurrency control here,
and a user edit in flight does not conflict with it.

### Sweeper

```sql
-- $1 = last id of the previous batch, $2 = batch size
INSERT INTO jobs (queue_name, job_type, payload, external_id)
SELECT 'computations', 'compute_sentiment',
       jsonb_build_object('table', 'articles', 'id', a.id),
       'sentiment:articles:' || a.id
FROM articles a
WHERE a.sentiment_computed_hash IS DISTINCT FROM a.sentiment_input_hash
  AND a.id > $1
ORDER BY a.id
LIMIT $2
ON CONFLICT (external_id) WHERE external_id IS NOT NULL AND status IN ('pending', 'processing')
DO NOTHING;
```

### Monitoring

- `deferred_stale_rows{computation}`: count from the partial index. Alert when it grows for longer
  than the SLO.
- Queue metrics of the `computations` queue (depth, oldest pending age, failures) come from
  [ADR database-024](024-postgres-job-queue.md).
- `deferred_stale_results_total{computation}`: high values mean inputs change faster than we
  compute. Consider debouncing with a `run_at` delay on enqueue.

## Consequences

### Positive

- User writes stay fast. Expensive work runs asynchronously with retries and recovery inherited
  from the canonical queue.
- Correctness under concurrency: a result is stored only if it matches the current input.
- Bursts of edits collapse into one job, and unrelated updates trigger nothing.
- Staleness can be queried directly (partial index), which makes backfills and dashboards simple.

### Negative / Trade-offs

- Derived values are eventually consistent; readers must handle `pending`/`failed`.
- Tracking columns and a trigger per computation add schema surface.
- Triggers hide behavior from application code and must be documented in the table's design
  record ([ADR database-009](009-database-design-record.md)).
- A computation that is slower than the edit rate can starve until edits pause. Debouncing helps.

## Alternatives Considered

- **Dedicated `computation_queue` table (original draft):** duplicates the job queue. Rejected
  in favor of [ADR database-024](024-postgres-job-queue.md).
- **Timestamp comparison (`content_modified_at > processed_at`):** works but is sensitive to
  clock and transaction timing and fires on irrelevant updates. A content hash is exact.
- **Synchronous computation in the request:** simplest, but couples latency and availability
  to the slow dependency.
- **Materialized views:** good for SQL-only aggregates, not for external API calls or
  per-row incremental work.
