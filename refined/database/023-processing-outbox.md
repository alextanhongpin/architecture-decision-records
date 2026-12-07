# ADR database-023: Processing the Transactional Outbox

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Aligns with [ADR database-024](024-postgres-job-queue.md) (background-job canonical) and [ADR golang-022](../golang/022-outbox-pattern.md) (Go outbox API); related [ADR database-022](022-independent-schema.md), [ADR database-011](011-idempotency.md)

## Context

The transactional outbox is our canonical way to publish events. A service writes its business
change and an `outbox_events` row in the same transaction, and a relay later delivers the row to
a broker or to consumers. [ADR golang-022](../golang/022-outbox-pattern.md) defines the Go API
and table. This ADR decides how the rows are *processed*:

- ordered vs. unordered;
- single vs. multiple workers;
- delivery guarantees;
- batching and polling;
- cleanup and monitoring.

The original was a survey without a status, decision or consequences, and its code had defects:

- It declared an index inline in `CREATE TABLE` (MySQL syntax, invalid in PostgreSQL).
- "Ordered processing" used `SKIP LOCKED` with several workers, which does not preserve order.
- It ran `FOR UPDATE SKIP LOCKED` outside a transaction, where locks are released immediately.
- It "partitioned by aggregate" using `MOD(epoch(created_at), n)`, which partitions by time.
- It used `break` inside `select`, which does not leave the loop.
- It used an in-memory map as the idempotency store, and the deprecated `net.Error.Temporary()`.
- It contradicted itself on deleting processed rows versus marking them `processed`.

## Decision

The outbox relay processes `outbox_events` with the same claim-and-lease mechanics as the job
queue ([ADR database-024](024-postgres-job-queue.md)). Delivery is **at-least-once**. Ordering is
guaranteed **per aggregate**, never globally. Batches are claimed with `FOR UPDATE SKIP LOCKED`
in a single statement. Consumers deduplicate by event `id`.

### Rules

- **Table.** We use the `outbox_events` table of [ADR golang-022](../golang/022-outbox-pattern.md)
  (`id UUID`, `aggregate_type`, `aggregate_id`, `event_type`, `event_data JSONB`, `metadata JSONB`,
  `status`, `retry_count`, `max_retries`, `last_error`, `next_retry_at`, `published_at`), with
  statuses `pending | published | failed | dead_letter`. This ADR adds three columns:
  - `seq BIGINT GENERATED ALWAYS AS IDENTITY`: commit-independent tie-breaker for ordering;
  - `locked_by TEXT` and `locked_until TIMESTAMPTZ`: the lease.
- **Event IDs.** `id` SHOULD be a UUIDv7, so IDs are also roughly time-ordered for consumers.
- **Writing.** The event row MUST be inserted in the same transaction as the business change.
  Services MUST NOT also publish directly after commit ("belt and braces" dual writes). The relay
  is the only publisher.
- **Claiming.**
  - A relay claims up to N due events (`status IN ('pending','failed') AND coalesce(next_retry_at,
    now()) <= now()`) with one `UPDATE ... WHERE id IN (SELECT ... FOR UPDATE SKIP LOCKED)`
    statement that sets the lease (default 60 s).
  - Publishing happens outside any transaction. Completion is fenced on `locked_by`, as in
    database-024.
- **Ordering.**
  - Unordered delivery is the default.
  - When consumers need order per aggregate, the claim only picks an event whose aggregate has
    no earlier unpublished event (head-of-line by `seq`), the same rule as `ordering_key` in
    database-024.
  - Global ordering is not offered. It would force a single worker and does not survive retries.
- **Parallelism.** Any number of relay instances may run. Per-aggregate ordering is preserved by
  the head-of-line rule, not by assigning partitions to workers. If a broker partition key is
  needed, it is `aggregate_type:aggregate_id`.
- **Retries and dead letters.** On failure, `retry_count + 1`, `next_retry_at = now() +
  min(2^retry_count s, 15 min) ± jitter`, `status = 'failed'`. When `retry_count >= max_retries`,
  set `status = 'dead_letter'` and alert. Replay resets `status = 'pending'`, `retry_count = 0`.
  A dead-lettered event blocks later events of the same aggregate when ordering is on. That is
  intended, and the alert says so.
