# ADR database-024: PostgreSQL Job Queue (FOR UPDATE SKIP LOCKED)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Absorbs the original `database/025-postgres-queue.md` (scaling: leases, batching, LISTEN/NOTIFY, ordering, dead letters). Related: [ADR database-023](023-processing-outbox.md), [ADR database-017](017-deferred-computation.md), [ADR golang-022](../golang/022-outbox-pattern.md), [ADR backend-029](../backend/029-background-job.md), [ADR database-011](011-idempotency.md)

## Context

Most services already run PostgreSQL and need background work: sending email, generating
reports, calling slow third-party APIs, recomputing derived data. A separate broker (Redis
queues, RabbitMQ, SQS) adds infrastructure. It also brings back the dual-write problem: the
business row commits but the job publish fails, or the other way round.

PostgreSQL can serve as the queue. `SELECT ... FOR UPDATE SKIP LOCKED` lets many workers claim
different rows without blocking each other, and enqueueing inside the business transaction makes
"row written ⇔ job exists" atomic.

**This ADR owns the background-job canonical decision.** The outbox
([ADR database-023](023-processing-outbox.md)), deferred computation
([ADR database-017](017-deferred-computation.md)) and the Go outbox implementation
([ADR golang-022](../golang/022-outbox-pattern.md)) align with it.

Problems in the originals that this version resolves:

- No status/template.
- A "no priority queues" decision next to a `priority` column and `ORDER BY priority`.
- A `scheduled` status plus a promoter loop, both redundant with `run_at`.
- No recovery for jobs left in `processing` by a crashed worker.
- A globally unique `external_id`, which blocked re-enqueueing after completion.
- Unique-violation detection by string matching.
- A duplicated `Enqueue`/`EnqueueTx`.
- A sibling ADR (025) that defined a second queue table. Its visibility timeout never re-delivered
  expired messages, because it selected only `status = 'pending'`. Its FIFO mode let message *n+1*
  run while message *n* was in flight, and its adaptive poller did not compile
  (`Duration * 1.5`).

## Decision

Background jobs are rows in a single `jobs` table. Workers claim batches with one
`UPDATE ... WHERE id IN (SELECT ... FOR UPDATE SKIP LOCKED)` statement that also sets a
**lease** (`locked_by`, `locked_until`). They process outside any transaction and finish with an
update fenced on the lease owner. Expired leases are reclaimed. Failures retry with exponential
backoff and end in status `failed`, which is our dead-letter state. Workers wake up through
`LISTEN/NOTIFY`, with polling as the fallback. Isolation and priority come from separate
**queues**, not a priority column. Delivery is **at-least-once**, so handlers are idempotent.

### Rules

- **Enqueue**
  - Jobs that belong to a business change MUST be enqueued in the same transaction
    (`Enqueue(ctx, tx, ...)`).
  - Payloads MUST be small JSON (IDs and parameters, not documents; at most 64 KB) with
    `camelCase` fields.
- **Uniqueness**
  - A job MAY carry an `external_id` (for example `welcome-email:42`).
  - It is unique only among *active* jobs (`pending`, `processing`), so the same logical job can
    run again later.
  - Enqueue uses `ON CONFLICT DO NOTHING` and returns `ErrJobExists`.
- **Queues and priority**
  - Priority and isolation MUST be modelled as separate queues (`default`, `emails`,
    `reports`, ...) with their own worker pools.
  - There is no priority column, so a busy high-priority type cannot starve the others.
- **Claiming**
  - Workers MUST claim with `FOR UPDATE SKIP LOCKED` inside a single statement that sets
    `status = 'processing'`, increments `attempts` and sets the lease.
  - Workers MUST NOT hold a transaction open while running the handler.
- **Leases**
  - The default lease is 5 minutes. Handlers that may run longer MUST extend it (heartbeat) at
    a third of the lease.
  - A reaper returns jobs with an expired lease to `pending`, or to `failed` if attempts are
    exhausted.
  - Completion and failure updates MUST include `AND locked_by = $worker`. Zero rows affected
    means the lease was lost, and the result is discarded and logged at `warn`.
