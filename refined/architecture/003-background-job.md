# ADR architecture-003: Background Jobs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-024](../database/024-postgres-job-queue.md) (owner, implementation), [ADR backend-029](../backend/029-background-job.md) (worker implementation), [ADR architecture-002](002-event-driven.md), [ADR architecture-010](010-cron-job.md)

## Context

Some work should not run inside a user request: it is slow (reports, image processing), depends on
unreliable third parties (email, webhooks), can be batched, or must be retried until it succeeds.
Running it in an ad-hoc goroutine after the response loses the work on crash or deploy, gives no
retry, and cannot be observed or scaled.

This ADR records the architectural decision of *when* to use background jobs and *what* properties
they must have. The concrete schema, enqueue/dequeue SQL and worker code live in
[ADR database-024](../database/024-postgres-job-queue.md) and
[ADR backend-029](../backend/029-background-job.md).

## Decision

Background work runs on a **durable Postgres-backed job queue** using `FOR UPDATE SKIP LOCKED`
(canonical decision, owner [ADR database-024](../database/024-postgres-job-queue.md)). Jobs are
enqueued **in the same transaction** as the business change that requires them (transactional
outbox semantics), and processed by a pool of workers that can be scaled horizontally.

### When to use a background job

- The caller does not need the result to complete its response.
- The work takes longer than our request latency budget, or calls a slow/unreliable dependency.
- The work must be retried until it succeeds, or scheduled for later (`run_at`).
- The work fans out (one request → many tasks) or benefits from batching.

Use a request/reply call instead when the user needs the result immediately; use streaming
([ADR architecture-004](004-streaming.md)) for continuous high-volume data rather than discrete jobs.

### Rules

1. **Durable by default.** Jobs MUST be persisted in Postgres. In-memory channels/goroutines MAY only
   be used for best-effort work whose loss is acceptable (e.g. warming a local cache), never for
   business side effects.
2. **Transactional enqueue.** A job caused by a state change MUST be inserted in the same
   transaction as that change. No "commit, then enqueue".
3. **Idempotent handlers.** Delivery is at-least-once. Handlers MUST be safe to run twice; use the
   job's `external_id` (unique among active jobs; `ErrJobExists` on conflict) to prevent duplicate
   enqueues, and an idempotency key for external calls.
4. **Separate queues, no priorities.** Isolate workloads with named queues and dedicated worker
   pools instead of priority levels (prevents starvation; see database-024).
5. **Retries** use exponential backoff with jitter up to `max_attempts` (default 5). Only
   retryable errors are retried (timeouts, connection errors, 429/5xx); for permanent errors the
   handler returns a wrapped `ErrPermanent` and the job fails immediately. Exhausted jobs stay in
   the `failed` state (dead letter) and can be replayed manually.
6. **Timeouts.** Every job runs with a context deadline; every outbound call inside it has its own
   deadline ([ADR golang-007](../golang/007-timeouts.md)).
7. **Stuck job recovery.** Jobs hold a lease; long handlers heartbeat to extend it, and a reaper
   returns jobs with an expired lease (crashed worker) to `pending`.
8. **Graceful shutdown.** Workers stop claiming new jobs on SIGTERM and finish (or release) the jobs
   in flight before exiting.
9. **Small payloads.** Payloads carry IDs and parameters, not large documents; handlers load current
   state when they run.
10. **Observability.** Export queue depth, job age (oldest pending), throughput, failure rate and
    duration per queue/job type (RED, see [ADR backend-026](../backend/026-red-monitoring.md)); log
    with `job_id`, `job_type` and the originating `request_id`.

### Sketch

```go
// Enqueue inside the business transaction (API from ADR database-024).
func (g *signupGateway) CreateUser(ctx context.Context, u User) error {
	tx, err := g.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	if err := insertUser(ctx, tx, u); err != nil {
		return fmt.Errorf("insert user: %w", err)
	}
	if _, err := jobs.Enqueue(ctx, tx, "send_welcome_email",
		map[string]any{"userId": u.ID},
		jobs.Options{Queue: "emails", ExternalID: "welcome-email:" + u.ID}, // dedupe key
	); err != nil {
		return fmt.Errorf("enqueue welcome email: %w", err)
	}
	return tx.Commit()
}
```

```sql
-- Claiming work (simplified; full version in database-024)
SELECT id, job_type, payload
FROM jobs
WHERE queue_name = $1 AND status = 'pending' AND run_at <= now()
ORDER BY run_at, id
LIMIT $2
FOR UPDATE SKIP LOCKED;
```

## Consequences

### Positive

- No work is lost on crash or deploy; jobs and data are consistent (one database, one transaction).
- No extra infrastructure to operate; scaling is "add workers".
- Built-in retries, dead letter and audit trail.

### Negative / Trade-offs

- Adds load to the primary database; very high throughput (thousands of jobs/s sustained) may
  require a dedicated broker later — revisit with measurements.
- Polling adds a small latency (mitigated with `LISTEN/NOTIFY`).
- Handlers must be written idempotently.

## Alternatives Considered

- **Fire-and-forget goroutines** — lose work on crash, no retries. Rejected for business work.
- **Redis/RabbitMQ/SQS queues** — extra infrastructure and dual-write consistency problems;
  reconsider only when Postgres throughput is proven insufficient.
- **Priority queues** — risk starvation; replaced by separate queues.
