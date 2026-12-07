# ADR database-019: Safe Update Patterns

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-007](007-optimistic-locking.md) (version column), [ADR database-008](008-pessimistic-locking.md), [ADR database-010](010-state-machine.md), [ADR golang-018](../golang/018-errors-management.md), [ADR database-013](013-logging.md)

## Context

Most data bugs under concurrency come from the "select, decide in Go, update" pattern done
without protection, which leads to lost updates, double transitions and negative stock. There are
several safe patterns, and each fits a different situation:

- a **conditional (compare-and-set) update** that encodes the precondition in the `WHERE`
  clause;
- **optimistic locking** with a version column;
- **pessimistic locking** with `SELECT ... FOR UPDATE`;
- **set-based batch updates**.

The original draft had a number of problems:

- It listed "conditional update" and "compare-and-swap" as two different patterns, though they
  are the same thing.
- A `BEFORE UPDATE` trigger incremented `version`, which double-increments when combined with the
  `version = version + 1` statements required by [ADR database-007](007-optimistic-locking.md).
- The payment example set a status (`partial_payment`) that its own `CHECK` constraint forbids,
  and it stored money as `float64`.
- It returned results with an embedded `Error` field instead of Go errors.
- It retried `status_mismatch` conflicts blindly, re-running the same doomed statement.

## Decision

Every update of shared state MUST use one of four patterns, chosen with the table below. The
precondition is always enforced by the database in the same statement or transaction as the
write, never by a separate read. Conflicts surface as **sentinel errors** checked with
`errors.Is` and are mapped to HTTP only at the transport layer
([ADR golang-018](../golang/018-errors-management.md)).

| Situation | Pattern |
|---|---|
| Single-row state transition or counter with a simple rule | **1. Conditional update (CAS)** |
| Client edits an aggregate it read earlier (forms, `If-Match`) | **2. Optimistic locking** ([ADR database-007](007-optimistic-locking.md)) |
| Complex logic over one or more rows that must not interleave, short duration | **3. Pessimistic lock** ([ADR database-008](008-pessimistic-locking.md)) |
| Same change to many rows | **4. Set-based batch update** |

### Rules

- **No unprotected read-modify-write.** An `UPDATE` whose new values were computed from a
  prior unlocked `SELECT` MUST carry a precondition (`WHERE status = $expected`,
  `WHERE version = $expected`) or run under `FOR UPDATE`.
- **Version column.** `version BIGINT NOT NULL DEFAULT 1` is incremented only by the statement
  (`version = version + 1`), never by a trigger ([ADR database-007](007-optimistic-locking.md)).
  Every pattern that modifies an aggregate bumps it, so optimistic writers notice changes made
  through CAS or pessimistic paths too.
- **Triggers MAY maintain audit data only.** For example `updated_at`, or appending to a
  `*_status_history` table. Triggers MUST NOT change business columns.
- **Disambiguate zero rows.** When an update affects zero rows, the repository checks existence
  (`SELECT status, version ... WHERE id = $1`) only to choose the error: `ErrNotFound`,
  `ErrVersionConflict` or `ErrInvalidTransition`. It MUST NOT then retry the write with the
  freshly read values on behalf of a client.
- **Retries.**
  - `ErrInvalidTransition` is never retried; the state is simply not what the caller assumed.
  - `ErrVersionConflict` is retried only when the whole read-modify-write runs on the server: at
    most 3 attempts with jittered backoff, re-reading and re-applying the command each time
    ([ADR database-007](007-optimistic-locking.md)).
  - Serialization failures and deadlocks (SQLSTATE `40001`, `40P01`) are retried by the
    transaction helper.
- **Pessimistic locks are short.** No network calls while holding `FOR UPDATE`. Use
  `FOR UPDATE NOWAIT` or a `lock_timeout` where waiting is worse than failing. Lock rows in a
  consistent order (by primary key) to avoid deadlocks.
- **Batches are bounded.** Set-based updates touch at most a few thousand rows per statement.
  Larger changes are chunked with keyset pagination, each chunk in its own transaction. A batch
  either requires all rows to match (all-or-nothing, checked via the affected-row count in the
  same transaction) or explicitly reports which IDs were skipped. Callers choose one.
- **Money is exact.** Use `NUMERIC` in SQL and integer minor units or a decimal type in Go,
  never `float64`.
