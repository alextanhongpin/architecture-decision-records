# ADR golang-053: Application-Level Load Balancing and Autoswitch

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-014](../backend/014-autoswitch.md), [ADR backend-008](../backend/008-use-circuit-breaker.md), [ADR golang-095 (rate limit)](095-rate-limit.md)

## Context

Load balancing distributes work across several targets according to a heuristic. Infrastructure load
balancers already do this across instances of our own services. Inside the application we have the
same need for other purposes:

- **A/B testing** – split requests between two implementations (or variants) in a controlled ratio.
- **Autoswitch (failover)** – switch between equivalent providers based on their health. With several
  payment providers (e.g. Stripe and PayPal), when one fails we route to the other until it recovers.
  This helps when a provider is unreliable or rate-limited.
- **Credential rotation** – for scraping or quota-limited APIs, switch API keys when one key hits its
  rate limit.

These all share one shape: several interchangeable targets behind one interface, plus a selection
strategy.

## Decision

We implement a small, generic in-process balancer over interchangeable implementations of the same
interface, with pluggable selection strategies and health tracking.

Rules:

1. Targets MUST implement the same port interface (e.g. `PaymentGateway`); callers depend only on the
   interface and do not know a balancer exists.
2. Supported strategies:
   - **weighted** (A/B, canary): pick by weight; assignment MUST be sticky per subject (hash of
     user/tenant ID) so a user consistently sees one variant;
   - **priority failover** (autoswitch): use the highest-priority healthy target;
   - **round-robin** among healthy targets (spreading quota across API keys).
3. Health per target is tracked with a circuit breaker ([ADR backend-008](../backend/008-use-circuit-breaker.md)).
   A target returning rate-limit errors (`429`, honoring `Retry-After`) is marked unavailable until
   then.
4. Failover MUST only retry on another target when the operation is safe to repeat: reads, or writes
   protected by an idempotency key. A payment whose outcome is unknown MUST be reconciled, not resent
   to a different provider.
5. Every call records which target served it (`slog` key `target`, metric label), so A/B results and
   failovers are observable.
6. Business-level provider selection (cost, regional rules, success rates) follows
   [ADR backend-014](../backend/014-autoswitch.md); this ADR covers the in-process mechanism.

```go
type Target[T any] struct {
    Name     string
    Impl     T
    Weight   int // weighted strategy
    Priority int // failover strategy (lower = preferred)
    Breaker  *Breaker
}

// Failover returns the first healthy target by priority.
func Failover[T any](targets []Target[T]) (Target[T], error) {
    for _, t := range targets { // sorted by Priority
        if t.Breaker.Allow() {
            return t, nil
        }
    }
    return Target[T]{}, ErrNoHealthyTarget
}
```

## Consequences

### Positive

- Provider outages and rate limits degrade gracefully instead of failing requests.
- A/B tests and canaries need no infrastructure changes.
- One mechanism for failover, experiments and quota spreading.

### Negative / Trade-offs

- Providers are rarely perfectly interchangeable; mapping differences (fees, features, error codes)
  must be handled in each adapter.
- Failover for non-idempotent operations is dangerous and needs reconciliation.
- Sticky weighted routing needs a stable subject ID.