- **Retries**
  - `run_at = now() + min(2^attempts s, 1 h) ± 20 % jitter` until `attempts = max_attempts`
    (default 5). Then the job moves to `status = 'failed'` with `last_error`.
  - A handler can return `ErrPermanent` (wrapped) to fail immediately without retrying.
- **Dead letters**
  - `failed` rows stay queryable and can be replayed (`status = 'pending', attempts = 0`). We
    alert on any new `failed` job in critical queues.
- **Ordering**
  - Jobs are unordered by default. When per-entity order matters, set `ordering_key` (for
    example `order:123`). The claim query then only picks the oldest active job for that key, so
    job *n+1* never starts while job *n* is pending or processing.
- **Wake-up**
  - An `AFTER INSERT` trigger calls `pg_notify('jobs_' || queue_name, '')`. Workers `LISTEN`
    on a dedicated connection and also poll with backoff (50 ms → 5 s), because notifications
    are hints and can be missed.
- **Retention**
  - Completed jobs are moved to `job_history`, partitioned by month, within 24 hours.
  - Failed jobs are kept for 30 days.
  - The hot `jobs` table stays small. Its autovacuum is tuned aggressively
    (`autovacuum_vacuum_scale_factor = 0.01`).
- **Shutdown**
  - On `SIGTERM`, workers stop claiming, wait for in-flight jobs up to the shutdown deadline,
    and release leases of unfinished jobs (`status = 'pending', locked_by = NULL`).
- **Observability**
  - Logs use `job_id`, `job_type`, `queue`, `attempt`, `request_id` (copied from the enqueuing
    request into job metadata), following [ADR backend-013](../backend/013-logging.md).
  - Errors are logged once, by the worker loop.

### Schema

```sql
CREATE TABLE jobs (
    id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    queue_name    TEXT        NOT NULL DEFAULT 'default',
    job_type      TEXT        NOT NULL,
    payload       JSONB       NOT NULL,
    metadata      JSONB       NOT NULL DEFAULT '{}',        -- requestId, traceparent, enqueuedBy
    external_id   TEXT,                                     -- optional dedupe key
    ordering_key  TEXT,                                     -- optional per-entity FIFO
    status        TEXT        NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
    attempts      INTEGER     NOT NULL DEFAULT 0,
    max_attempts  INTEGER     NOT NULL DEFAULT 5 CHECK (max_attempts > 0),
    run_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    locked_by     TEXT,
    locked_until  TIMESTAMPTZ,
    last_error    TEXT,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    started_at    TIMESTAMPTZ,
    completed_at  TIMESTAMPTZ
);

-- Claim path: only pending rows, in due order.
CREATE INDEX idx_jobs_claim ON jobs (queue_name, run_at, id) WHERE status = 'pending';
-- Reaper path.
CREATE INDEX idx_jobs_lease ON jobs (locked_until) WHERE status = 'processing';
-- Uniqueness among active jobs only.
CREATE UNIQUE INDEX uq_jobs_external_id_active ON jobs (external_id)
    WHERE external_id IS NOT NULL AND status IN ('pending', 'processing');
-- Head-of-line check for ordered jobs.
CREATE INDEX idx_jobs_ordering ON jobs (ordering_key, id)
    WHERE ordering_key IS NOT NULL AND status IN ('pending', 'processing');

CREATE TABLE job_history (
    LIKE jobs INCLUDING DEFAULTS INCLUDING CONSTRAINTS
) PARTITION BY RANGE (completed_at);
-- Monthly partitions are created ahead of time by the maintenance job.

-- Optional per-job execution log for long, multi-step jobs.
CREATE TABLE job_logs (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    job_id      BIGINT NOT NULL,
    level       TEXT   NOT NULL,
    message     TEXT   NOT NULL,
    context     JSONB,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_job_logs_job ON job_logs (job_id, created_at);

CREATE FUNCTION notify_job_enqueued() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    PERFORM pg_notify('jobs_' || NEW.queue_name, '');
    RETURN NULL;
END $$;

CREATE TRIGGER trg_jobs_notify AFTER INSERT ON jobs
    FOR EACH ROW EXECUTE FUNCTION notify_job_enqueued();
```

