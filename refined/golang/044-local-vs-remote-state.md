# ADR golang-044: Local vs Remote (Distributed) State

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges golang-065 (Distributed vs Local State). Related: [ADR golang-046](046-distributed-store.md), [ADR golang-042](042-cache-patterns.md), [ADR golang-047 (rate limit)](047-rate-limit.md), [ADR backend-004](../backend/004-use-rate-limiting.md), [ADR backend-008](../backend/008-use-circuit-breaker.md), [ADR backend-035](../backend/035-redis-naming.md), [ADR golang-061](061-fallback-pattern.md)

## Context

Many building blocks keep state: counters, circuit breakers, rate limiters, caches, idempotency
records, locks. Each can be implemented with:

- **Local state** – in the memory of one process (atomics, mutex-protected maps). Fast (nanoseconds),
  no network dependency, but every instance has its own view, and state is lost on restart.
- **Remote (distributed) state** – in a shared store (Redis, Postgres, etcd). All instances share one
  view, state survives restarts, but every operation costs a network round trip (sub-millisecond to
  milliseconds) and the store becomes a dependency that can fail.
- **Hybrid state** – a local fast path periodically reconciled with remote state.

The original ADRs on this topic were a stub and a long catalog of implementations. The decision
matrix there also mislabeled local state as "eventually consistent" and Redis-backed state as
"strongly consistent"; neither is accurate (see below).

## Decision

**Start with local state; move to remote state only when correctness requires a single view across
instances; use hybrid state when remote state is required but too slow or too fragile on the hot
path.**

Rules:

1. Local state is the default for anything whose correctness does not depend on other instances:
   per-instance concurrency limits, local caches, per-instance circuit breakers, metrics.
2. Remote state MUST be used when the guarantee is global: per-customer rate limits across instances
   ([ADR backend-004](../backend/004-use-rate-limiting.md)), idempotency records, distributed locks,
   quotas, counters that must survive restarts.
3. Hybrid state MAY be used when a global guarantee is needed but approximate enforcement is
   acceptable, e.g. a local circuit breaker that also opens when the shared breaker state says so,
   synced every few seconds.
4. Every remote-state component MUST define its **failure mode** when the store is unavailable:
   fail open (allow, degrade to local state) or fail closed (reject). The choice is documented per
   component and implemented via the fallback pattern ([ADR golang-061](061-fallback-pattern.md)).
5. Remote operations MUST be atomic on the store side: Lua scripts or `MULTI` (`TxPipeline`) in
   Redis, single SQL statements or transactions in Postgres. Read-modify-write from Go is forbidden.
6. Remote keys MUST follow `<env>:<service>:<entity>:<id>[:<attr>]` and carry a TTL
   ([ADR backend-035](../backend/035-redis-naming.md)).
7. Packaging: distributed implementations live in store-prefixed packages under `dsync`, local ones
   under `syncx`, with the same interface
   ([ADR golang-046](046-distributed-store.md)), so callers can swap them.
8. Background goroutines writing to remote state (e.g. hybrid sync) MUST be bounded, use timeouts and
   log failures with `slog`, never `fmt.Printf`.

### Consistency, correctly stated

| Pattern | Within one instance | Across instances | Latency | Failure impact | Use for |
|---|---|---|---|---|---|
| Local | Linearizable | Independent views (no shared guarantee) | ns | Lost on restart | Per-instance limits, L1 cache, local breakers |
| Remote | Linearizable per key on a single primary | Shared view; may lose recent writes on failover with async replication | sub-ms–ms | Store outage affects callers | Global limits, idempotency, locks, quotas |
| Hybrid | Linearizable locally | Approximate; converges within the sync interval | ns on hot path | Degrades to local | Breakers, approximate global limits |

### Example: one interface, two implementations

```go
type Counter interface {
    IncrBy(ctx context.Context, n int64) (int64, error)
    Get(ctx context.Context) (int64, error)
}

// Local.
type LocalCounter struct{ v atomic.Int64 }

func (c *LocalCounter) IncrBy(_ context.Context, n int64) (int64, error) { return c.v.Add(n), nil }
func (c *LocalCounter) Get(_ context.Context) (int64, error)            { return c.v.Load(), nil }

// Remote (Redis). INCRBY and EXPIRE run atomically in MULTI/EXEC.
type RedisCounter struct {
    Client redis.Cmdable
    Key    string // e.g. "prod:billing:quota:cust_42"
    TTL    time.Duration
}

func (c *RedisCounter) IncrBy(ctx context.Context, n int64) (int64, error) {
    var incr *redis.IntCmd
    _, err := c.Client.TxPipelined(ctx, func(p redis.Pipeliner) error {
        incr = p.IncrBy(ctx, c.Key, n)
        p.Expire(ctx, c.Key, c.TTL)
        return nil
    })
    if err != nil {
        return 0, fmt.Errorf("incr %s: %w", c.Key, err)
    }
    return incr.Val(), nil
}

func (c *RedisCounter) Get(ctx context.Context) (int64, error) {
    v, err := c.Client.Get(ctx, c.Key).Int64()
    if errors.Is(err, redis.Nil) {
        return 0, nil
    }
    if err != nil {
        return 0, fmt.Errorf("get %s: %w", c.Key, err)
    }
    return v, nil
}
```

Distributed rate limiting uses the token bucket / GCRA Lua script defined in
[ADR golang-047 (rate limit)](047-rate-limit.md); circuit breaker semantics follow
[ADR backend-008](../backend/008-use-circuit-breaker.md). We do not maintain separate
implementations here.

### Testing

- Local implementations: concurrent tests with `-race`.
- Remote implementations: run the same contract test suite against `miniredis` (fast) and a real
  Redis via testcontainers (behavioral fidelity), including store-unavailable scenarios to verify the
  declared failure mode.

## Consequences

### Positive

- Simple, fast local state wherever it is enough; network dependencies only where they buy a real
  guarantee.
- Shared interfaces let us move a component from local to remote without touching callers.
- Explicit failure modes prevent a Redis outage from becoming a full outage by accident.

### Negative / Trade-offs

- Local state gives each instance its own limits: N instances allow N× the configured rate.
- Remote state adds latency and an operational dependency.
- Hybrid state is the hardest to reason about and debug; use it sparingly.

## References

- [Redis transactions](https://redis.io/docs/latest/develop/interact/transactions/)
- [Patterns of Distributed Systems](https://martinfowler.com/articles/patterns-of-distributed-systems/)
- [The Go Memory Model](https://go.dev/ref/mem)