- State transitions follow the allowed-transition table of
  [ADR database-010](010-state-machine.md). The CAS `WHERE status = ANY($allowed_from)` enforces it.

### Schema

```sql
CREATE TABLE orders (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id   UUID NOT NULL,
    status        TEXT NOT NULL DEFAULT 'pending'
                  CHECK (status IN ('pending', 'partially_paid', 'paid', 'processing', 'cancelled', 'failed')),
    amount_cents  BIGINT NOT NULL CHECK (amount_cents > 0),
    paid_cents    BIGINT NOT NULL DEFAULT 0 CHECK (paid_cents >= 0 AND paid_cents <= amount_cents),
    version       BIGINT NOT NULL DEFAULT 1,
    updated_by    UUID,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    status_changed_at TIMESTAMPTZ
);

CREATE TABLE order_status_history (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id    UUID NOT NULL REFERENCES orders(id),
    from_status TEXT,
    to_status   TEXT NOT NULL,
    changed_by  UUID,
    changed_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit-only trigger: no version changes, no business columns.
CREATE FUNCTION orders_audit() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    NEW.updated_at := now();
    IF NEW.status IS DISTINCT FROM OLD.status THEN
        NEW.status_changed_at := now();
        INSERT INTO order_status_history (order_id, from_status, to_status, changed_by)
        VALUES (NEW.id, OLD.status, NEW.status, NEW.updated_by);
    END IF;
    RETURN NEW;
END $$;

CREATE TRIGGER trg_orders_audit BEFORE UPDATE ON orders
    FOR EACH ROW EXECUTE FUNCTION orders_audit();
```

### Repository (essential code)

```go
package order

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"github.com/google/uuid"
)

var (
	ErrNotFound          = errors.New("order not found")
	ErrVersionConflict   = errors.New("order version conflict")
	ErrInvalidTransition = errors.New("invalid order status transition")
	ErrOverpayment       = errors.New("payment exceeds outstanding amount")
)

// 1. Conditional update (CAS): the precondition lives in the WHERE clause.
func (r *Repo) Transition(ctx context.Context, id uuid.UUID, from []string, to string, by uuid.UUID) (int64, error) {
	var version int64
	err := r.db.QueryRowContext(ctx, `
		UPDATE orders
		SET status = $1, updated_by = $2, version = version + 1
		WHERE id = $3 AND status = ANY($4)
		RETURNING version`,
		to, by, id, from).Scan(&version)
	if errors.Is(err, sql.ErrNoRows) {
		return 0, r.explain(ctx, id, ErrInvalidTransition)
	}
	if err != nil {
		return 0, fmt.Errorf("transition order %s to %s: %w", id, to, err)
	}
	return version, nil
}

// 1b. CAS with arithmetic: partial payments without read-modify-write.
func (r *Repo) ApplyPayment(ctx context.Context, id uuid.UUID, cents int64, by uuid.UUID) (status string, err error) {
	err = r.db.QueryRowContext(ctx, `
		UPDATE orders
		SET paid_cents = paid_cents + $1,
		    status = CASE WHEN paid_cents + $1 = amount_cents THEN 'paid' ELSE 'partially_paid' END,
		    updated_by = $2, version = version + 1
		WHERE id = $3
		  AND status IN ('pending', 'partially_paid')
		  AND paid_cents + $1 <= amount_cents
		RETURNING status`,
		cents, by, id).Scan(&status)
	if errors.Is(err, sql.ErrNoRows) {
		return "", r.explain(ctx, id, ErrOverpayment) // or ErrInvalidTransition, see explain
	}
	if err != nil {
		return "", fmt.Errorf("apply payment to order %s: %w", id, err)
	}
	return status, nil
}

// 2. Optimistic locking: expected version supplied by the caller (e.g. from If-Match).
func (r *Repo) Update(ctx context.Context, o *Order) error {
	err := r.db.QueryRowContext(ctx, `
		UPDATE orders
		SET customer_id = $1, amount_cents = $2, updated_by = $3, version = version + 1
		WHERE id = $4 AND version = $5
		RETURNING version`,
		o.CustomerID, o.AmountCents, o.UpdatedBy, o.ID, o.Version).Scan(&o.Version)
	if errors.Is(err, sql.ErrNoRows) {
		return r.explain(ctx, o.ID, ErrVersionConflict)
	}
	if err != nil {
		return fmt.Errorf("update order %s: %w", o.ID, err)
	}
	return nil
}

// 3. Pessimistic lock: complex logic that must not interleave; no I/O inside fn.
func (r *Repo) WithLocked(ctx context.Context, id uuid.UUID, fn func(*Order) error) error {
	return r.tx.WithTx(ctx, func(tx *sql.Tx) error {
		o, err := r.getForUpdate(ctx, tx, id) // SELECT ... FOR UPDATE
		if err != nil {
			return err
		}
		if err := fn(o); err != nil {
			return err
		}
		_, err = tx.ExecContext(ctx, `
			UPDATE orders SET status = $1, amount_cents = $2, updated_by = $3, version = version + 1
			WHERE id = $4`,
			o.Status, o.AmountCents, o.UpdatedBy, o.ID)
		if err != nil {
			return fmt.Errorf("update locked order %s: %w", id, err)
		}
		return nil
	})
}

// 4. Set-based batch, all-or-nothing.
func (r *Repo) CancelAll(ctx context.Context, ids []uuid.UUID, by uuid.UUID) error {
	return r.tx.WithTx(ctx, func(tx *sql.Tx) error {
		res, err := tx.ExecContext(ctx, `
			UPDATE orders SET status = 'cancelled', updated_by = $1, version = version + 1
			WHERE id = ANY($2) AND status IN ('pending', 'partially_paid')`,
			by, ids)
		if err != nil {
			return fmt.Errorf("cancel %d orders: %w", len(ids), err)
		}
		if n, _ := res.RowsAffected(); n != int64(len(ids)) {
			return fmt.Errorf("cancel orders: %d of %d eligible: %w", n, len(ids), ErrInvalidTransition)
		}
		return nil // rollback on error undoes the partial update
	})
}

// explain is only for choosing the error after a zero-row update.
func (r *Repo) explain(ctx context.Context, id uuid.UUID, conflict error) error {
	var exists bool
	if err := r.db.QueryRowContext(ctx, `SELECT EXISTS (SELECT 1 FROM orders WHERE id = $1)`, id).Scan(&exists); err != nil {
		return fmt.Errorf("check order %s: %w", id, err)
	}
	if !exists {
		return fmt.Errorf("order %s: %w", id, ErrNotFound)
	}
	return fmt.Errorf("order %s: %w", id, conflict)
}
```

