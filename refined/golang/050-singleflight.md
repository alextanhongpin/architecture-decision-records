# ADR golang-050: Singleflight (Duplicate Call Suppression)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges golang-087 (Singleflight). Related: [ADR golang-042](042-cache-patterns.md), [ADR golang-009](009-distributed-lock.md), [ADR golang-020](020-idempotency.md), [ADR golang-046](046-distributed-store.md), [ADR backend-035](../backend/035-redis-naming.md)

## Context

Under high concurrency many callers often request the same expensive result at the same moment: a hot
cache key expires, a report is requested by several users, an exchange rate is fetched by every
request. Without coordination each caller does the work, multiplying load on the database or
provider exactly when it is most fragile (thundering herd).

Singleflight lets one caller (the *executor*) do the work while concurrent callers for the same key
(the *waiters*) receive the same result. It is related to, but different from:

- a **distributed lock** ([ADR golang-009](009-distributed-lock.md)): exclusive access; the lock
  holder does work, others wait or fail, and they do not receive its result;
- **idempotency** ([ADR golang-020](020-idempotency.md)): the same request returns the same stored
  response for a long retention period (24h).

Singleflight only shares a result within one "session": the window in which calls for the key overlap.
Nothing is stored after the call completes.

## Decision

Use `golang.org/x/sync/singleflight` for in-process deduplication behind a small typed, context-aware
wrapper. For very hot keys shared by many instances, use the Redis-backed distributed singleflight
described below (package `dsync/rsingleflight`, [ADR golang-046](046-distributed-store.md)).

Rules:

1. Keys MUST identify the operation *and* its inputs (`user-profile:42`, `report:monthly:2026-11`).
   Never share one key across different operations; never use broad keys (`all_users`) that
   serialize unrelated work.
2. The shared function MUST NOT run on the first caller's cancellable context: if that caller
   disconnects, every waiter would fail. Run it on `context.WithoutCancel(ctx)` with its own timeout,
   and let each caller stop *waiting* when its own context is done (`DoChan` + `select`).
3. Errors are shared with all current waiters but never stored; the next call after completion
   retries. Do not cache errors through singleflight.
4. Callers MUST treat shared results as read-only (they receive the same pointer/slice).
5. Metrics: count executions vs shared results per **operation name**, not per key (keys are
   high-cardinality).
6. Singleflight is not a cache. Combine it with the cache-aside rules in
   [ADR golang-042](042-cache-patterns.md).

### In-process wrapper

```go
package singleflight

type Group[T any] struct {
    g       singleflight.Group
    Timeout time.Duration // bound for the shared work
}

// Do returns the result of fn for key, executing it at most once concurrently.
// shared reports whether the result came from another caller's execution.
func (g *Group[T]) Do(ctx context.Context, key string, fn func(context.Context) (T, error)) (v T, shared bool, err error) {
    ch := g.g.DoChan(key, func() (any, error) {
        ctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), g.Timeout)
        defer cancel()
        return fn(ctx)
    })
    select {
    case res := <-ch:
        if res.Err != nil {
            return v, res.Shared, res.Err
        }
        return res.Val.(T), res.Shared, nil
    case <-ctx.Done():
        return v, false, ctx.Err() // stop waiting; the shared work continues for others
    }
}
```

### Distributed singleflight (Redis)

Two roles: the **executor** acquires a lease lock and does the work; **waiters** wait for the result.

1. Executor election: `SET <key>:fetch <token> NX PX <lockTTL>` with a unique token so only the
   owner can renew or release it. The lock is renewed periodically while work is in progress. (Safe
   on a single Redis primary; not across failover, see [ADR golang-009](009-distributed-lock.md).)
2. The executor computes the value, stores it under `<key>` with a TTL, **publishes** a completion
   message on channel `<key>`, then releases the lock with a compare-and-delete script.
3. Waiters subscribe to `<key>` *before* re-checking the value (to avoid missing the
   notification), then wait for either the message, their own context deadline, or a periodic poll
   that checks whether the lock still exists. Lock TTL is not a useful completion signal because it
   can be extended. When notified or the lock is gone, they read `<key>`; if it is still missing,
   they fall back to executing themselves.
4. Keys follow `<env>:<service>:<entity>:<id>` ([ADR backend-035](../backend/035-redis-naming.md)).

```text
ok = SET key:fetch token NX PX lockTTL
if ok:                                  # executor
    go renew(key:fetch, token) until done
    v = load()
    SET key v PX ttl
    PUBLISH key "done"
    release(key:fetch, token)           # Lua compare-and-delete
    return v, shared=false
else:                                   # waiter
    sub = SUBSCRIBE key
    loop:
        if v = GET key: return v, shared=true
        select sub | poll(interval: EXISTS key:fetch) | ctx.Done
        if lock gone and GET key is empty: return load(), shared=false
```

### Testing

Start N goroutines on the same key with a slow function, assert it ran once (atomic counter) and all
callers got the same value; cancel one caller's context and assert the others still succeed.

## Consequences

### Positive

- Duplicate expensive work is eliminated during bursts; downstream load stays flat.
- Context handling prevents one cancelled caller from failing everyone.
- The distributed variant extends protection across instances for the hottest keys.

### Negative / Trade-offs

- A failure is amplified to every waiter in that window.
- Waiters' latency is tied to the executor's; a slow executor slows everyone (bounded by timeouts).
- The distributed variant adds Redis round trips, pub/sub and lock renewal complexity.

## Alternatives Considered

- **Custom TTL-caching singleflight:** rejected; caching belongs in the cache layer.
- **Distributed lock without result sharing:** waiters would still have to recompute or poll.

## References

- [`golang.org/x/sync/singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [Cache stampede](https://en.wikipedia.org/wiki/Cache_stampede)
