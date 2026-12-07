# ADR backend-029: Background Job Implementation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Implements [ADR architecture-003](../architecture/003-background-job.md) (when and why) on top of [ADR database-024](../database/024-postgres-job-queue.md) (owner: schema, SQL, `jobs` package, leases, retries). Related: [ADR architecture-010](../architecture/010-cron-job.md) (recurring jobs), [ADR database-023](../database/023-processing-outbox.md) (outbox), [ADR backend-030](030-notification-system.md), [ADR backend-033](033-webhook-design.md), [ADR golang-005](../golang/005-graceful-shutdown.md), [ADR backend-026](026-red-monitoring.md)

## Context

The canonical decision is a Postgres-backed queue claimed with `FOR UPDATE SKIP LOCKED`, with jobs
enqueued in the same transaction as the business change (database-024, architecture-003). This
ADR covers how backend services *write and run* jobs on top of that package: typed handlers,
worker processes, idempotency and testing.

The original backend ADR defined its own, conflicting queue: a different schema (`job_class`,
`arguments`, `scheduled_at`, a `job_locks` side table, priorities), invalid SQL (`FOR UPDATE SKIP
LOCKED` before `LIMIT`), a `failed_jobs` insert that violated its own `NOT NULL` constraint, a
worker that claimed a job before it had a free slot to run it (so leases ticked while it waited),
no recovery for crashed workers, quadratic backoff labeled "exponential", `map[string]interface{}`
payloads parsed with type assertions, `log.Printf`, and enqueue calls outside any transaction.

## Decision

Services use the `jobs` package of database-024 unchanged. On top of it, we standardize:

1. **Typed payloads.** Each job type has a Go struct payload with `camelCase` JSON tags and a
   constant type name (`snake_case`, e.g. `send_welcome_email`). Handlers receive the decoded struct
   through a generic adapter; a payload that does not decode is a permanent failure.
2. **Payloads carry identifiers, not snapshots.** Handlers load current state when they run and
   skip work that is no longer needed (user deleted, order cancelled).
3. **Transactional enqueue.** Jobs caused by a state change are enqueued with the same `*sql.Tx`
   (`jobs.Enqueue(ctx, tx, …)`). Enqueueing with `*sql.DB` is only for jobs not tied to a write
   (scheduled maintenance, admin replays).
4. **Idempotent handlers.** Delivery is at-least-once. A handler MUST tolerate re-execution: check
   a completion marker in the same transaction as its effect, pass an idempotency key derived from
   the job (`<jobType>:<externalId or jobId>`) to external APIs, and use `ExternalID` to dedupe
   enqueues.
5. **Error classification.** Return `jobs.ErrPermanent` (wrapped) for errors that retrying cannot
   fix (invalid payload, 4xx from a third party other than 408/429); everything else is retried with
   the backoff of database-024.
6. **Queues, not priorities.** Workloads are isolated by queue (`default`, `emails`, `webhooks`,
   `reports`), each with its own worker pool size; no priority column (architecture-003).
7. **Worker processes.** Workers run as a separate command (`cmd/worker`) and deployment from the
   API, scaled independently. One process may serve several queues, one `jobs.Worker` per queue.
   On SIGTERM it stops claiming, lets running handlers finish within the shutdown grace period, and
   releases unfinished leases (golang-005, database-024).
8. **Handler time limits.** Each job type declares a timeout shorter than the lease; long jobs
   rely on the heartbeat of database-024 and are split into smaller jobs where possible.
9. **What we inherit from database-024** (not re-implemented here): columns `job_type`, `payload`,
   `run_at`; leases (`locked_by`, `locked_until`) with heartbeat, a reaper for expired leases and
   completion fenced on the lease owner; exhausted or permanent failures stay as rows with
   `status = 'failed'` (dead letters, replayable); `LISTEN/NOTIFY` wakes idle workers, with polling
   as fallback.
10. **Recurring jobs** follow [ADR architecture-010](../architecture/010-cron-job.md): the scheduler
    claims a `cron_runs(job_name, slot)` row (unique) and enqueues the job in the same
    transaction. `ExternalID` alone is not enough, because database-024 keeps it unique only among
    active jobs, so a completed run would not stop a second scheduler from enqueuing the same slot.
11. **Observability.** Metrics are those of database-024 (`jobs_*`). Logs use `job_id`, `job_type`,
   `queue`, `attempt` and the enqueuing `request_id` from job metadata, and are written once by the
   worker loop, not by handlers that also return the error.

