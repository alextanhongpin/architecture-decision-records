# ADR golang-009: Distributed Lock

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-017](017-locking-strategy.md), [ADR backend-024](../backend/024-fencing.md), [ADR backend-004](../backend/004-use-rate-limiting.md), [ADR backend-035](../backend/035-redis-naming.md)

## Context

When a service runs as several replicas, `sync.Mutex` cannot stop two instances from running the
same exclusive work (a nightly settlement job, refreshing a shared token, reconciling one
account). We need a lock that spans processes.

A distributed lock is a *lease*: the holder can pause (GC, network partition) past its TTL while
another instance acquires the lock. Without a fencing token the old holder can still write and
corrupt data. The original ADR omitted fencing, used `EXPIRE` with whole seconds (truncating
sub-second TTLs), recommended "proceed in degraded mode" when the lock backend errored, used a lock
as a rate limiter, and built its own table-based lock in Postgres instead of advisory locks. This
version fixes those points. Choosing *whether* a distributed lock is the right tool is covered in
[ADR golang-017](017-locking-strategy.md).

## Decision

We provide one small `lock` package (the single Redis lock implementation, using go-redis v9) with two backends — Redis (lease with owner token) and
Postgres (transaction-scoped advisory lock) — and a `WithLock` helper. Locks are for
**efficiency** (avoid duplicate work) unless combined with a fencing token checked by the
resource, which is required whenever correctness depends on exclusivity.

Rules:

- Lock keys follow the Redis naming convention ([ADR backend-035](../backend/035-redis-naming.md)):
  `<env>:<service>:lock:<id>` (the id names the resource, e.g. `settlement-2026-12-06`); they always have a TTL.
- Acquire with a unique owner token (`SET key token NX PX ttl`): random by default, or the fencing
  token itself when fencing is enabled ([ADR backend-024](../backend/024-fencing.md)). Release and extend only via Lua
  scripts that compare the token (`GET == token`). Use millisecond commands (`PX`, `PEXPIRE`).
- Every acquisition MUST be bounded by a context deadline ([ADR golang-007](007-timeouts.md)); use
  `TryLock` for "skip if someone else is doing it" jobs and blocking `Lock` with jittered retry
  only where waiting is meaningful.
- TTL MUST exceed the expected critical section; long sections MUST renew in the background at
  TTL/3 and **cancel the work context** when renewal fails (lock lost).
- When correctness depends on exclusivity, the lock returns a monotonically increasing fencing
  token (`INCR <key>:fence`), and the protected write MUST check it (e.g.
  `UPDATE ... WHERE fence_token < $1`) per [ADR backend-024](../backend/024-fencing.md).
- If the lock backend is unavailable, the operation MUST fail (or be retried later); never
  proceed without the lock.
- For work that already happens inside a Postgres transaction, prefer
  `pg_advisory_xact_lock` — released automatically at commit/rollback and safe with connection
  pools. Session-level `pg_advisory_lock` MUST NOT be used through `*sql.DB` (lock and unlock may run
  on different pooled connections).
- Locks MUST NOT be used for rate limiting (use [ADR backend-004](../backend/004-use-rate-limiting.md))
  or as a substitute for idempotency or database constraints.
- Redlock (multi-master) is not used; a single Redis primary plus fencing is our standard.
- Leader election uses the same lease + renew loop; the leader stops leader duties as soon as a
  renewal fails.

### Redis backend

```go
package lock

var ErrNotAcquired = errors.New("lock: not acquired")
var ErrLost = errors.New("lock: lost")

var (
	releaseScript = redis.NewScript(`if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("DEL", KEYS[1]) else return 0 end`)
	extendScript  = redis.NewScript(`if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("PEXPIRE", KEYS[1], ARGV[2]) else return 0 end`)
)

type Locker struct{ Client *redis.Client }

type Lease struct {
	key, token string
	Fence      int64 // monotonically increasing fencing token
	client     *redis.Client
}

func (l *Locker) TryLock(ctx context.Context, key string, ttl time.Duration) (*Lease, error) {
	token := rand.Text() // crypto/rand, Go 1.24+
	ok, err := l.Client.SetNX(ctx, key, token, ttl).Result()
	if err != nil {
		return nil, fmt.Errorf("lock %s: %w", key, err)
	}
	if !ok {
		return nil, ErrNotAcquired
	}
	fence, err := l.Client.Incr(ctx, key+":fence").Result()
	if err != nil {
		_ = releaseScript.Run(ctx, l.Client, []string{key}, token).Err()
		return nil, fmt.Errorf("lock %s: fence: %w", key, err)
	}
	return &Lease{key: key, token: token, Fence: fence, client: l.Client}, nil
}

func (s *Lease) Extend(ctx context.Context, ttl time.Duration) error {
	n, err := extendScript.Run(ctx, s.client, []string{s.key}, s.token, ttl.Milliseconds()).Int()
	if err != nil {
		return fmt.Errorf("extend %s: %w", s.key, err)
	}
	if n == 0 {
		return ErrLost
	}
	return nil
}

func (s *Lease) Release(ctx context.Context) error {
	n, err := releaseScript.Run(ctx, s.client, []string{s.key}, s.token).Int()
	if err != nil {
		return fmt.Errorf("release %s: %w", s.key, err)
	}
	if n == 0 {
		return ErrLost // expired and possibly taken by someone else
	}
	return nil
}
```

