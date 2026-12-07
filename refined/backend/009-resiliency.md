# ADR backend-009: Resiliency Patterns for Outbound Calls

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-008](008-use-circuit-breaker.md) (circuit breaker), [ADR backend-004](004-use-rate-limiting.md) (rate limiting), [ADR backend-022](022-thundering-herd.md) (jitter, herd effects), [ADR backend-010](010-config.md) (configuration); golang-007 (timeouts), golang-027 (retry mechanism), golang-049 (semaphore bulkhead), golang-061 (fallback) and database-011 (idempotency) align with this ADR

## Context

Network calls fail in many ways: timeouts, dropped connections, overloaded or crashed
dependencies, throttling. Without deliberate handling, a slow dependency exhausts our goroutines
and connections, retries multiply load at the worst moment, and one failure cascades through the
system.

The original ADR described six patterns with sample code that had real defects: retries decided
by matching error strings, jitter of only +10 %, a timeout helper that leaked a goroutine per call,
retries placed *inside* the circuit breaker, and a composite wrapper that did not compile. This
revision keeps all six patterns, fixes the guidance and defines how they compose.

## Decision

Every outbound dependency call is wrapped in a fixed, per-dependency **resiliency stack**,
configured from typed config. The patterns and their rules:

### 1. Timeouts (always)

- Every outbound call has a context deadline (golang-007); HTTP clients also set transport-level
  timeouts (dial, TLS handshake, response header).
- Timeouts are passed through `ctx` to the client library; we do not wrap blocking calls in
  goroutines with `select` (that leaks the goroutine when the call ignores `ctx`).
- Per-attempt timeout < overall request budget; the remaining budget is checked before retrying.

```go
func newHTTPClient(timeout time.Duration) *http.Client {
    return &http.Client{
        Timeout: timeout, // hard cap per attempt
        Transport: &http.Transport{
            DialContext:           (&net.Dialer{Timeout: 2 * time.Second, KeepAlive: 30 * time.Second}).DialContext,
            TLSHandshakeTimeout:   3 * time.Second,
            ResponseHeaderTimeout: timeout,
            IdleConnTimeout:       90 * time.Second,
            MaxIdleConnsPerHost:   32,
        },
    }
}
```

### 2. Retries (only when safe)

- Retry only **transient** failures: connection errors, timeouts, `429`, `502`, `503`, `504`.
  Classification uses `errors.Is/As` (`net.Error`, typed upstream errors), never string matching.
- Retry only **idempotent** operations: safe methods, or writes carrying an `Idempotency-Key`
  (database-011). Non-idempotent writes are not retried automatically.
- Exponential backoff with **full jitter** (`sleep = rand(0, min(cap, base·2^attempt))`),
  default 3 attempts, base 100 ms, cap 2 s; honor `Retry-After` when present.
- Retry at **one layer only** (the client closest to the dependency) to avoid multiplicative
  retries across layers.
- A **retry budget** caps retries to ~10 % of requests per dependency, so retries cannot amplify an
  outage ([ADR backend-022](022-thundering-herd.md)).
- Circuit-breaker rejections (`ErrOpenState`) are never retried.

```go
func Retry(ctx context.Context, cfg RetryConfig, op func(ctx context.Context) error) error {
    var err error
    for attempt := 0; attempt < cfg.MaxAttempts; attempt++ {
        if attempt > 0 {
            if !cfg.Budget.Withdraw() {
                return fmt.Errorf("retry budget exhausted: %w", err)
            }
            backoff := min(cfg.Cap, cfg.Base<<attempt)
            delay := time.Duration(rand.Int64N(int64(backoff))) // full jitter
            if ra, ok := RetryAfter(err); ok {
                delay = max(delay, ra)
            }
            timer := time.NewTimer(delay)
            select {
            case <-ctx.Done():
                timer.Stop()
                return errors.Join(err, ctx.Err())
            case <-timer.C:
            }
        }
        if err = op(ctx); err == nil || !cfg.Retryable(err) {
            return err
        }
    }
    return fmt.Errorf("after %d attempts: %w", cfg.MaxAttempts, err)
}

func isTransient(err error) bool {
    var ne net.Error
    var ue *UpstreamError // carries the HTTP status
    switch {
    case errors.Is(err, gobreaker.ErrOpenState), errors.Is(err, context.Canceled):
        return false
    case errors.Is(err, context.DeadlineExceeded), errors.As(err, &ne):
        return true
    case errors.As(err, &ue):
        return ue.Status == 429 || ue.Status == 502 || ue.Status == 503 || ue.Status == 504
    }
    return false
}
```

### 3. Circuit breaker

Per dependency, as specified in [ADR backend-008](008-use-circuit-breaker.md).

### 4. Rate limiting (outbound)

