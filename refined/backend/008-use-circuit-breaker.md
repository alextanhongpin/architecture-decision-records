# ADR backend-008: Circuit Breakers for Remote Dependencies

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-009](009-resiliency.md) (resiliency overview), [ADR backend-004](004-use-rate-limiting.md), [ADR backend-005](005-use-healthcheck.md), [ADR backend-014](014-autoswitch.md); golang-007 (timeouts) aligns with this ADR

## Context

When a dependency degrades, callers that keep sending requests waste threads, connections and
latency budget on calls that will fail, and the extra load slows the dependency's recovery.
Timeouts bound each call but do not stop the flood. We need callers to *fail fast* while a
dependency is unhealthy and to probe it carefully before resuming.

The original ADR contained a partial hand-written breaker (missing `currentState` and
`toNewGeneration`) closely copying `sony/gobreaker`, a Redis pub/sub "distributed" breaker, an
"adaptive" breaker that mutated private fields, and an HTTP wrapper that returned both a response
and an error for 5xx (leaking response bodies). This revision standardizes on a maintained
library and clarifies what counts as a failure.

## Decision

Every call to a remote dependency (another service, third-party API, message broker, secondary
data store) goes through a **circuit breaker** in addition to a timeout. We use
`github.com/sony/gobreaker/v2` rather than maintaining our own implementation.

States: **closed** (calls pass, failures counted) → **open** (calls fail immediately with
`gobreaker.ErrOpenState`) → after `Timeout`, **half-open** (up to `MaxRequests` trial calls; success
closes, failure re-opens).

Rules:

- **Granularity:** one breaker per dependency, or per dependency + operation when endpoints fail
  independently (e.g. `payments:create` vs `payments:refund`). Never per end user — that is rate
  limiting ([ADR backend-004](004-use-rate-limiting.md)).
- **Order of wrappers:** timeout inside the breaker; retries *outside* the breaker, and
  `ErrOpenState` / `ErrTooManyRequests` are never retried
  ([ADR backend-009](009-resiliency.md)).
- **What counts as failure:** only errors that indicate dependency health — connection errors,
  timeouts (`context.DeadlineExceeded`), 5xx and 429 responses. Client errors (4xx except 429),
  validation errors and the *caller's* cancellation (`context.Canceled`) count as success for
  the breaker. This is configured with `IsSuccessful`.
- **Trip condition:** default is ≥ 5 consecutive failures, or ≥ 50 % failures over at least 20
  requests within the `Interval`. Thresholds are per dependency config, documented next to the
  client.
- **Fallback:** callers decide what an open circuit means for the use case — cached/stale data,
  a default, an alternative provider ([ADR backend-014](014-autoswitch.md)) or a fast
  `503`/error. Fallbacks must not call the same failing dependency.
- **Observability:** every state change is logged (`WARN`, keys `breaker`, `from`, `to`) and
  exported as `circuit_breaker_state{breaker}` (0 closed, 1 half-open, 2 open) plus
  `circuit_breaker_requests_total{breaker, result}`. Alert when a breaker stays open > 1 minute
  or flaps (> 5 transitions in 5 minutes).
- **Health checks:** an open breaker never makes our own `/readyz` fail
  ([ADR backend-005](005-use-healthcheck.md)).
- **Scope of state:** breakers are per instance by default; each replica learns independently,
  which is simple and good enough. Shared state (in Redis, keys per
  [ADR backend-035](035-redis-naming.md)) is only justified for quota-limited third parties
  where every probe is costly, and needs its own ADR-level justification per case.
- **Primary database:** not wrapped by default; connection pool limits, query timeouts and
  readiness already cover it, and there is rarely a useful fallback.

### Settings

```go
import "github.com/sony/gobreaker/v2"

func newBreaker[T any](name string, logger *slog.Logger) *gobreaker.CircuitBreaker[T] {
    return gobreaker.NewCircuitBreaker[T](gobreaker.Settings{
        Name:        name,
        MaxRequests: 1,                // trial calls in half-open
        Interval:    60 * time.Second, // reset counts periodically while closed
        Timeout:     30 * time.Second, // open → half-open
        ReadyToTrip: func(c gobreaker.Counts) bool {
            return c.ConsecutiveFailures >= 5 ||
                (c.Requests >= 20 && c.TotalFailures*2 >= c.Requests)
        },
        IsSuccessful: func(err error) bool {
            var ce *ClientError // 4xx other than 429
            return err == nil || errors.Is(err, context.Canceled) || errors.As(err, &ce)
        },
        OnStateChange: func(name string, from, to gobreaker.State) {
            logger.Warn("circuit breaker state changed",
                slog.String("breaker", name),
                slog.String("from", from.String()),
                slog.String("to", to.String()))
            breakerState.WithLabelValues(name).Set(float64(to))
        },
    })
}
```

