# ADR golang-061: Fallback Pattern for Non-Critical Infrastructure Errors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-044](044-local-vs-remote-state.md), [ADR golang-048](048-logging-errors.md), [ADR golang-042](042-cache-patterns.md), [ADR golang-018](018-errors-management.md)

## Context

Go's error handling is explicit: the caller handles each error right after the call. Some errors,
however, should not fail the request, yet must not disappear silently either. They are usually
infrastructure errors in non-critical paths:

- the Redis-backed rate limiter cannot reach Redis – we would rather fall back to an in-memory limiter
  than reject every request;
- the cache is down – we read from the database;
- a metrics or analytics sink is unavailable – we drop the data point.

If every library decides on its own to swallow such errors, outages go unnoticed; if every library
returns them, a cache outage becomes a full outage.

## Decision

Components that depend on non-critical infrastructure accept an **`OnError` handler** and a
**fallback**. The handler is how the owner is notified; the fallback is what runs instead.

Rules:

1. Such components MUST expose an `OnError func(ctx context.Context, err error)` field (public field,
   per [ADR golang-035](035-constructor.md)) and, where meaningful, a `Fallback` implementation of the
   same interface (e.g. a local rate limiter behind a Redis one, [ADR golang-044](044-local-vs-remote-state.md)).
2. On an infrastructure error, the component calls `OnError` and then uses the fallback (or a
   documented default such as "allow"). The request continues.
3. If `OnError` is nil, the component MUST panic on the first infrastructure error. This forces the
   owner to decide explicitly how such failures are handled instead of silently inheriting a default.
   Wiring code typically sets `OnError` to log with `slog` at `WARN` and increment a metric – that
   is the single log line for a handled error ([ADR golang-048](048-logging-errors.md)).
4. Only infrastructure errors are eligible. Domain/validation errors and errors in critical paths
   (payments, writes of record) MUST be returned, never swallowed.
5. Each component documents its fallback behavior (fail open vs fail closed).

```go
type RateLimiter struct {
    Primary  Limiter                                  // e.g. Redis GCRA
    Fallback Limiter                                  // e.g. in-memory token bucket
    OnError  func(ctx context.Context, err error)     // required
}

func (r *RateLimiter) Allow(ctx context.Context, key string) (Result, error) {
    res, err := r.Primary.Allow(ctx, key)
    if err == nil {
        return res, nil
    }
    if r.OnError == nil {
        panic(fmt.Sprintf("ratelimit: infrastructure error with no OnError handler: %v", err))
    }
    r.OnError(ctx, fmt.Errorf("primary limiter: %w", err))
    return r.Fallback.Allow(ctx, key)
}

// wiring
rl := &RateLimiter{Primary: redisLimiter, Fallback: localLimiter,
    OnError: func(ctx context.Context, err error) {
        slog.WarnContext(ctx, "rate limiter degraded", "error", err)
        degradedTotal.Inc()
    }}
```

## Consequences

### Positive

- Infrastructure outages degrade service instead of failing every request.
- Failures stay visible through a handler the owner controls.
- Panicking without a handler surfaces the missing decision during development and tests.

### Negative / Trade-offs

- A panic in production is possible if wiring is incomplete; startup checks and tests must cover it.
- Fallbacks weaken guarantees (local limits are per instance); this must be acceptable per component.
- High-volume `OnError` calls during an outage need rate-limited logging.