### WithLock: renew and cancel on loss

```go
// WithLock runs fn while holding key. fn's context is cancelled if the lease is lost.
func (l *Locker) WithLock(ctx context.Context, key string, ttl time.Duration, fn func(ctx context.Context, fence int64) error) error {
	lease, err := l.TryLock(ctx, key, ttl)
	if err != nil {
		return err
	}
	workCtx, cancel := context.WithCancelCause(ctx)
	defer cancel(nil)

	done := make(chan struct{})
	go func() {
		t := time.NewTicker(ttl / 3)
		defer t.Stop()
		for {
			select {
			case <-done:
				return
			case <-t.C:
				if err := lease.Extend(workCtx, ttl); err != nil {
					cancel(fmt.Errorf("%w: %w", ErrLost, err))
					return
				}
			}
		}
	}()

	fnErr := fn(workCtx, lease.Fence)
	close(done)

	relCtx, relCancel := context.WithTimeout(context.WithoutCancel(ctx), 2*time.Second)
	defer relCancel()
	return errors.Join(fnErr, lease.Release(relCtx))
}
```

Usage — a job that must run on only one replica:

```go
err := locker.WithLock(ctx, "prod:billing:lock:settlement-2026-12-06", time.Minute,
	func(ctx context.Context, fence int64) error {
		return settlement.Run(ctx, fence) // writes check fence_token
	})
if errors.Is(err, lock.ErrNotAcquired) {
	return nil // another replica is doing it
}
```

### Postgres backend (inside a transaction)

```go
func (s *Service) Reconcile(ctx context.Context, accountID string) error {
	return s.UoW.Do(ctx, func(ctx context.Context) error {
		// Released automatically on commit/rollback; uses hashtextextended for a stable 64-bit key.
		_, err := uow.Executor(ctx, s.DB).ExecContext(ctx,
			`SELECT pg_advisory_xact_lock(hashtextextended($1, 0))`, "reconcile:"+accountID)
		if err != nil {
			return fmt.Errorf("advisory lock: %w", err)
		}
		return s.reconcile(ctx, accountID)
	})
}
```

Use `pg_try_advisory_xact_lock` for the non-blocking variant.

### Testing

Redis locks are tested against `miniredis` (use `FastForward` to simulate expiry) and a real
Redis in CI; Postgres advisory locks against dockertest/testcontainers. Tests cover mutual
exclusion under concurrency, release-by-non-owner being rejected, expiry handover, and
cancellation of `fn` when renewal fails.

## Consequences

### Positive
- Duplicate work across replicas is prevented with a small, well-understood API.
- Owner tokens and Lua scripts prevent releasing someone else's lock.
- Fencing tokens make the pattern safe for correctness-critical writes.
- Advisory transaction locks reuse existing Postgres infrastructure without extra tables.

### Negative / Trade-offs
- Adds a dependency on Redis availability for the guarded operations.
- Fencing requires the protected resource to store and compare tokens.
- A single Redis primary can lose a lock on failover; fencing, not the lock, guarantees safety.

## Alternatives Considered
- **Redlock** — more infrastructure, still unsafe without fencing (Kleppmann). Rejected.
- **Custom lock table in Postgres** — reimplements advisory locks with cleanup jobs. Rejected.
- **etcd/Consul sessions** — strong guarantees, but extra infrastructure we do not otherwise run.
  Acceptable if a team already operates them.

## References
- [Redis distributed lock pattern](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/)
- Martin Kleppmann, [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [PostgreSQL advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)
