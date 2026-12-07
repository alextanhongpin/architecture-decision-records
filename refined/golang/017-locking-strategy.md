# ADR golang-017: Choosing a Locking Strategy

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-009](009-distributed-lock.md), [ADR database-007](../database/007-optimistic-locking.md), [ADR database-008](../database/008-pessimistic-locking.md), [ADR golang-091](091-flock.md)

## Context

Race conditions show up at different scopes: goroutines inside one process, replicas of one
service, and concurrent transactions on the same rows. Teams tend to reach for a distributed lock
for all of them, which adds infrastructure and failure modes where a database constraint, a row
lock or a per-key mutex would be simpler and safer.

The original ADR duplicated the Redis lock implementation from
[ADR golang-009](009-distributed-lock.md) and contained two bugs worth calling out: a keyed mutex
that deleted the map entry on unlock while other goroutines could still be waiting on that mutex
(breaking exclusion), and session-level `pg_advisory_lock`/`pg_advisory_unlock` issued through a
`*sql.DB` pool, where lock and unlock can run on different connections.

## Decision

Use the narrowest mechanism that guarantees correctness, in this order of preference:

| Need | Mechanism |
|---|---|
| Prevent duplicates / enforce invariants in data | Database constraints (`UNIQUE`, `CHECK`, `EXCLUDE`), `INSERT ... ON CONFLICT`, idempotency keys |
| Concurrent updates to the same row(s) | Optimistic locking with a `version` column ([ADR database-007](../database/007-optimistic-locking.md)); `SELECT ... FOR UPDATE` when contention is high ([ADR database-008](../database/008-pessimistic-locking.md)) |
| Serialize a multi-statement operation on one key, already in a transaction | `pg_advisory_xact_lock` ([ADR golang-009](009-distributed-lock.md)) |
| Goroutines in one process | `sync.Mutex` / `sync.RWMutex`, a keyed mutex, or channel ownership |
| Exactly one replica runs a job / leader duties | Redis lease lock with fencing ([ADR golang-009](009-distributed-lock.md)) |
| Ordered per-key processing at high throughput | Partition by key (queue partitions, or hash-to-worker) so no lock is needed |
| One process per host (CLI, cron) | File lock ([ADR golang-091](091-flock.md)) |

Rules:

- Lock granularity MUST be per resource (`user:<id>`), never global, unless the operation is
  truly global.
- Every blocking acquisition MUST be bounded by a context deadline; local locks are held only for
  in-memory critical sections and MUST NOT be held across network or disk I/O.
- When several locks are needed, acquire them in a consistent (sorted) order to avoid deadlocks.
- Session-level advisory locks require a dedicated `*sql.Conn`; prefer the transaction-scoped
  variant.
- Queue partitioning MUST route all messages for a key to the same partition and process each
  partition sequentially; workers stop via context cancellation
  ([ADR golang-005](005-graceful-shutdown.md)).
- Lock acquisition counts, wait time and hold time SHOULD be exported as metrics.

### Keyed mutex (in-process)

Reference-counted so an entry is removed only when no goroutine holds or waits on it:

```go
type KeyedMutex struct {
	mu    sync.Mutex
	locks map[string]*refMutex
}

type refMutex struct {
	sync.Mutex
	refs int
}

func (k *KeyedMutex) Lock(key string) (unlock func()) {
	k.mu.Lock()
	if k.locks == nil {
		k.locks = make(map[string]*refMutex)
	}
	m, ok := k.locks[key]
	if !ok {
		m = &refMutex{}
		k.locks[key] = m
	}
	m.refs++
	k.mu.Unlock()

	m.Lock()
	return func() {
		m.Unlock()
		k.mu.Lock()
		if m.refs--; m.refs == 0 {
			delete(k.locks, key)
		}
		k.mu.Unlock()
	}
}

// usage
unlock := km.Lock("user:" + userID)
defer unlock()
```

For deduplicating concurrent identical reads, use `singleflight` instead of a mutex
([ADR golang-050](050-singleflight.md)).

### Optimistic locking (preferred for row updates)

```go
res, err := uow.Executor(ctx, r.DB).ExecContext(ctx,
	`UPDATE accounts SET balance = $1, version = version + 1 WHERE id = $2 AND version = $3`,
	acc.Balance, acc.ID, acc.Version)
if err != nil {
	return fmt.Errorf("update account %s: %w", acc.ID, err)
}
if n, _ := res.RowsAffected(); n == 0 {
	return ErrConcurrentUpdate // caller reloads and retries (ADR golang-027)
}
```

### Partitioned processing (no lock)

```go
func partitionFor(key string, n int) int {
	h := fnv.New32a()
	h.Write([]byte(key))
	return int(h.Sum32() % uint32(n))
}

// Each partition has one goroutine consuming its channel in order.
p.queues[partitionFor(task.Key, len(p.queues))] <- task
```

## Consequences

### Positive
- Most races are solved by the database, which is already the source of truth, with no extra
  infrastructure.
- Distributed locks are used only where necessary, keeping their failure modes contained.
- A shared decision table gives reviewers a clear standard.

### Negative / Trade-offs
- Optimistic locking pushes retry handling to callers.
- Partitioning requires a queue or router that preserves key affinity.
- In-process locks give no protection across replicas; reviewers must check the scope.

## Alternatives Considered
- **Distributed lock for everything** — simple mental model, but adds latency and an extra
  dependency, and is unsafe without fencing. Rejected as the default.
- **A generic multi-backend lock manager** — hides the important differences between lock types.
  Rejected.

## References
- [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [sync package](https://pkg.go.dev/sync)