- **Errors.** Retryable means timeouts, `context.DeadlineExceeded`, connection errors, and broker
  or HTTP 5xx/429. Anything else (serialization, 4xx, unknown event type) dead-letters immediately.
  Classification uses `errors.Is/As` on typed errors, not `Temporary()`.
- **Consumers.** Every event carries `id`, `event_type`, `aggregate_type`, `aggregate_id`,
  `occurredAt` and `requestId`/`traceparent` from `metadata`. Consumers MUST be idempotent,
  recording processed event IDs in a durable `processed_events (consumer, event_id)` table in the
  same transaction as their side effect. An in-memory set is not sufficient.
- **Cleanup.** Published events are deleted after 7 days by a batched job, or the table is
  partitioned by `created_at` and partitions are dropped. Dead letters are kept until resolved.
- **Wake-up.** The relay uses `LISTEN outbox_events` (trigger on insert) plus polling with backoff
  (50 ms → 2 s), like database-024.

### Schema additions and statements

```sql
-- Additions to the golang-022 table
ALTER TABLE outbox_events
    ADD COLUMN seq          BIGINT GENERATED ALWAYS AS IDENTITY,
    ADD COLUMN locked_by    TEXT,
    ADD COLUMN locked_until TIMESTAMPTZ;

CREATE INDEX idx_outbox_due ON outbox_events (coalesce(next_retry_at, created_at), seq)
    WHERE status IN ('pending', 'failed');
CREATE INDEX idx_outbox_aggregate_unpublished ON outbox_events (aggregate_type, aggregate_id, seq)
    WHERE status IN ('pending', 'failed', 'dead_letter');
CREATE INDEX idx_outbox_lease ON outbox_events (locked_until) WHERE locked_by IS NOT NULL;

CREATE TABLE processed_events (           -- in each consumer's own schema
    consumer     TEXT NOT NULL,
    event_id     UUID NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer, event_id)
);
```

```sql
-- Claim (ordered per aggregate). $1 batch size, $2 relay id, $3 lease
UPDATE outbox_events e
SET locked_by = $2, locked_until = now() + $3::interval
WHERE e.id IN (
    SELECT c.id
    FROM outbox_events c
    WHERE c.status IN ('pending', 'failed')
      AND coalesce(c.next_retry_at, c.created_at) <= now()
      AND (c.locked_until IS NULL OR c.locked_until < now())        -- expired leases are reclaimable
      AND NOT EXISTS (
            SELECT 1 FROM outbox_events p
            WHERE p.aggregate_type = c.aggregate_type
              AND p.aggregate_id   = c.aggregate_id
              AND p.seq < c.seq
              AND p.status IN ('pending', 'failed', 'dead_letter'))
    ORDER BY c.seq
    LIMIT $1
    FOR UPDATE SKIP LOCKED)
RETURNING e.id, e.aggregate_type, e.aggregate_id, e.event_type, e.event_data, e.metadata,
          e.retry_count, e.max_retries, e.created_at;

-- Unordered relays drop the NOT EXISTS clause.

-- Mark published (fenced)
UPDATE outbox_events
SET status = 'published', published_at = now(), locked_by = NULL, locked_until = NULL
WHERE id = $1 AND locked_by = $2;

-- Mark failed / dead letter (fenced). $3 error, $4 next_retry_at, $5 permanent
UPDATE outbox_events
SET retry_count   = retry_count + 1,
    status        = CASE WHEN $5 OR retry_count + 1 >= max_retries THEN 'dead_letter' ELSE 'failed' END,
    next_retry_at = $4,
    last_error    = $3,
    locked_by = NULL, locked_until = NULL
WHERE id = $1 AND locked_by = $2;
```

Here the lease lives on the row itself (`locked_until`) instead of in a `processing` status. That
keeps golang-022's status set unchanged, and an expired lease is simply claimable again, with no
reaper.

### Relay loop (essential code)

