# ADR backend-014: Automatic Provider Switching

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-008](008-use-circuit-breaker.md) (circuit breaker), [ADR backend-009](009-resiliency.md) (fallbacks), [ADR backend-010](010-config.md) (config), [ADR backend-015](015-global-config.md) (runtime settings); database-011 (idempotency) aligns with this ADR

## Context

Several capabilities are bought from interchangeable external providers: payment processors,
email and SMS gateways, CDNs. Pinning one provider makes us hostage to its outages and pricing;
switching by hand during an incident is slow and error-prone. We want to pick the best available
provider per request based on health, cost and latency, and fail over automatically.

The original ADR described a weighted-scoring switcher that retried a request on the *next*
provider after *any* error. For payments that can charge a customer twice: a timeout does not mean
the first provider did not process the charge. It also referenced a strategy (`"weighted"`) that
was not defined, a circuit-breaker API (`IsOpen`) different from ADR backend-008, and put provider
credentials in a YAML file. This revision keeps the design and makes failover safe.

## Decision

Calls to an interchangeable capability go through a **provider switcher**: an ordered set of
providers, each behind its own circuit breaker, selected by a configured strategy, with
**failover only when it is safe**.

### Rules

**Selection**

- Each provider implements a capability-specific interface (`PaymentProvider`, `SMSSender`);
  no `any`-typed request/response.
- Strategies (per capability, from config): `priority` (default — first healthy provider in
  configured order), `cost_optimized` (cheapest provider meeting minimum success rate and latency
  SLO), `weighted` (score = w₁·reliability + w₂·latency + w₃·cost, weights in config).
- A provider is *eligible* when its circuit breaker is not open
  ([ADR backend-008](008-use-circuit-breaker.md)) and it satisfies hard constraints (region/data
  residency, supported currency/country). Compliance constraints are filters, never weights.
- Health inputs (success rate, p95 latency) come from a rolling window (default 5 minutes) per
  provider; a minimum sample size applies before a provider's score is trusted.
- To avoid flapping, a switch away from the preferred provider sticks for a minimum dwell time
  (default 2 minutes) unless the current one also fails.
- Operators can pin or disable providers at runtime via the runtime settings service
  ([ADR backend-015](015-global-config.md)); strategy, order and weights are static config
  ([ADR backend-010](010-config.md)). Credentials come from the secret manager.

**Failover safety**

- Failover to another provider within the same request is allowed only when the first attempt
  **definitely did not take effect**: circuit open, connection refused / DNS failure before the
  request was sent, or an explicit provider response meaning "not processed" (e.g. `503` with no
  side effects documented, validation of unsupported feature).
- **Ambiguous outcomes** (timeouts, connection reset after send, `5xx` on non-idempotent
  operations) MUST NOT fail over for side-effecting operations (payments, sending messages where
  duplicates matter). The operation is marked `pending` and resolved by reconciliation (status
  query to the provider, or webhook), per the flow in
  [ADR backend-007](007-system-flow.md).
- Every side-effecting call carries our own idempotency key (the business operation ID), passed
  to providers that support one (database-011). The chosen provider is persisted with the
  operation before calling it, so retries and reconciliation target the same provider.
- Idempotent/read-only operations (status lookups, CDN fetches) may fail over on any transient
  error.

**Observability**

- Metrics: `provider_requests_total{capability, provider, outcome}`,
  `provider_request_duration_seconds{capability, provider}`,
  `provider_selected_total{capability, provider, reason}`.
- Each switch away from the preferred provider is logged at `WARN` with the reason.

### Interface and switcher

