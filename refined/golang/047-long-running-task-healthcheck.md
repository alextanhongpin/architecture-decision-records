# ADR golang-047: Long-Running Task Health Checks

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-005](../backend/005-use-healthcheck.md), [ADR golang-048](048-logging-errors.md), [ADR golang-059](059-flow.md)

## Context

Long-running tasks (backfills, migrations, imports, report generation, batch jobs) can run for minutes
or hours. Today we often cannot answer basic questions while they run: Is it still making progress or
is it stuck? How far along is it? How many items failed, and why? When will it finish?

Process-level health checks (`/livez`, `/readyz`, [ADR backend-005](../backend/005-use-healthcheck.md))
only tell us the process is up; a goroutine can be deadlocked inside a healthy process.

## Decision

Every long-running task reports a **heartbeat and progress** through a small tracker, and the
service exposes that state for humans and for automated stuck-task detection.

Rules:

1. A task MUST record, at least once per unit of work (or every few seconds):
   - `heartbeat_at` – last time the task made progress;
   - `processed` and, when known, `total` – for a progress percentage and ETA;
   - `succeeded` and `failed` counts, plus the last N error messages (no PII/secrets).
2. Task state MUST be persisted (job table row or Redis key with TTL) when the task can outlive
   a single process or must be visible across instances; otherwise in memory is enough.
3. A task is considered **stuck** when `now - heartbeat_at` exceeds a per-task threshold. Stuck tasks
   MUST raise an alert and MAY be cancelled and retried by the scheduler.
4. A stuck task MUST NOT make `/livez` fail (restarting the whole process is a blunt tool). It MAY make
   `/readyz` fail for a dedicated worker whose only job is that task. Task status is exposed on a
   separate internal endpoint (e.g. `/debug/tasks`) and as metrics (`task_processed_total`,
   `task_failed_total`, `task_heartbeat_timestamp_seconds`).
5. Progress is logged with `slog` at a bounded rate (e.g. every 10% or every minute), not per item,
   with keys `task`, `processed`, `total`, `failed`. Individual item failures are counted, and logged
   once at the task boundary per the logging rules ([ADR golang-048](048-logging-errors.md)).
6. CLI tasks MAY render a progress bar from the same tracker when attached to a terminal.

```go
type Progress struct {
    Name        string
    Total       int64 // 0 when unknown
    processed   atomic.Int64
    failed      atomic.Int64
    heartbeatAt atomic.Int64 // unix nanos
}

func (p *Progress) Done(err error) {
    p.processed.Add(1)
    if err != nil {
        p.failed.Add(1)
    }
    p.heartbeatAt.Store(time.Now().UnixNano())
}

func (p *Progress) Stuck(threshold time.Duration) bool {
    return time.Since(time.Unix(0, p.heartbeatAt.Load())) > threshold
}
```

## Consequences

### Positive

- Operators see progress, ETA and failure rate without reading code or database tables.
- Stuck tasks are detected automatically instead of discovered hours later.
- Failure counts make partial success explicit.

### Negative / Trade-offs

- Small instrumentation overhead in every task loop.
- Persisted state needs cleanup (TTL or retention policy).
- Thresholds for "stuck" must be tuned per task to avoid false alarms.
