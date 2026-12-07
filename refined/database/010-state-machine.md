# ADR database-010: Persisting State Machines in the Database

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-013](../golang/013-state-machine.md) (domain state machine), [ADR database-007](../database/007-optimistic-locking.md), [ADR database-008](../database/008-pessimistic-locking.md), [ADR golang-022](../golang/022-outbox-pattern.md)

## Context

Orders, payments, users and documents move through lifecycles. If any code path may write `status`
directly, entities end up in impossible states (shipped but never paid), concurrent transitions race,
and there is no history.

[ADR golang-013](../golang/013-state-machine.md) defines the state machine in the domain layer:
typed states, a transition table and validation. This ADR defines how that machine is **persisted**:
how a transition is applied atomically, how history is kept and what the database enforces.

The original version of this ADR conflicted with golang-013. It defined a different set of order
states (`draft`, `confirmed`, `cancelled → refunded`). It kept the transition rules in both a SQL
table and a Go map, which drift. It wrapped `FOR UPDATE` and a version check around the same update,
which is redundant. And it used MySQL-only inline `INDEX` syntax inside PostgreSQL `CREATE TABLE`
statements.

## Decision

The **domain transition table in Go ([ADR golang-013](../golang/013-state-machine.md)) is the single
source of truth** for which transitions are allowed. The database guarantees **atomicity and history**:

1. A transition is a **conditional update** (compare-and-set on the current status):
   `UPDATE ... SET status = $to WHERE id = $id AND status = $from`. Zero affected rows means the
   entity is no longer in `$from` (concurrent transition) → `ErrStaleState`.
2. The status update, the history row and any outbox event
   ([ADR golang-022](../golang/022-outbox-pattern.md)) are written in **one transaction**.
3. The column type restricts values to known states (PostgreSQL `ENUM` or `text` + `CHECK`).
4. Per-state timestamps (`shipped_at`, ...) are set in the same update, and `CHECK` constraints
   keep them consistent with the status.

Rules:

- Code **MUST NOT** update `status` except through the state machine's repository method.
- The conditional update on `status` is the concurrency guarantee. No separate distributed lock is
  needed for correctness. golang-013's lock **MAY** still be used to avoid duplicate side-effect
  work, but correctness must not depend on it.
- If the entity also carries a `version` column ([ADR database-007](../database/007-optimistic-locking.md)),
  increment it in the same update. Check the version (instead of the status) only when the caller
  supplied one.
- Transitions **SHOULD** be idempotent. Re-applying a transition that already happened (current
  status equals `$to` and the history row has the same idempotency key) returns success without
  side effects.
- A database-side transition table plus trigger is **only** allowed for entities written by several
  services or by ad-hoc SQL. It must be generated from, or tested against, the Go transition table.
- Errors are sentinels: `ErrInvalidTransition` (rejected by the domain, HTTP 409
  `INVALID_STATE_TRANSITION`) and `ErrStaleState` (lost the race, HTTP 409 `STATE_CONFLICT`).

### Schema (states match golang-013)

```sql
CREATE TYPE order_status AS ENUM
    ('pending', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded');

CREATE TABLE orders (
    id                  bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id         bigint NOT NULL,
    status              order_status NOT NULL DEFAULT 'pending',
    total_cents         bigint NOT NULL,
    version             bigint NOT NULL DEFAULT 1,
    created_at          timestamptz NOT NULL DEFAULT now(),
    updated_at          timestamptz NOT NULL DEFAULT now(),
    shipped_at          timestamptz,
    delivered_at        timestamptz,
    cancelled_at        timestamptz,
    cancellation_reason text,
    CONSTRAINT orders_shipped_at_consistent
        CHECK (shipped_at IS NULL OR status IN ('shipped', 'delivered', 'refunded')),
    CONSTRAINT orders_delivered_after_shipped
        CHECK (delivered_at IS NULL OR (shipped_at IS NOT NULL AND delivered_at >= shipped_at)),
    CONSTRAINT orders_cancel_reason
        CHECK (status <> 'cancelled' OR cancellation_reason IS NOT NULL)
);

CREATE TABLE order_status_history (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id        bigint NOT NULL REFERENCES orders (id),
    from_status     order_status NOT NULL,
    to_status       order_status NOT NULL,
    reason          text,
    actor_id        text,
    idempotency_key text,
    changed_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT order_status_history_idem UNIQUE (order_id, idempotency_key)
);
CREATE INDEX order_status_history_order_idx ON order_status_history (order_id, changed_at DESC);
CREATE INDEX orders_status_created_idx ON orders (status, created_at);
```