```go
type PaymentProvider interface {
    Name() string
    Charge(ctx context.Context, req ChargeRequest) (ChargeResult, error)
}

// ErrNotProcessed marks failures where the provider guarantees no side effect.
var ErrNotProcessed = errors.New("provider did not process the request")

type member struct {
    provider PaymentProvider
    breaker  *gobreaker.CircuitBreaker[ChargeResult]
}

type PaymentSwitcher struct {
    members  []member
    selector Selector // orders eligible members according to the strategy
    stats    *ProviderStats
    logger   *slog.Logger
}

func (s *PaymentSwitcher) Charge(ctx context.Context, req ChargeRequest) (ChargeResult, error) {
    var errs []error
    for _, m := range s.selector.Order(ctx, s.members, s.stats) {
        start := time.Now()
        res, err := m.breaker.Execute(func() (ChargeResult, error) {
            return m.provider.Charge(ctx, req) // req.IdempotencyKey = operation ID
        })
        s.stats.Record(m.provider.Name(), err, time.Since(start))
        if err == nil {
            return res, nil
        }
        errs = append(errs, fmt.Errorf("%s: %w", m.provider.Name(), err))

        safe := errors.Is(err, gobreaker.ErrOpenState) || errors.Is(err, ErrNotProcessed)
        if !safe {
            // Ambiguous outcome: never charge again elsewhere; caller marks the payment pending.
            return ChargeResult{}, fmt.Errorf("charge outcome unknown: %w", errors.Join(errs...))
        }
        s.logger.WarnContext(ctx, "payment provider failover",
            slog.String("provider", m.provider.Name()), slog.Any("error", err))
    }
    return ChargeResult{}, fmt.Errorf("no payment provider available: %w", errors.Join(errs...))
}
```

Provider adapters translate their SDK errors: connection failures before sending and documented
"not processed" responses are wrapped with `ErrNotProcessed`; everything else stays ambiguous.

### Cost-optimized selector

```go
func (c CostOptimized) Order(_ context.Context, ms []member, st *ProviderStats) []member {
    var ok, rest []member
    for _, m := range ms {
        if m.breaker.State() == gobreaker.StateOpen {
            continue
        }
        h := st.Snapshot(m.provider.Name())
        if h.Samples >= c.minSamples && h.SuccessRate >= c.minSuccessRate && h.P95 <= c.maxLatency {
            ok = append(ok, m)
        } else {
            rest = append(rest, m)
        }
    }
    slices.SortStableFunc(ok, func(a, b member) int { return cmp.Compare(c.cost[a.provider.Name()], c.cost[b.provider.Name()]) })
    return append(ok, rest...) // healthy-and-cheap first, then the rest as last resort
}
```

### Configuration

```bash
PAYMENTS_STRATEGY=cost_optimized          # priority | cost_optimized | weighted
PAYMENTS_PROVIDERS=stripe,adyen,paypal    # priority order
PAYMENTS_COST=stripe:2.9,adyen:2.6,paypal:3.4
PAYMENTS_MIN_SUCCESS_RATE=0.95
PAYMENTS_MAX_P95=3s
PAYMENTS_DWELL_TIME=2m
# credentials injected from the secret manager, e.g. STRIPE_API_KEY
```

### Testing

Fake providers simulate outages, "not processed" errors and timeouts. Tests assert that timeouts
on charges never fail over, that open circuits are skipped, that cost ordering respects health
thresholds and that dwell time prevents flapping.

## Consequences

### Positive

- Provider outages degrade to failover instead of downtime for safe cases.
- Cheaper providers are used automatically when healthy.
- Double side effects (double charges, duplicate SMS) are prevented by design.

### Negative / Trade-offs

- Ambiguous failures leave operations pending and require reconciliation flows per provider.
- Multiple provider integrations to build, test and keep certified.
- Scoring and thresholds need tuning; misconfiguration can route traffic to a worse provider.

## Alternatives Considered

- **Single provider with manual failover**: simple, but outages become our outages.
- **Fail over on any error**: rejected; unsafe for non-idempotent operations.
- **Pure round-robin load balancing**: ignores cost, health and compliance constraints.

## References

- [Stripe: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Google SRE: Load balancing in the frontend](https://sre.google/sre-book/load-balancing-frontend/)
