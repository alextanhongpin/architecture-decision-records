# ADR database-022: Independent Schemas per Domain

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-023](023-processing-outbox.md) (event delivery), [ADR golang-022](../golang/022-outbox-pattern.md), [ADR database-024](024-postgres-job-queue.md), [ADR database-007](007-optimistic-locking.md), [ADR database-009](009-database-design-record.md)

## Context

Features are connected (orders belong to users, notifications go to users), but when every table
references every other with foreign keys and cross-domain joins, nothing can change or be
extracted independently. A schema change in `users` breaks `orders`. One team's migration locks
another team's tables. Splitting a service later means untangling joins.

We want domains (modules in a modular monolith, or services) to own their data and evolve
independently, while keeping the relationships the product needs.

The original draft had several defects:

- After writing an event to the domain's event table, it *also* published it directly from a
  goroutine after commit, which is a dual write that duplicated the relay.
- Its event processor read unprocessed events without locking, so concurrent processors
  double-handled them.
- It registered a handler under the wildcard `user.*`, but looked handlers up by exact type, so
  the wildcard never matched.
- It tracked progress with `last_processed_event_id UUID`, but random UUIDs are not ordered.
- It applied reference updates without ordering, so a late `user.updated` could overwrite newer
  data.
- It used `float64` money and `snake_case` JSON.

## Decision

Each domain owns a **PostgreSQL schema** (`user_domain`, `order_domain`, ...) that only its own
code may write. Cross-domain links are **weak references by stable public ID**, with no foreign
keys across schemas. Data a domain needs from another is either **fetched through that domain's
API** or kept as a **local read-only projection** maintained from its **events**. Events are
published only through the **transactional outbox** ([ADR database-023](023-processing-outbox.md))
and applied idempotently and in version order. Multi-step workflows that span domains use
**sagas**, with state stored in the coordinating domain.

### Rules

- **Ownership.** One schema per domain, with one owning database role that has DDL and DML.
  Other domains' roles get no grants on it. Migrations for a schema live with the owning domain.
  Cross-schema `SELECT` from application code is forbidden; reporting uses a replica or the
  warehouse.
- **Identifiers.**
  - Every aggregate referenced from outside has a stable public ID (`UUID`, ideally v7) exposed
    in events and APIs.
  - Internal surrogate keys never leave the domain.
  - The original `external_id VARCHAR` plus separate `id UUID` pair is collapsed into this single
    public UUID, unless an existing integer key must stay internal.
- **Weak references.**
  - A foreign aggregate is referenced by `<entity>_id UUID NOT NULL` with an index and no `REFERENCES`.
  - Within a schema, normal foreign keys are required.
- **Projections.**
  - A domain MAY keep a projection table of another domain's data (`order_domain.user_refs`) with
    only the fields it needs.
  - Each projection row stores `source_version`, the `version` of the source aggregate from the
    event.
  - An event is applied only if its version is newer
    (`ON CONFLICT ... DO UPDATE ... WHERE user_refs.source_version < EXCLUDED.source_version`),
    so late or duplicate events are harmless.
- **Snapshots.** Data that must reflect the moment of a business action (for example the email
  an order confirmation was sent to) is copied into the owning row as a snapshot column and never
  updated from events.
- **Events.**
  - Events are written to the domain's `outbox_events` table in the business transaction and
    delivered by the relay ([ADR database-023](023-processing-outbox.md)).
  - Code MUST NOT publish events in any other way.
  - Payloads are versioned by `event_type` (`user.updated.v1`), use `camelCase` fields and carry
    the aggregate `version`.
- **Consumers.**
  - Consumers dispatch on the exact event type (an explicit list per handler; no wildcards).
  - They record processed event IDs in `processed_events` (database-023) and apply the
    projection update in the same transaction.