Notifications are delivered only on commit, so a worker never wakes up for a job whose
transaction rolled back. Identical notifications in one transaction are collapsed.

### Key statements

```sql
-- Enqueue ($1 queue, $2 type, $3 payload, $4 metadata, $5 external_id, $6 ordering_key, $7 run_at, $8 max_attempts)
INSERT INTO jobs (queue_name, job_type, payload, metadata, external_id, ordering_key, run_at, max_attempts)
VALUES ($1, $2, $3, $4, $5, $6, coalesce($7, now()), $8)
ON CONFLICT (external_id) WHERE external_id IS NOT NULL AND status IN ('pending', 'processing')
DO NOTHING
RETURNING id;

-- Claim a batch ($1 queue, $2 batch size, $3 worker id, $4 lease)
UPDATE jobs j
SET status = 'processing', attempts = j.attempts + 1, started_at = now(),
    locked_by = $3, locked_until = now() + $4::interval
WHERE j.id IN (
    SELECT c.id
    FROM jobs c
    WHERE c.queue_name = $1
      AND c.status = 'pending'
      AND c.run_at <= now()
      AND (c.ordering_key IS NULL OR NOT EXISTS (
            SELECT 1 FROM jobs p
            WHERE p.ordering_key = c.ordering_key
              AND p.id < c.id
              AND p.status IN ('pending', 'processing')))
    ORDER BY c.run_at, c.id
    LIMIT $2
    FOR UPDATE SKIP LOCKED)
RETURNING j.id, j.job_type, j.payload, j.metadata, j.attempts, j.max_attempts;

-- Complete (fenced on lease owner)
UPDATE jobs SET status = 'completed', completed_at = now(), locked_by = NULL, locked_until = NULL
WHERE id = $1 AND locked_by = $2 AND status = 'processing';

-- Retry or dead-letter ($3 error text, $4 next run_at computed in Go with jitter)
UPDATE jobs
SET status       = CASE WHEN attempts >= max_attempts OR $5 THEN 'failed' ELSE 'pending' END,
    run_at       = CASE WHEN attempts >= max_attempts OR $5 THEN run_at ELSE $4 END,
    completed_at = CASE WHEN attempts >= max_attempts OR $5 THEN now() END,
    last_error = $3, locked_by = NULL, locked_until = NULL
WHERE id = $1 AND locked_by = $2 AND status = 'processing';  -- $5 = permanent failure

-- Heartbeat
UPDATE jobs SET locked_until = now() + $3::interval
WHERE id = $1 AND locked_by = $2 AND status = 'processing';

-- Reaper (runs every 30 s on one instance or on all; it is idempotent)
UPDATE jobs
SET status = CASE WHEN attempts >= max_attempts THEN 'failed' ELSE 'pending' END,
    completed_at = CASE WHEN attempts >= max_attempts THEN now() END,
    last_error = coalesce(last_error, '') || ' [lease expired: ' || locked_by || ']',
    locked_by = NULL, locked_until = NULL, run_at = now()
WHERE status = 'processing' AND locked_until < now();

-- Replay a dead letter
UPDATE jobs SET status = 'pending', attempts = 0, run_at = now(), last_error = NULL, completed_at = NULL
WHERE id = $1 AND status = 'failed';
```

### Go API (essential code)