Non-critical dependencies MAY use faster settings (3 consecutive failures, 10 s timeout,
`MaxRequests: 3`).

### HTTP client integration

```go
var ErrUpstream = errors.New("upstream unavailable")

type ClientError struct{ Status int }

func (e *ClientError) Error() string { return fmt.Sprintf("upstream client error: %d", e.Status) }

// breaker is a *gobreaker.CircuitBreaker[*Payment]; the body is decoded inside the
// closure so the timeout context stays valid while reading.
func (c *PaymentClient) GetPayment(ctx context.Context, id string) (*Payment, error) {
    ctx, cancel := context.WithTimeout(ctx, c.timeout)
    defer cancel()

    p, err := c.breaker.Execute(func() (*Payment, error) {
        req, err := http.NewRequestWithContext(ctx, http.MethodGet, c.baseURL+"/payments/"+id, nil)
        if err != nil {
            return nil, err
        }
        resp, err := c.http.Do(req)
        if err != nil {
            return nil, err
        }
        defer resp.Body.Close()

        switch {
        case resp.StatusCode >= 500 || resp.StatusCode == http.StatusTooManyRequests:
            return nil, fmt.Errorf("%w: status %d", ErrUpstream, resp.StatusCode)
        case resp.StatusCode >= 400:
            return nil, &ClientError{Status: resp.StatusCode}
        }
        var out Payment
        if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
            return nil, fmt.Errorf("decode payment: %w", err)
        }
        return &out, nil
    })
    if errors.Is(err, gobreaker.ErrOpenState) || errors.Is(err, gobreaker.ErrTooManyRequests) {
        return nil, fmt.Errorf("payments: %w", ErrUpstream) // fail fast, caller may fall back
    }
    if err != nil {
        return nil, fmt.Errorf("get payment %s: %w", id, err)
    }
    return p, nil
}
```

### Fallback example

```go
func (s *CatalogService) Product(ctx context.Context, id string) (*Product, error) {
    p, err := s.client.Product(ctx, id) // breaker inside client
    if err == nil {
        return p, nil
    }
    if errors.Is(err, ErrUpstream) {
        if cached, ok := s.cache.Get(ctx, id); ok {
            return cached, nil // stale but useful
        }
    }
    return nil, fmt.Errorf("get product %s: %w", id, err)
}
```

### Testing

Breaker behavior is tested with a fake dependency: N failures open the circuit, calls during
open return `ErrOpenState` without reaching the fake, and after `Timeout` (injected short in
tests) a success closes it. Client errors must not open the circuit.

## Consequences

### Positive

- Fast, predictable failures instead of piling up on timeouts during dependency outages.
- Reduced load on struggling dependencies helps them recover.
- A maintained library removes subtle concurrency bugs from our code.
- Consistent metrics and logs show dependency health across services.

### Negative / Trade-offs

- Thresholds need tuning per dependency; badly tuned breakers flap or open on noise.
- Per-instance state means each replica discovers an outage separately (a few extra failed
  calls per replica).
- An open breaker rejects some requests that might have succeeded; fallbacks must be designed per
  use case.

## Alternatives Considered

- **Own implementation**: rejected; duplicates gobreaker with more risk.
- **Service mesh outlier detection (Envoy/Istio) only**: useful at the connection level and may be
  used in addition, but cannot classify application errors or provide per-operation fallbacks.
- **Distributed breaker by default**: extra Redis dependency and coordination latency for little
  gain in most cases.
- **Error-weighted "error budget" breakers**: weighting timeouts/latency higher is possible via
  `ReadyToTrip` but adds tuning complexity; not the default.

## References

- [Martin Fowler: CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [sony/gobreaker](https://github.com/sony/gobreaker)
- [Marc Brooker: Will circuit breakers solve my problems?](https://brooker.co.za/blog/2022/02/16/circuit-breakers.html)
- Michael Nygard, *Release It!*, 2nd ed.
