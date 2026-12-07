# ADR golang-022: Transactional Outbox (Go API)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-023](../database/023-processing-outbox.md) (relay processing), [ADR database-024](../database/024-postgres-job-queue.md) (background-job canonical), [ADR golang-008](008-unit-of-work.md), [ADR golang-010](010-domain-layer.md), [ADR database-006](../database/006-migration.md)

## Context

A service that updates its database and then publishes an event to a broker performs a dual
write: if the process crashes, or the broker is down, between the two, the database and the
event stream disagree. Publishing before commit is worse — consumers see events for changes that
were rolled back.

The transactional outbox stores events in an `outbox_events` table in the same transaction as the
business change; a relay publishes them afterwards. Relay mechanics (claiming with
`FOR UPDATE SKIP LOCKED`, leases, ordering, retries, dead letters, cleanup) are owned by
[ADR database-023](../database/023-processing-outbox.md). This ADR defines the table, the event
envelope and the Go API used by application code.

The original ADR created its table at application start (contradicting our migration policy),
built the batch `INSERT` with broken string manipulation, used `lib/pq`, `map[string]interface{}`
payloads, and included its own polling publisher that conflicts with database-023.

## Decision

Application services add events to the outbox through `Outbox.Add(ctx, events...)` inside the
unit of work ([ADR golang-008](008-unit-of-work.md)). Only the relay of database-023 publishes.

Rules:

- The `outbox_events` table is created by a versioned SQL migration
  ([ADR database-006](../database/006-migration.md)), never at startup.
- `Add` MUST run inside a transaction obtained from the context (`uow.Executor`); calling it
  without an active transaction returns `ErrNoTransaction` rather than silently auto-committing.
- Services MUST NOT publish to the broker directly; the relay is the only publisher.
- Event IDs are UUIDv7. Every event records `aggregate_type`, `aggregate_id`, `event_type`
  (`<aggregate>.<past_tense_verb>`, e.g. `user.email_changed`), the aggregate `version`, and
  `metadata` with `requestId`, `traceparent` and `occurredAt` taken from the context.
- `event_data` is the JSON encoding of a typed, versioned event struct (`camelCase` fields).
  Breaking schema changes get a new `event_type` or a `schemaVersion` field; consumers ignore
  unknown fields.
- Events describe business facts and expose no internal implementation details or PII beyond what
  consumers need. Payloads stay small (< 64 KB); large data is referenced by ID.
- Delivery is at-least-once; consumers deduplicate on event `id` per database-023.
- Statuses: `pending | published | failed | dead_letter` (owned with database-023).
- **Relay (summary of database-023):** relays claim due rows with a lease —
  `UPDATE outbox_events SET locked_by = $relay, locked_until = now() + $lease WHERE id IN
  (SELECT ... FOR UPDATE SKIP LOCKED) RETURNING ...` — publish outside any transaction, and mark
  rows `published`/`failed`/`dead_letter` fenced on `locked_by`. Expired leases are reclaimable.
  Ordering is **per aggregate** (head-of-line by `seq` within `aggregate_type, aggregate_id`);
  there is no global ordering. Any number of relay instances may run.

### Schema (migration)

```sql
CREATE TABLE outbox_events (
    id             uuid        PRIMARY KEY,
    aggregate_type text        NOT NULL,
    aggregate_id   text        NOT NULL,
    event_type     text        NOT NULL,
    version        bigint      NOT NULL,
    event_data     jsonb       NOT NULL,
    metadata       jsonb       NOT NULL DEFAULT '{}',
    status         text        NOT NULL DEFAULT 'pending'
                   CHECK (status IN ('pending', 'published', 'failed', 'dead_letter')),
    retry_count    int         NOT NULL DEFAULT 0,
    max_retries    int         NOT NULL DEFAULT 10,
    last_error     text,
    next_retry_at  timestamptz,
    created_at     timestamptz NOT NULL DEFAULT now(),
    published_at   timestamptz,
    seq            bigint      GENERATED ALWAYS AS IDENTITY, -- ordering tie-breaker (database-023)
    locked_by      text,                                     -- relay lease (database-023)
    locked_until   timestamptz
);
-- Relay indexes (idx_outbox_due, idx_outbox_aggregate_unpublished, idx_outbox_lease) are
-- defined in database-023.
```

### Go API

```go
package outbox

var ErrNoTransaction = errors.New("outbox: Add called outside a transaction")

// Event is implemented by domain events (ADR golang-010).
type Event interface {
	EventName() string     // e.g. "user.email_changed"
	AggregateType() string // e.g. "user"
	AggregateID() string
	AggregateVersion() int64
}

type Outbox struct{ DB *sql.DB }

func (o *Outbox) Add(ctx context.Context, events ...Event) error {
	if len(events) == 0 {
		return nil
	}
	tx, ok := uow.Executor(ctx, o.DB).(*sql.Tx)
	if !ok {
		return ErrNoTransaction
	}
	meta, err := json.Marshal(metadataFrom(ctx)) // requestId, traceparent, occurredAt
	if err != nil {
		return fmt.Errorf("outbox: metadata: %w", err)
	}

	var (
		sb   strings.Builder
		args = make([]any, 0, len(events)*7)
	)
	sb.WriteString(`INSERT INTO outbox_events (id, aggregate_type, aggregate_id, event_type, version, event_data, metadata) VALUES `)
	for i, e := range events {
		data, err := json.Marshal(e)
		if err != nil {
			return fmt.Errorf("outbox: encode %s: %w", e.EventName(), err)
		}
		if i > 0 {
			sb.WriteString(", ")
		}
		n := i * 7
		fmt.Fprintf(&sb, "($%d, $%d, $%d, $%d, $%d, $%d, $%d)", n+1, n+2, n+3, n+4, n+5, n+6, n+7)
		args = append(args, uuid.Must(uuid.NewV7()), e.AggregateType(), e.AggregateID(),
			e.EventName(), e.AggregateVersion(), data, meta)
	}
	if _, err := tx.ExecContext(ctx, sb.String(), args...); err != nil {
		return fmt.Errorf("outbox: insert: %w", err)
	}
	return nil
}
```

### Usage

```go
err := s.UoW.Do(ctx, func(ctx context.Context) error {
	if err := u.ChangeEmail(email, s.Clock.Now()); err != nil {
		return err
	}
	if err := s.Users.Save(ctx, u); err != nil {
		return err
	}
	return s.Outbox.Add(ctx, u.Events()...) // same transaction
})
```

### Testing

Against a real Postgres: assert that a rolled-back use case leaves no outbox rows, that a committed
one leaves exactly the expected events with correct envelope fields, and that `Add` without a
transaction returns `ErrNoTransaction`. Event payloads are covered by snapshot tests so schema
changes are visible in review.

## Consequences

### Positive
- Events are published if and only if the business change commits.
- One small API for all services; relay and ordering concerns live in one place (database-023).
- Event metadata gives end-to-end correlation.

### Negative / Trade-offs
- Extra writes on the primary database and a cleanup requirement.
- Events are delayed by relay latency (milliseconds with `LISTEN/NOTIFY`).
- Consumers must be idempotent.

## Alternatives Considered
- **Publish after commit** — loses events on crash. Rejected.
- **Change data capture (Debezium)** — no polling, but more infrastructure; may be revisited at
  high volume.
- **Distributed transactions with the broker** — not supported by our brokers. Rejected.

## References
- [Transactional outbox (microservices.io)](https://microservices.io/patterns/data/transactional-outbox.html)