```go
package jobs

import (
	"context"
	"database/sql"
	"encoding/json"
	"errors"
	"fmt"
	"log/slog"
	"math/rand/v2"
	"os"
	"time"
)

var (
	ErrJobExists = errors.New("active job with this external id already exists")
	ErrPermanent = errors.New("permanent job failure") // wrap to skip retries
)

// DBTX is satisfied by *sql.DB and *sql.Tx, so one Enqueue serves both cases.
type DBTX interface {
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

type Options struct {
	Queue       string // default "default"
	ExternalID  string
	OrderingKey string
	RunAt       time.Time
	MaxAttempts int // default 5
}

func Enqueue(ctx context.Context, db DBTX, jobType string, payload any, opts Options) (int64, error) {
	body, err := json.Marshal(payload)
	if err != nil {
		return 0, fmt.Errorf("marshal %s payload: %w", jobType, err)
	}
	meta, _ := json.Marshal(map[string]string{"requestId": RequestIDFrom(ctx)})

	var id int64
	err = db.QueryRowContext(ctx, enqueueSQL,
		orDefault(opts.Queue, "default"), jobType, body, meta,
		nullIfEmpty(opts.ExternalID), nullIfEmpty(opts.OrderingKey),
		nullIfZero(opts.RunAt), orDefaultInt(opts.MaxAttempts, 5),
	).Scan(&id)
	if errors.Is(err, sql.ErrNoRows) {
		return 0, fmt.Errorf("enqueue %s %q: %w", jobType, opts.ExternalID, ErrJobExists)
	}
	if err != nil {
		return 0, fmt.Errorf("enqueue %s: %w", jobType, err)
	}
	return id, nil
}

type Handler func(ctx context.Context, job Job) error

type Worker struct {
	db       *sql.DB
	queue    string
	id       string // hostname-pid-n
	lease    time.Duration
	batch    int
	handlers map[string]Handler
	wake     <-chan struct{} // fed by the LISTEN connection
	logger   *slog.Logger
}

// WorkerConfig configures one worker pool for a single queue.
type WorkerConfig struct {
	Queue       string
	Concurrency int           // max jobs in flight; also the claim batch size
	Lease       time.Duration // visibility timeout; extended while a handler runs
	Handlers    map[string]Handler
	Logger      *slog.Logger
}

func NewWorker(db *sql.DB, cfg WorkerConfig) *Worker {
	host, _ := os.Hostname()
	return &Worker{
		db: db, queue: cfg.Queue, lease: cfg.Lease, batch: cfg.Concurrency,
		handlers: cfg.Handlers, logger: cfg.Logger,
		id: fmt.Sprintf("%s-%d", host, os.Getpid()),
	}
}

func (w *Worker) Run(ctx context.Context) error {
	idle := 50 * time.Millisecond
	for {
		jobs, err := w.claim(ctx)
		if err != nil {
			w.logger.ErrorContext(ctx, "claim jobs", "queue", w.queue, "error", err)
		}
		for _, j := range jobs {
			w.process(ctx, j) // or hand off to a bounded pool of goroutines
		}
		if len(jobs) > 0 {
			idle = 50 * time.Millisecond
			continue
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-w.wake:
		case <-time.After(idle):
			idle = min(idle*2, 5*time.Second)
		}
	}
}

func (w *Worker) process(ctx context.Context, j Job) {
	h, ok := w.handlers[j.Type]
	var err error
	if !ok {
		err = fmt.Errorf("no handler for %q: %w", j.Type, ErrPermanent)
	} else {
		err = w.withHeartbeat(ctx, j, h)
	}

	log := w.logger.With("job_id", j.ID, "job_type", j.Type, "queue", w.queue, "attempt", j.Attempts)
	if err == nil {
		if lost := w.complete(ctx, j); lost {
			log.WarnContext(ctx, "job lease lost before completion")
		}
		return
	}
	permanent := errors.Is(err, ErrPermanent)
	backoff := min(time.Duration(1<<min(j.Attempts, 12))*time.Second, time.Hour)
	backoff = time.Duration(float64(backoff) * (0.8 + 0.4*rand.Float64()))
	w.fail(ctx, j, err, time.Now().Add(backoff), permanent)
	log.ErrorContext(ctx, "job failed", "error", err, "permanent", permanent,
		"final", permanent || j.Attempts >= j.MaxAttempts)
}
```

`withHeartbeat` runs the handler with a context derived from `ctx`, and extends the lease every
`lease/3` until the handler returns. If the heartbeat finds the lease lost, it cancels the
handler's context.