Calls to quota-bound dependencies use a client-side limiter in *wait* mode
(`rate.Limiter.Wait(ctx)`), so we stay under the provider's quota instead of collecting `429`s
([ADR backend-004](004-use-rate-limiting.md)). Inbound rate limiting is covered by the same ADR.

### 5. Bulkhead

- Concurrency to each dependency is capped with a weighted semaphore
  (`golang.org/x/sync/semaphore`) sized from config, so one slow dependency cannot consume every
  goroutine or connection (golang-049).
- Acquisition respects `ctx`; when the bulkhead is full the call fails fast with a typed
  `ErrBulkheadFull` rather than queueing indefinitely.
- Separate pools (connection pools, worker pools) for critical vs. non-critical work.

```go
func (b *Bulkhead) Do(ctx context.Context, op func(context.Context) error) error {
    acquireCtx, cancel := context.WithTimeout(ctx, b.maxWait)
    defer cancel()
    if err := b.sem.Acquire(acquireCtx, 1); err != nil {
        return fmt.Errorf("bulkhead %s: %w", b.name, ErrBulkheadFull)
    }
    defer b.sem.Release(1)
    return op(ctx)
}
```

### 6. Fallback

- Fallbacks are explicit, per use case (golang-061): cached or stale data, replica reads,
  defaults, alternative providers ([ADR backend-014](014-autoswitch.md)), or graceful
  degradation of a non-essential feature.
- A fallback MUST be cheaper and more reliable than the primary and MUST NOT depend on the same
  failing component. Silently returning fake data for critical paths (payments, balances) is not
  allowed; those fail visibly.
- Every fallback use is counted (`fallback_total{dependency, kind}`) and logged once.

### Composition order

From outermost to innermost:

```text
request deadline (ctx)
  └─ bulkhead (cap concurrency)
       └─ retry (transient + idempotent only, with budget)
            └─ outbound rate limiter (wait)
                 └─ circuit breaker
                      └─ per-attempt timeout → call
fallback is applied by the caller around the whole stack
```

```go
func (c *Client) call(ctx context.Context, op func(context.Context) error) error {
    return c.bulkhead.Do(ctx, func(ctx context.Context) error {
        return Retry(ctx, c.retry, func(ctx context.Context) error {
            if err := c.limiter.Wait(ctx); err != nil {
                return err
            }
            _, err := c.breaker.Execute(func() (struct{}, error) {
                attemptCtx, cancel := context.WithTimeout(ctx, c.attemptTimeout)
                defer cancel()
                return struct{}{}, op(attemptCtx)
            })
            return err
        })
    })
}
```

### Configuration

Each dependency has a typed config block loaded at startup ([ADR backend-010](010-config.md)),
not a package-level map:

```go
type DependencyConfig struct {
    Timeout        time.Duration `env:"TIMEOUT"         envDefault:"2s"`
    RetryAttempts  int           `env:"RETRY_ATTEMPTS"  envDefault:"3"`
    RetryBase      time.Duration `env:"RETRY_BASE"      envDefault:"100ms"`
    RateLimitRPS   float64       `env:"RATE_LIMIT_RPS"  envDefault:"0"` // 0 = unlimited
    BulkheadSize   int64         `env:"BULKHEAD_SIZE"   envDefault:"20"`
}
```

### Pattern selection

| Failure type | Patterns |
|---|---|
| Network timeouts / transient errors | Timeout + retry with jitter + circuit breaker |
| Dependency outage | Circuit breaker + fallback |
| Dependency slowness / resource contention | Timeout + bulkhead |
| Provider quotas / overload | Outbound rate limiting + `Retry-After` handling |

### Testing

Each client has tests with a fault-injecting fake: transient errors are retried within the
budget, non-idempotent calls are not retried, open circuits are not retried, the bulkhead rejects
when full, and deadlines are respected end to end.

## Consequences

### Positive

- Partial failures stay partial; dependencies get room to recover.
- Retries help with transient blips without amplifying outages.
- One documented order of wrappers makes behavior predictable across services.

### Negative / Trade-offs

- More configuration per dependency and more moving parts to observe.
- Small latency overhead per call (semaphore, breaker bookkeeping).
- Misconfigured stacks (too aggressive retries, too small bulkheads) can reject legitimate
  traffic; settings are reviewed with production metrics.

## Alternatives Considered

- **Service mesh only (retries/timeouts in Envoy)**: cannot see idempotency or application
  errors and easily causes double retries; we may use mesh timeouts as an outer safety net only.
- **Ad-hoc handling per call site**: inconsistent and untested; replaced by the shared stack.

## References

- [AWS Builders' Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Google SRE Book: Handling Overload](https://sre.google/sre-book/handling-overload/)
- Michael Nygard, *Release It!*, 2nd ed.
- [Azure resiliency patterns](https://learn.microsoft.com/azure/architecture/patterns/category/resiliency)
