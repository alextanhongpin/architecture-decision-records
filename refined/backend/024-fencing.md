# ADR backend-024: Fencing Tokens for Distributed Locks

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR golang-009](../golang/009-distributed-lock.md) (Go lock implementation), [ADR backend-035](035-redis-naming.md) (key names), [ADR database-011](../database/011-idempotency.md) (idempotency), [ADR database-007](../database/007-optimistic-locking.md) (optimistic locking), [ADR database-008](../database/008-pessimistic-locking.md) (pessimistic locking), [ADR backend-022](022-thundering-herd.md) (cross-instance coalescing)

## Context

We use Redis for coordination: distributed locks, cross-instance singleflight and leader election.
A Redis lock with a TTL is only *advisory*. A holder can pause (GC, CPU starvation, network
partition) past the TTL, another process acquires the lock, and then the first holder wakes up and
writes anyway. Checking "do I still hold the lock?" right before writing does not help: the pause
can happen between the check and the write.

The fix is a **fencing token**: a number that increases every time the lock is granted, passed
along with every write, and checked **by the resource being written**, which rejects any token
lower than the highest it has seen.

The original ADR generated tokens correctly with `INCR`, but then validated them by re-reading the
lock key in Redis before acting — the check-then-act race fencing is meant to remove. It also used
go-redis v8, key names outside our convention, `interface{}`, and re-implemented idempotency in
Redis in a way that diverged from database-011.

## Decision

Any Redis lock that protects a side effect where a stale holder would cause damage MUST issue a
fencing token, and the protected resource MUST enforce it.

### Rules

1. **Token issuance.** Acquiring a lock atomically increments a per-resource counter and stores the
   token as the lock value (one Lua script). The fencing token is unique, so it also serves as the
   owner token that [ADR golang-009](../golang/009-distributed-lock.md) requires for safe release/extend. Keys follow ADR backend-035 (reserved `lock` namespace) and share a hash tag:
   `<env>:<service>:lock:{<entity>-<id>}` (TTL = operation timeout) and
   `<env>:<service>:lock:{<entity>-<id>}:fence` (TTL much longer than any lock, e.g. 7 days).
   If the counter is ever lost, the resource-side guard (rule 2) still rejects low tokens; for
   long-lived resources the counter is re-seeded from the stored maximum `fence_token`.
2. **Enforcement at the resource.** The write carries the token and is conditional on it:
   - Postgres: store `fence_token` on the row and update with
     `WHERE id = $1 AND fence_token < $2` (or `<=` for repeated writes by the same holder).
     Zero rows affected means the lock was lost: abort, do not retry with the same token.
   - External APIs: pass the token as a monotonic version / precondition if the API supports it;
     if it does not, the lock is not safe for that side effect and the operation must be made
     idempotent instead (database-011).
3. **No pre-write "validate token" round trip.** Re-reading the lock in Redis is allowed only as
   an optimization to stop early, never as the safety check.
4. **Release only your own lock** with a compare-and-delete script on the token.
5. **Where fencing is not needed.** Cross-instance singleflight for cache rebuilds (ADR
   backend-022) and other operations whose duplicate execution is harmless use a plain lock
   without fencing. Request idempotency uses `Idempotency-Key` per database-011, not this ADR.
6. **Prefer the database.** If the protected resource is a single Postgres database, use row locks
   or optimistic locking (database-007/008) and skip Redis entirely.

### Acquire and release (go-redis v9)

```go
package fencing

import (
	"context"
	"errors"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

var ErrLocked = errors.New("fencing: resource is locked")

var acquireScript = redis.NewScript(`
local token = redis.call('INCR', KEYS[2])
redis.call('EXPIRE', KEYS[2], ARGV[2])
if redis.call('SET', KEYS[1], token, 'PX', ARGV[1], 'NX') then
  return token
end
return false
`)

var releaseScript = redis.NewScript(`
if redis.call('GET', KEYS[1]) == ARGV[1] then
  return redis.call('DEL', KEYS[1])