### Usage: transactional enqueue

```go
func (s *UserService) Register(ctx context.Context, in RegisterInput) (User, error) {
	var u User
	err := s.tx.WithTx(ctx, func(tx *sql.Tx) error {
		var err error
		if u, err = s.users.Insert(ctx, tx, in); err != nil {
			return err
		}
		_, err = jobs.Enqueue(ctx, tx, "send_welcome_email",
			map[string]any{"userId": u.ID},
			jobs.Options{Queue: "emails", ExternalID: fmt.Sprintf("welcome-email:%d", u.ID)})
		return err
	})
	return u, err
}
```

### Scaling guidance

From the original ADR 025:

- **Throughput levers, in order:**
  1. batch claims (`LIMIT 10–100`) with a bounded goroutine pool;
  2. more workers;
  3. separate queues per workload;
  4. keep `jobs` small by archiving promptly.

  With these, a single primary comfortably handles thousands of jobs per second.
- **No custom consumer groups or partition rebalancing.** `SKIP LOCKED` already distributes
  work without coordination. Per-entity ordering uses `ordering_key`, not partition ownership.
- **Hash partitioning of `jobs`** (for example `PARTITION BY HASH (queue_name)`) is allowed
  only after measurements show index/vacuum contention on the hot table. The primary key and
  unique indexes must then include the partition key.
- **Beyond that** (sustained tens of thousands of jobs per second, fan-out to many consumers,
  replay of a log), use a log-based broker fed by the outbox
  ([ADR database-023](023-processing-outbox.md)) instead of growing this design.

### Monitoring

- `jobs_queue_depth{queue}`: pending jobs with `run_at <= now()`.
- `jobs_oldest_pending_age_seconds{queue}`: the best single health signal. Alert when it
  exceeds the queue's SLO (for example 5 min for `emails`).
- `jobs_processed_total{queue,job_type,outcome}` with outcome `completed|retried|failed|lease_lost`.
- `jobs_duration_seconds{queue,job_type}` histogram.
- `jobs_failed_total` increase in critical queues → page. Dashboards link to the replay tool.

## Consequences

### Positive

- No extra infrastructure. Jobs share backups, HA and access control with the data.
- Atomic enqueue with business writes removes the dual-write problem.
- `SKIP LOCKED` plus leases give safe concurrency and automatic recovery from crashed workers.
- Uniqueness, delays, retries, dead letters, replay and optional per-key ordering come from
  one table and a handful of SQL statements.

### Negative / Trade-offs

- Adds write load and vacuum pressure to the primary database. Archiving and autovacuum tuning
  are mandatory.
- At-least-once delivery: a job can run twice (lease expiry, crash after side effect), so
  handlers must be idempotent ([ADR database-011](011-idempotency.md)).
- `LISTEN` needs a dedicated, non-pooled connection per worker process (PgBouncer in
  transaction mode does not support it), so polling remains as a fallback.
- Not designed for very high fan-out or long event retention. Those cases need a broker.

## Alternatives Considered

- **Redis-based queues (asynq, BullMQ-style):** fast, but a separate store, no transactional
  enqueue with Postgres writes, and weaker durability defaults.
- **RabbitMQ / SQS / Kafka for all jobs:** strong at scale, but more operations work and the
  dual-write problem without an outbox. Kept as the escalation path.
- **Priority column:** rejected in favor of queues, because it can starve low-priority work.
- **Separate partitioned `queue_messages` table with consumer groups (original ADR 025):**
  merged here. The extra coordination layer duplicated what `SKIP LOCKED` provides.
- **Separate dead-letter table:** a `failed` status in the same table keeps replay to a single
  `UPDATE` and avoids cross-table moves. Archival handles growth.

## References

- PostgreSQL documentation: `SELECT ... FOR UPDATE SKIP LOCKED`, `LISTEN`/`NOTIFY`
- Solid Queue, River and Que: prior art for Postgres-backed queues