### Typed handler adapter

```go
package jobkit

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"example.com/platform/jobs" // ADR database-024
)

// Typed adapts func(ctx, P) error to jobs.Handler with payload decoding and a per-type timeout.
func Typed[P any](timeout time.Duration, fn func(ctx context.Context, p P, job jobs.Job) error) jobs.Handler {
	return func(ctx context.Context, job jobs.Job) error {
		var p P
		if err := json.Unmarshal(job.Payload, &p); err != nil {
			return fmt.Errorf("decode %s payload: %v: %w", job.Type, err, jobs.ErrPermanent)
		}
		ctx, cancel := context.WithTimeout(ctx, timeout)
		defer cancel()
		return fn(ctx, p, job)
	}
}
```

### A job type

```go
package welcome

const JobType = "send_welcome_email"

type Payload struct {
	UserID string `json:"userId"`
}

type Handler struct {
	users  UserRepository
	mailer Mailer
}

func (h *Handler) Handle(ctx context.Context, p Payload, job jobs.Job) error {
	u, err := h.users.Get(ctx, p.UserID)
	if errors.Is(err, user.ErrNotFound) {
		return nil // user deleted meanwhile: nothing to do
	}
	if err != nil {
		return fmt.Errorf("load user %s: %w", p.UserID, err)
	}
	if u.WelcomeSentAt != nil {
		return nil // already done by a previous attempt
	}
	err = h.mailer.Send(ctx, mail.Message{
		To:             u.Email,
		Template:       "welcome",
		IdempotencyKey: fmt.Sprintf("%s:%d", JobType, job.ID),
	})
	if err != nil {
		return fmt.Errorf("send welcome email: %w", err)
	}
	return h.users.MarkWelcomeSent(ctx, u.ID)
}

// Enqueue inside the signup transaction.
func Enqueue(ctx context.Context, tx *sql.Tx, userID string) error {
	_, err := jobs.Enqueue(ctx, tx, JobType, Payload{UserID: userID},
		jobs.Options{Queue: "emails", ExternalID: "welcome:" + userID})
	if errors.Is(err, jobs.ErrJobExists) {
		return nil
	}
	return err
}
```

### Worker process

```go
func main() {
	cfg := config.MustLoad() // typed, validated (ADR backend-010)
	logger := logging.New(cfg)
	db := database.MustOpen(cfg.Database)
	defer db.Close()

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	welcomeH := &welcome.Handler{ /* deps */ }
	handlers := map[string]jobs.Handler{
		welcome.JobType: jobkit.Typed(30*time.Second, welcomeH.Handle),
		report.JobType:  jobkit.Typed(10*time.Minute, reportH.Handle),
	}

	g, ctx := errgroup.WithContext(ctx)
	for queue, pool := range cfg.Worker.Queues { // e.g. {"emails": 8, "reports": 2}
		w := jobs.NewWorker(db, jobs.WorkerConfig{
			Queue: queue, Concurrency: pool, Lease: 5 * time.Minute, Handlers: handlers, Logger: logger,
		})
		g.Go(func() error { return w.Run(ctx) })
	}
	if err := g.Wait(); err != nil && !errors.Is(err, context.Canceled) {
		logger.Error("worker stopped", "error", err)
		os.Exit(1)
	}
}
```

Claiming is bounded by free capacity: a worker claims at most as many jobs as it has idle slots,
so leases never tick on jobs waiting in memory.

### Testing

- Handlers are unit-tested with the typed payload and fakes (table-driven), including "run twice"
  cases to prove idempotency.
- Enqueue + claim + complete is integration-tested against real Postgres (dockertest, ADR
  database-004) by running a worker with a short lease in the test.

## Consequences

### Positive

- One queue implementation; backend services only write typed handlers.
- Jobs are never lost or orphaned: transactional enqueue plus leases.
- Payload contracts are explicit and versionable (add fields, never repurpose them).

### Negative / Trade-offs

- Handlers must be written idempotently, which takes discipline and tests.
- The worker is a second deployment to operate.
- Throughput is bounded by Postgres; see database-024 for scaling limits.

## Alternatives Considered

- **Service-specific queue tables** (original) — divergent schemas and bugs. Rejected for the
  shared package.
- **`map[string]any` payloads** — no compile-time contract. Rejected.
- **Redis/RabbitMQ-based job libraries** — extra infrastructure and dual writes (architecture-003).