Arrays are passed as Go slices with pgx (`database/sql` + `lib/pq` users wrap them in
`pq.Array`). At the transport layer, `ErrNotFound` → 404 `ORDER_NOT_FOUND`,
`ErrVersionConflict` → 409/412 `VERSION_CONFLICT`, `ErrInvalidTransition` and `ErrOverpayment`
→ 409 `INVALID_STATE_TRANSITION` / `PAYMENT_EXCEEDS_BALANCE`.

### Monitoring

- `db_update_conflicts_total{entity,kind}` with kind `version|transition|not_found`. A rising
  version-conflict rate points at hot aggregates that may need splitting or CAS instead of
  whole-object writes.
- Lock waits and deadlocks come from the server-side logging in
  [ADR database-013](013-logging.md) (`log_lock_waits`).

## Consequences

### Positive

- Lost updates and double transitions are impossible by construction, because the database
  enforces every precondition.
- Simple transitions need one round trip and no transaction.
- Errors are typed and consistent, with one mapping to HTTP.
- History is captured for every status change regardless of which pattern wrote it.

### Negative / Trade-offs

- Developers must pick a pattern consciously; code review checks for unprotected writes.
- CAS statements carry business rules in SQL, so they need integration tests against real
  PostgreSQL ([ADR database-004](004-dockertest.md)).
- Pessimistic locks reduce throughput on hot rows and can deadlock if lock order is ignored.
- All-or-nothing batches fail entirely when one row is ineligible; callers that want partial
  success must use the reporting variant.

## Alternatives Considered

- **Select-then-update without preconditions:** simplest code, incorrect under concurrency.
  Rejected.
- **`SERIALIZABLE` isolation everywhere:** correct, but higher abort rates and retries
  everywhere. Used selectively for multi-row invariants that the patterns above cannot express.
- **Trigger-maintained version:** double increments and hidden behavior. Rejected (see
  database-007).