- **Freshness.**
  - Projections are eventually consistent.
  - A write that must validate against current foreign state (for example "user must be active
    to order") checks the projection. If the projection is missing or older than the
    operation's tolerance, it calls the owning domain's API synchronously.
  - A periodic reconciliation job compares projection counts and versions with the source API
    and repairs drift.
- **Sagas.**
  - Cross-domain workflows (place order → reserve stock → charge payment) are sagas owned by one
    domain.
  - State lives in `<domain>.sagas` / `saga_steps`, steps are executed as jobs
    ([ADR database-024](024-postgres-job-queue.md)), and each step has a compensating action.
  - A saga row has a `timeout_at`, and a sweeper compensates timed-out sagas.
- **Optimistic locking.** Aggregates carry `version BIGINT` per
  [ADR database-007](007-optimistic-locking.md). The same value is published in events and used
  for projection ordering.

### Schema

```sql
CREATE SCHEMA user_domain;
CREATE SCHEMA order_domain;

CREATE TABLE user_domain.users (
    id          UUID PRIMARY KEY,                 -- public id
    email       TEXT NOT NULL UNIQUE,
    status      TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'suspended', 'deleted')),
    profile     JSONB NOT NULL DEFAULT '{}',
    version     BIGINT NOT NULL DEFAULT 1,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- user_domain.outbox_events as defined in golang-022 / database-023

CREATE TABLE order_domain.orders (
    id                  UUID PRIMARY KEY,
    user_id             UUID NOT NULL,            -- weak reference to user_domain.users
    customer_email      TEXT NOT NULL,            -- snapshot at order time
    amount_cents        BIGINT NOT NULL CHECK (amount_cents > 0),
    status              TEXT NOT NULL DEFAULT 'pending',
    version             BIGINT NOT NULL DEFAULT 1,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_orders_user ON order_domain.orders (user_id);

-- Projection of the user data that ordering needs
CREATE TABLE order_domain.user_refs (
    user_id         UUID PRIMARY KEY,
    email           TEXT NOT NULL,
    status          TEXT NOT NULL,
    source_version  BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_domain.sagas (
    id               UUID PRIMARY KEY,
    saga_type        TEXT NOT NULL,
    aggregate_id     UUID NOT NULL,
    current_step     TEXT NOT NULL,
    status           TEXT NOT NULL DEFAULT 'running'
                     CHECK (status IN ('running', 'compensating', 'completed', 'failed')),
    data             JSONB NOT NULL DEFAULT '{}',
    version          BIGINT NOT NULL DEFAULT 1,
    started_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    timeout_at       TIMESTAMPTZ NOT NULL,
    completed_at     TIMESTAMPTZ
);

CREATE TABLE order_domain.saga_steps (
    saga_id       UUID NOT NULL REFERENCES order_domain.sagas(id),
    step_order    INTEGER NOT NULL,
    step_name     TEXT NOT NULL,
    status        TEXT NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending', 'done', 'failed', 'compensated')),
    output        JSONB,
    error         TEXT,
    completed_at  TIMESTAMPTZ,
    PRIMARY KEY (saga_id, step_order)
);

-- Ownership enforcement
REVOKE ALL ON SCHEMA user_domain FROM PUBLIC;
GRANT USAGE ON SCHEMA user_domain TO user_domain_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA user_domain TO user_domain_app;
```

### Writing and consuming (essential code)

```go
// User domain: business change + outbox event in one transaction; no direct publish.
func (s *UserService) ChangeEmail(ctx context.Context, id uuid.UUID, email string, expected int64) error {
	return s.tx.WithTx(ctx, func(tx *sql.Tx) error {
		var u User
		err := tx.QueryRowContext(ctx, `
			UPDATE user_domain.users SET email = $1, version = version + 1, updated_at = now()
			WHERE id = $2 AND version = $3
			RETURNING id, email, status, version`,
			email, id, expected).Scan(&u.ID, &u.Email, &u.Status, &u.Version)
		if errors.Is(err, sql.ErrNoRows) {
			return fmt.Errorf("user %s: %w", id, ErrVersionConflict)
		}
		if err != nil {
			return fmt.Errorf("update user %s: %w", id, err)
		}
		return s.outbox.Add(ctx, tx, outbox.Event{ // golang-022 API
			AggregateType: "user",
			AggregateID:   u.ID.String(),
			EventType:     "user.updated.v1",
			Data:          UserUpdatedV1{UserID: u.ID, Email: u.Email, Status: u.Status, Version: u.Version},
		})
	})
}

type UserUpdatedV1 struct {
	UserID  uuid.UUID `json:"userId"`
	Email   string    `json:"email"`
	Status  string    `json:"status"`
	Version int64     `json:"version"`
}

// Order domain: idempotent, version-ordered projection update.
func (p *UserRefProjector) EventTypes() []string {
	return []string{"user.created.v1", "user.updated.v1", "user.deleted.v1"}
}

func (p *UserRefProjector) Handle(ctx context.Context, tx *sql.Tx, e Event) error {
	var d UserUpdatedV1
	if err := json.Unmarshal(e.Data, &d); err != nil {
		return fmt.Errorf("decode %s %s: %w", e.Type, e.ID, err)
	}
	_, err := tx.ExecContext(ctx, `
		INSERT INTO order_domain.user_refs (user_id, email, status, source_version)
		VALUES ($1, $2, $3, $4)
		ON CONFLICT (user_id) DO UPDATE
		SET email = EXCLUDED.email, status = EXCLUDED.status,
		    source_version = EXCLUDED.source_version, updated_at = now()
		WHERE order_domain.user_refs.source_version < EXCLUDED.source_version`,
		d.UserID, d.Email, d.Status, d.Version)
	if err != nil {
		return fmt.Errorf("project user %s v%d: %w", d.UserID, d.Version, err)
	}
	return nil
}
```

The consumer framework wraps `Handle` with the `processed_events` insert from
[ADR database-023](023-processing-outbox.md) in the same transaction, and dispatches by exact
event type, using the list returned by `EventTypes()`.

### Monitoring

- Projection lag: `now() - max(updated_at)` per projection, and the outbox metrics of the source
  domain.
- Reconciliation drift: rows missing or with `source_version` behind the source. Alert above
  zero after a repair run.
- Saga health: count of `running` sagas past `timeout_at`, and of `failed` sagas.

## Consequences

### Positive

- Domains change their schemas, deploy and scale independently. Extracting a service later is
  mostly a connection-string change.
- Ownership is enforced by database grants, not only by convention.
- Projections give fast local reads without cross-domain joins, and version ordering makes them
  robust to duplicates and reordering.
- Events cannot be lost or emitted for rolled-back changes, thanks to the outbox.

### Negative / Trade-offs

- No cross-domain foreign keys: referential integrity across domains is eventual and needs
  reconciliation.
- Data duplication (projections, snapshots) and the code to maintain it.
- Eventual consistency must be designed into UX and validations, with a synchronous fallback
  where it matters.
- Sagas and compensations are more complex than a single ACID transaction.

## Alternatives Considered

- **Shared schema with cross-domain foreign keys and joins:** simplest at first, but couples
  every domain's deployments and migrations. Rejected beyond a single domain.
- **Database per service from day one:** strongest isolation, but more infrastructure. Schemas
  in one cluster give the same ownership rules and allow splitting later.
- **Synchronous API calls for all foreign data:** always fresh, but couples availability and
  latency. Used only as the fallback for freshness-critical checks.
- **Distributed transactions (2PC):** strong consistency, but poor availability and tooling.
  Rejected in favor of sagas.