Allowed transitions (owned by golang-013): `pending → processing | cancelled`,
`processing → shipped | cancelled`, `shipped → delivered | refunded`, `delivered → refunded`.
`cancelled` and `refunded` are terminal.

### Repository: atomic transition

```go
var (
	ErrInvalidTransition = errors.New("invalid state transition")
	ErrStaleState        = errors.New("entity state changed concurrently")
)

type Transition struct {
	OrderID        int64
	From, To       order.Status
	Reason         string
	ActorID        string
	IdempotencyKey string
}

func (r *OrderRepository) ApplyTransition(ctx context.Context, t Transition) error {
	if !order.CanTransition(t.From, t.To) { // golang-013 transition table
		return fmt.Errorf("%w: %s -> %s", ErrInvalidTransition, t.From, t.To)
	}
	return withTx(ctx, r.db, func(tx *sql.Tx) error {
		res, err := tx.ExecContext(ctx, `
			UPDATE orders SET
			    status = $3,
			    version = version + 1,
			    updated_at = now(),
			    shipped_at   = CASE WHEN $3 = 'shipped'   THEN now() ELSE shipped_at END,
			    delivered_at = CASE WHEN $3 = 'delivered' THEN now() ELSE delivered_at END,
			    cancelled_at = CASE WHEN $3 = 'cancelled' THEN now() ELSE cancelled_at END,
			    cancellation_reason = CASE WHEN $3 = 'cancelled' THEN $4 ELSE cancellation_reason END
			WHERE id = $1 AND status = $2`,
			t.OrderID, t.From, t.To, t.Reason)
		if err != nil {
			return fmt.Errorf("transition order %d: %w", t.OrderID, err)
		}
		if n, _ := res.RowsAffected(); n == 0 {
			return fmt.Errorf("order %d not in %s: %w", t.OrderID, t.From, ErrStaleState)
		}
		if _, err := tx.ExecContext(ctx, `
			INSERT INTO order_status_history
			    (order_id, from_status, to_status, reason, actor_id, idempotency_key)
			VALUES ($1, $2, $3, $4, $5, NULLIF($6, ''))`,
			t.OrderID, t.From, t.To, t.Reason, t.ActorID, t.IdempotencyKey); err != nil {
			return fmt.Errorf("record history for order %d: %w", t.OrderID, err)
		}
		return r.outbox.Add(ctx, tx, order.StatusChanged{OrderID: t.OrderID, From: t.From, To: t.To})
	})
}
```

### Operations

- Find stuck entities with `orders_status_created_idx` (e.g. `processing` older than 24h) and alert.
- History tables grow without bound. Partition them by `changed_at` (declared with
  `PARTITION BY RANGE` when the table is created) once they exceed tens of millions of rows, and
  apply the retention policy.
- Adding a state means adding an enum value (`ALTER TYPE ... ADD VALUE`, its own migration) before
  deploying code that uses it. Removing a state follows expand/contract
  ([ADR database-003](../database/003-migrating-sql.md)).

### Testing

- Unit-test the Go transition table with a table-driven test over every (from, to) pair.
- Integration tests ([ADR database-004](../database/004-dockertest.md)) cover: two concurrent
  transitions from the same state (exactly one wins and the other gets `ErrStaleState`), history
  and outbox rows written atomically, and the `CHECK` constraints rejecting inconsistent timestamps.

## Consequences

### Positive

- One definition of allowed transitions, so the Go code and the database cannot drift.
- Race-free transitions without holding locks or relying on external lock services.
- Complete, queryable audit history written atomically with the change.

### Negative / Trade-offs

- Ad-hoc SQL can bypass the domain rules unless the optional trigger is installed.
- Enum changes need migrations sequenced ahead of code.
- History tables need partitioning and retention planning.

## Alternatives Considered

- **Stored procedure + transition table as the source of truth** (original proposal). Rejected:
  it duplicates the Go rules and puts business logic in PL/pgSQL, which is harder to test and debug.
- **`SELECT ... FOR UPDATE` then update.** Correct, but heavier than a single conditional update.
  Use it ([ADR database-008](../database/008-pessimistic-locking.md)) only when the transition must
  read other rows under lock.
- **Event sourcing.** Gives full history by construction, but adds too much complexity for most
  entities.
