# ADR database-008: Pessimistic Locking

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-007](../database/007-optimistic-locking.md), [ADR golang-017](../golang/017-locking-strategy.md), [ADR golang-009](../golang/009-distributed-lock.md), [ADR backend-024](../backend/024-fencing.md), [ADR database-024](../database/024-postgres-job-queue.md)

## Context

Some operations must not interleave at all: debiting a balance, reserving the last units of stock,
running a singleton maintenance task. With high contention, optimistic locking
([ADR database-007](../database/007-optimistic-locking.md)) degenerates into retry storms; there we
want writers to queue or fail fast instead. Table-level locks are far too coarse.

The original ADR had serious defects we correct here:

- Session-level advisory locks (`pg_advisory_lock`) were taken through a `*sql.DB` pool, so the
  unlock could run on a different connection than the lock — the lock leaked until that
  connection closed.
- `pg_try_advisory_lock` was described as "lock with timeout"; it never waits.
- It shipped a second Redis Redlock implementation (on the obsolete `go-redis/v8`) that duplicated
  the distributed-lock ADRs and lacked fencing tokens.

Terminology follows [ADR database-007](../database/007-optimistic-locking.md): *pessimistic* =
acquire the lock before reading; *distributed lock* = cross-process mutual exclusion outside a
single database transaction.

## Decision

Inside PostgreSQL we use, in order of preference:

1. **Row locks** — `SELECT ... FOR UPDATE` (or `FOR NO KEY UPDATE`) inside a short transaction, for
   read-modify-write of specific rows.
2. **`FOR UPDATE SKIP LOCKED`** — for claiming work items
   ([ADR database-024](../database/024-postgres-job-queue.md)).
3. **Transaction-scoped advisory locks** — `pg_advisory_xact_lock` / `pg_try_advisory_xact_lock`,
   for serializing work that has no single row to lock (e.g. "one invoice run per tenant").

Cross-service locks that are not tied to a database transaction use the distributed lock from
[ADR golang-009](../golang/009-distributed-lock.md) / [ADR golang-017](../golang/017-locking-strategy.md)
with fencing tokens ([ADR backend-024](../backend/024-fencing.md)); this ADR does not define another
Redis lock. In-process coordination uses `sync.Mutex` ([ADR golang-017](../golang/017-locking-strategy.md)).

Rules:

- Lock-holding transactions **MUST** be short and **MUST NOT** perform network calls (HTTP, queues,
  other services) while holding locks.
- Every lock-taking transaction **MUST** bound waiting: `SET LOCAL lock_timeout = '2s'` or `NOWAIT`.
  A lock timeout (SQLSTATE `55P03`) maps to the sentinel `ErrLockUnavailable`.
- When several rows are locked, they **MUST** be locked in a deterministic order
  (`ORDER BY id ... FOR UPDATE`) to avoid deadlocks. Deadlocks (`40P01`) and serialization failures
  (`40001`) are retried with the whole transaction, at most 3 times.
- Advisory locks **MUST** be the `_xact_` variants inside a transaction. Session-level advisory
  locks are allowed only on a dedicated `*sql.Conn` held for the duration, with `defer` unlock on
  that same connection.
- Advisory lock keys use the two-`int4` form `(namespace, id)` or a 64-bit hash of a documented
  string key (`"invoice-run:<tenant_id>"`); namespaces are registered constants.
- Use `FOR NO KEY UPDATE` when not changing key columns, to avoid blocking inserts of rows that
  reference the locked row via foreign keys.

### Row lock: reserve inventory

```go
var (
	ErrInsufficientStock = errors.New("insufficient stock")
	ErrLockUnavailable   = errors.New("resource is locked, try again")
)

func (r *InventoryRepository) Reserve(ctx context.Context, itemID int64, qty int) error {
	return withTx(ctx, r.db, func(tx *sql.Tx) error {
		if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '2s'`); err != nil {
			return fmt.Errorf("set lock_timeout: %w", err)
		}
		var available int
		err := tx.QueryRowContext(ctx, `
			SELECT quantity - reserved_quantity
			FROM inventory_items
			WHERE id = $1
			FOR NO KEY UPDATE`, itemID).Scan(&available)
		if err != nil {
			return fmt.Errorf("lock item %d: %w", itemID, mapLockErr(err))
		}
		if available < qty {
			return ErrInsufficientStock
		}
		if _, err := tx.ExecContext(ctx, `
			UPDATE inventory_items SET reserved_quantity = reserved_quantity + $1
			WHERE id = $2`, qty, itemID); err != nil {
			return fmt.Errorf("reserve item %d: %w", itemID, err)
		}
		return nil
	})
}