end
return 0
`)

type Lock struct {
	rdb   *redis.Client
	key   string
	Token int64
}

// Acquire returns a lock with a fencing token strictly greater than any previous token.
func Acquire(ctx context.Context, rdb *redis.Client, lockKey, fenceKey string, ttl time.Duration) (*Lock, error) {
	const fenceTTL = 7 * 24 * 60 * 60 // seconds
	tok, err := acquireScript.Run(ctx, rdb, []string{lockKey, fenceKey}, ttl.Milliseconds(), fenceTTL).Int64()
	if errors.Is(err, redis.Nil) {
		return nil, ErrLocked
	}
	if err != nil {
		return nil, fmt.Errorf("acquire %s: %w", lockKey, err)
	}
	return &Lock{rdb: rdb, key: lockKey, Token: tok}, nil
}

func (l *Lock) Release(ctx context.Context) error {
	if err := releaseScript.Run(ctx, l.rdb, []string{l.key}, l.Token).Err(); err != nil {
		return fmt.Errorf("release %s: %w", l.key, err)
	}
	return nil
}
```

The counter is incremented even when acquisition fails; gaps in tokens are harmless, only
monotonicity matters.

### Enforcement in Postgres

```sql
ALTER TABLE invoices ADD COLUMN fence_token BIGINT NOT NULL DEFAULT 0;
```

```go
var ErrStaleToken = errors.New("fencing: stale token, lock lost")

func (r *InvoiceRepo) Finalize(ctx context.Context, id string, total int64, token int64) error {
	res, err := r.db.ExecContext(ctx, `
		UPDATE invoices
		SET status = 'finalized', total = $2, fence_token = $3
		WHERE id = $1 AND fence_token < $3`, id, total, token)
	if err != nil {
		return fmt.Errorf("finalize invoice %s: %w", id, err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return ErrStaleToken
	}
	return nil
}
```

### Usage

```go
keys := rediskey.New(cfg.Env, "billing")
// prod:billing:lock:{invoice-42} and prod:billing:lock:{invoice-42}:fence share one cluster slot.
lock, err := fencing.Acquire(ctx, rdb, keys.Lock("invoice", id), keys.Fence("invoice", id), 30*time.Second)
if errors.Is(err, fencing.ErrLocked) {
	return ErrBusy // caller retries later with backoff
}
if err != nil {
	return err
}
defer lock.Release(context.WithoutCancel(ctx))

total, err := computeTotal(ctx, id) // may be slow; lock may expire meanwhile
if err != nil {
	return err
}
if err := repo.Finalize(ctx, id, total, lock.Token); errors.Is(err, ErrStaleToken) {
	slog.WarnContext(ctx, "lost invoice lock before write", "invoice_id", id, "token", lock.Token)
	return nil // another holder took over; our result is discarded safely
}
```

### Monitoring

- `fencing_stale_writes_total{resource}`: writes rejected by the resource. A steady non-zero rate
  means lock TTLs are too short for the work.
- `fencing_lock_contention_total{resource}`: `ErrLocked` results.

## Consequences

### Positive

- Correctness no longer depends on timing assumptions (GC pauses, clock skew, partitions).
- Stale holders fail loudly and safely instead of silently overwriting newer data.

### Negative / Trade-offs

- Every protected resource needs a token column or equivalent precondition; side effects that
  cannot check tokens need idempotency instead.
- One extra Redis key per resource.
- Engineers must understand that the lock alone is not the safety mechanism.

## Alternatives Considered

- **Redis lock without fencing** — fine for efficiency (avoiding duplicate work), unsafe for
  correctness. Allowed only per rule 5.
- **Redlock across several Redis nodes** — still has no fencing and depends on timing. Rejected.
- **Validating the token in Redis before writing** (original) — reintroduces check-then-act. Rejected.
- **ZooKeeper/etcd leases** — provide revision numbers usable as fencing tokens; heavier to operate.
  Considered if we adopt one for other reasons.

## References

- [Martin Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Redis — Distributed locks](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/)
- [The Chubby lock service](https://research.google/pubs/pub27897/)