```go
func (r *Relay) Run(ctx context.Context) error {
	idle := 50 * time.Millisecond
	for {
		events, err := r.claim(ctx, r.batchSize)
		if err != nil {
			r.logger.ErrorContext(ctx, "claim outbox events", "error", err)
		}

		// Ordered mode: events of one aggregate are never claimed together (head-of-line),
		// so the batch can be published concurrently with a bounded pool.
		g, gctx := errgroup.WithContext(ctx)
		g.SetLimit(r.concurrency)
		for _, e := range events {
			g.Go(func() error {
				r.publishOne(gctx, e)
				return nil
			})
		}
		_ = g.Wait()

		if len(events) > 0 {
			idle = 50 * time.Millisecond
			continue
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-r.wake:
		case <-time.After(idle):
			idle = min(idle*2, 2*time.Second)
		}
	}
}

func (r *Relay) publishOne(ctx context.Context, e Event) {
	pctx, cancel := context.WithTimeout(ctx, r.publishTimeout)
	defer cancel()

	err := r.publisher.Publish(pctx, e) // broker message id = e.ID for broker-side dedupe
	if err == nil {
		if err := r.markPublished(ctx, e.ID); err != nil {
			r.logger.WarnContext(ctx, "mark outbox event published", "event_id", e.ID, "error", err)
		}
		return
	}
	permanent := !isRetryable(err)
	next := time.Now().Add(backoff(e.RetryCount))
	if mErr := r.markFailed(ctx, e.ID, err, next, permanent); mErr != nil {
		err = errors.Join(err, mErr)
	}
	r.logger.ErrorContext(ctx, "publish outbox event", "event_id", e.ID,
		"event_type", e.EventType, "retry_count", e.RetryCount+1, "permanent", permanent, "error", err)
}

func isRetryable(err error) bool {
	if errors.Is(err, context.DeadlineExceeded) || errors.Is(err, ErrBrokerUnavailable) {
		return true
	}
	var netErr net.Error
	if errors.As(err, &netErr) && netErr.Timeout() {
		return true
	}
	var httpErr *HTTPError
	return errors.As(err, &httpErr) && (httpErr.StatusCode >= 500 || httpErr.StatusCode == 429)
}
```

### Consumer idempotency

```go
func (c *Consumer) Handle(ctx context.Context, e Event) error {
	return c.tx.WithTx(ctx, func(tx *sql.Tx) error {
		res, err := tx.ExecContext(ctx,
			`INSERT INTO processed_events (consumer, event_id) VALUES ($1, $2) ON CONFLICT DO NOTHING`,
			c.name, e.ID)
		if err != nil {
			return fmt.Errorf("record event %s: %w", e.ID, err)
		}
		if n, _ := res.RowsAffected(); n == 0 {
			return nil // duplicate delivery
		}
		return c.apply(ctx, tx, e) // side effect in the same transaction
	})
}
```

### Monitoring

- `outbox_pending_events` and `outbox_oldest_pending_age_seconds`, the primary health signal.
  Alert when it exceeds 1 minute for 5 minutes.
- `outbox_published_total{event_type}`, `outbox_failures_total{event_type,permanent}` and
  `outbox_dead_letter_events`. Any non-zero dead-letter count is an alert, because it may be
  blocking an aggregate.
- `outbox_publish_duration_seconds` histogram.
- Readiness ([ADR backend-005](../backend/005-use-healthcheck.md)) does *not* depend on outbox lag.
  A lagging relay must not take the API out of rotation.

## Consequences

### Positive

- Events are published if and only if the business transaction commits, with no dual writes.
- Horizontal relay scaling with per-aggregate ordering and no partition coordination.
- Crashed relays recover automatically through lease expiry. Duplicates are handled by consumers
  through a durable dedupe table.
- One mental model and almost the same SQL as the job queue.

### Negative / Trade-offs

- At-least-once delivery: consumers must implement deduplication.
- The head-of-line rule means one stuck event blocks later events of that aggregate until it is
  replayed or resolved.
- The outbox adds write and vacuum load on the primary. Cleanup is mandatory.
- Polling plus `LISTEN` adds a dedicated connection per relay process.

## Alternatives Considered

- **Global FIFO with a single worker:** simple ordering but no scaling and no fault isolation.
  Rejected.
- **Partition assignment by `hash(aggregate_id) % workers`:** preserves order but needs
  membership/rebalancing logic. The head-of-line query gives the same guarantee without
  coordination.
- **Log-based CDC (Debezium reading WAL):** no polling and strict commit order, but more
  infrastructure. It is the escalation path when relay throughput is insufficient.
- **Publishing directly after commit:** loses events on crash between commit and publish.
  Rejected.