func mapLockErr(err error) error {
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) && pgErr.Code == "55P03" { // lock_not_available
		return fmt.Errorf("%w: %w", ErrLockUnavailable, err)
	}
	return err
}
```

`withTx` begins a transaction, runs the function, commits, rolls back on error and retries the
whole function on `40P01`/`40001` up to 3 times.

### Locking several rows (transfer)

```go
// Lock both accounts in id order so concurrent transfers A→B and B→A cannot deadlock.
rows, err := tx.QueryContext(ctx, `
	SELECT id, balance_cents FROM accounts
	WHERE id = ANY($1)
	ORDER BY id
	FOR NO KEY UPDATE`, []int64{fromID, toID})
```

### Advisory lock: one run per tenant

```go
const lockNSInvoiceRun int32 = 1001 // registered advisory-lock namespace

// RunInvoices returns ErrLockUnavailable immediately if another instance is already running.
func (s *Service) RunInvoices(ctx context.Context, tenantID int32) error {
	return withTx(ctx, s.db, func(tx *sql.Tx) error {
		var acquired bool
		if err := tx.QueryRowContext(ctx,
			`SELECT pg_try_advisory_xact_lock($1, $2)`, lockNSInvoiceRun, tenantID,
		).Scan(&acquired); err != nil {
			return fmt.Errorf("advisory lock tenant %d: %w", tenantID, err)
		}
		if !acquired {
			return ErrLockUnavailable
		}
		return s.generateInvoices(ctx, tx, tenantID) // lock released at COMMIT/ROLLBACK
	})
}
```

### Choosing a mechanism

| Use case | Mechanism |
|---|---|
| Balance debit, stock reservation, hot-row read-modify-write | `SELECT ... FOR (NO KEY) UPDATE` |
| Claiming jobs/outbox rows | `FOR UPDATE SKIP LOCKED` |
| Serialize a task with no natural row (per tenant, per report) | `pg_try_advisory_xact_lock` |
| User edits over think-time, low contention | Optimistic locking ([ADR database-007](../database/007-optimistic-locking.md)) |
| Mutual exclusion across services / non-DB resources | Distributed lock + fencing ([ADR golang-009](../golang/009-distributed-lock.md)) |
| Within one process | `sync.Mutex` ([ADR golang-017](../golang/017-locking-strategy.md)) |

### Monitoring

- Export lock wait time and `ErrLockUnavailable`/deadlock counts per operation.
- Alert on `pg_stat_activity` sessions with `wait_event_type = 'Lock'` older than a few seconds and
  on `deadlocks` in `pg_stat_database`.
- Enable `log_lock_waits = on` with `deadlock_timeout` (default 1s) in PostgreSQL.

## Consequences

### Positive

- Guaranteed mutual exclusion for hot rows without retry storms.
- Locks are released automatically at transaction end; no leaked advisory locks.
- One clear place for database locks; distributed locks are not duplicated.

### Negative / Trade-offs

- Writers on the same row are serialized, limiting throughput on hot rows.
- Long transactions or network calls under lock cause pile-ups; requires discipline and timeouts.
- Deadlock retry logic is required for multi-row locking.

## Alternatives Considered

- **Session-level advisory locks via the pool** — rejected (leaks; see Context).
- **Table locks (`LOCK TABLE`)** — rejected except inside migrations.
- **`SERIALIZABLE` isolation everywhere** — correct but shifts the cost to frequent retries; used
  selectively where a set of rows (not one row) must be consistent.
- **Redis Redlock in this ADR** — removed; owned by [ADR golang-009](../golang/009-distributed-lock.md).
