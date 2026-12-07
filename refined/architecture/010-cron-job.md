# ADR architecture-010: Cron Jobs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-003](003-background-job.md), [ADR database-024](../database/024-postgres-job-queue.md) (owner, implementation), [ADR backend-029](../backend/029-background-job.md), [ADR architecture-015](015-storing-state.md)

## Context

Cron jobs run work at specific times, once or on a recurring schedule: cleanups, reports, cache
warming, leaderboard recalculation, billing runs. Running an idempotent job is easy. The hard cases
are:

- **Multiple replicas.** Every instance of the app runs the same in-process scheduler, so the job
  fires N times.
- **Non-idempotent work.** State transitions, payments or emails must not run twice for the same
  period.
- **Failures and missed runs.** A deploy or crash during the scheduled minute silently skips the
  run, and nobody notices.

The original draft solved replicas with a Redis `SETNX` lock renewed by `EXPIRE`. That renewal does
not check ownership, so a node that lost its lock (GC pause, network partition) keeps extending a
lock now held by another node, and both run. It also introduced a separate message queue, against
our canonical Postgres job queue.

## Decision

A cron schedule only **enqueues** a job; the Postgres job queue
([ADR architecture-003](003-background-job.md), owner
[ADR database-024](../database/024-postgres-job-queue.md)) **executes** it. Each scheduled
occurrence is claimed exactly once through a `cron_runs` row keyed by `(job_name, slot)`, inserted in
the same transaction as the job, so duplicate schedulers cannot create duplicate runs and execution gets the queue's retries, timeouts, dead letter and observability for
free.

### Rules

1. **Claim the slot, then enqueue.** For each occurrence, insert `(job_name, slot)` into
   `cron_runs` with `ON CONFLICT DO NOTHING`; only the replica whose insert succeeds enqueues the job
   (`run_at = slot`, `external_id = "<job_name>:<slot_utc>"`) in the same transaction. A permanent
   table is needed because the queue's `external_id` is unique only among *active* jobs
   (database-024), which would allow a slot to be re-enqueued after it completed. Every replica MAY
   run the scheduler — no leader election needed.
2. **No distributed locks for scheduling.** If a component truly needs a single leader, use a
   Postgres advisory lock held on a dedicated connection (released automatically when the session
   dies), not a Redis lock with blind TTL renewal.
3. **Handlers are idempotent per slot.** Jobs receive their scheduled time as a parameter and
   process that period (e.g. "yesterday" is computed from the slot, not from `now()`), so retries and
   back-fills are deterministic.
4. **Non-idempotent work uses guarded state transitions.** Advance state with conditional updates
   (`UPDATE invoices SET status = 'charging' WHERE id = $1 AND status = 'pending'`) and an
   idempotency key for external calls, so a retried job skips rows already processed. See
   [ADR architecture-015](015-storing-state.md) and [ADR database-010](../database/010-state-machine.md).
5. **Large jobs fan out.** A scheduled job that touches many rows enqueues per-batch child jobs
   (each with its own `external_id`) instead of processing everything in one long transaction.
6. **Schedules are configuration**, declared in one registry (name, cron expression, timezone,
   timeout, missed-run policy), defaulting to UTC.
7. **Missed runs.** On startup the scheduler enqueues occurrences missed within a configurable
   catch-up window (default: the last occurrence only); older ones are skipped and logged.
8. **Timeouts.** Every job has an execution timeout via context deadline.
9. **Dead man's switch.** Export `cron_last_success_timestamp_seconds{job}`; alert when it is older
   than the expected interval plus grace, in addition to queue failure alerts.

### Schedule registry and enqueuer

```sql
CREATE TABLE cron_runs (
    job_name    TEXT        NOT NULL,
    slot        TIMESTAMPTZ NOT NULL,
    enqueued_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (job_name, slot)
);
```

```go
type Schedule struct {
	Name    string
	Spec    string // standard 5-field cron expression
	Timeout time.Duration
	CatchUp int // number of missed occurrences to enqueue on startup
}

func (s *Scheduler) enqueueDue(ctx context.Context, sch Schedule, slot time.Time) error {
	slot = slot.UTC()
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	res, err := tx.ExecContext(ctx,
		`INSERT INTO cron_runs (job_name, slot) VALUES ($1, $2) ON CONFLICT DO NOTHING`,
		sch.Name, slot)
	if err != nil {
		return fmt.Errorf("claim slot: %w", err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return nil // another replica already claimed this slot
	}
	_, err = jobs.Enqueue(ctx, tx, sch.Name,
		map[string]any{"scheduledFor": slot},
		jobs.Options{
			Queue:      "cron",
			ExternalID: sch.Name + ":" + slot.Format(time.RFC3339),
			RunAt:      slot,
		})
	if err != nil {
		return fmt.Errorf("enqueue %s: %w", sch.Name, err)
	}
	return tx.Commit()
}
```

### Handler using the slot

```go
func (h *DailyReportHandler) Handle(ctx context.Context, job jobs.Job) error {
	var p struct {
		ScheduledFor time.Time `json:"scheduledFor"`
	}
	if err := json.Unmarshal(job.Payload, &p); err != nil {
		return fmt.Errorf("decode payload: %w", err)
	}
	day := p.ScheduledFor.AddDate(0, 0, -1).Truncate(24 * time.Hour)
	// Upsert keyed by day: running twice produces the same report.
	return h.reports.UpsertDailyReport(ctx, day)
}
```

### Kubernetes CronJob

For jobs that need their own resources or image, a Kubernetes `CronJob` with
`concurrencyPolicy: Forbid` and `startingDeadlineSeconds` is acceptable. It MUST still be idempotent
per slot (Kubernetes can start a job twice) and report the same success metric.

## Consequences

### Positive

- Running the scheduler on every replica is safe; no leader election or lock renewal bugs.
- Retries, timeouts, failure history and metrics come from the job queue.
- Deterministic, slot-based handlers make retries and back-fills safe.

### Negative / Trade-offs

- Execution depends on the job workers being healthy (monitored via the dead man's switch).
- `cron_runs` rows accumulate (pruned after a retention period longer than the catch-up window).
- Precise-to-the-second execution is not guaranteed (queue polling latency).

### Anti-patterns

- Fire-and-forget in-process timers without state or monitoring.
- Computing the period from `time.Now()` inside the handler.
- Hard-coded schedules scattered in code.
- Jobs without timeouts.
- Redis locks extended without checking ownership.

## Alternatives Considered

- **Leader election via Redis `SETNX` + TTL renewal** — unsafe renewal, extra moving part. Rejected.
- **Execution table with `UNIQUE (job_name, execution_date)` and a separate message queue** — we
  keep the unique slot table but drop the second queue; the Postgres job queue executes the work.
- **External scheduler service** — unnecessary at our scale.
