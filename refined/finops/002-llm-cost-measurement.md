# ADR finops-002: LLM Cost Measurement and Optimization

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR finops-001](001-rationality.md), [ADR backend-012](../backend/012-use-metrics.md), [ADR backend-013](../backend/013-logging.md)

## Context

LLM features are billed per token, with prices that differ by provider, model, token type
(input, cached input, cache writes, output, reasoning) and mode (interactive vs batch).
Costs can spike with a prompt change or a traffic surge, and must be attributed to teams,
features and customers. The original ADR hard-coded a 2024 price table for models that have
since been superseded, stamped every price with `time.Now()` as its "last updated" date,
returned a cost of 0 for unknown models, never filled `TotalTokens`, ignored cached and
batch pricing, routed requests to named legacy models, and used an alert threshold of
"$0.001 per token" (i.e. $1,000 per million tokens). It also deployed with the `latest`
image tag and non-canonical health endpoints.

## Decision

We meter **every** LLM call through one client wrapper that records the provider-reported
token usage by token type, computes cost from a **versioned, dated price table loaded from
configuration**, attributes it to team/feature/customer, and enforces budgets. Cost is
always expressed as a formula over token counts and prices; no ADR, dashboard or code path
embeds vendor prices as constants. Monthly totals are reconciled with invoices.

### Cost formula

Prices are per million tokens (MTok), as providers publish them.

```
cost = ( uncached_input × p_in
       + cache_read     × p_cache_read
       + cache_write    × p_cache_write
       + output         × p_out )            # output includes reasoning/thinking tokens
       / 1,000,000
       × mode_factor                          # 1.0 interactive; batch discount factor if batch
```

**Illustrative example** (hypothetical prices, not any vendor's list price, recorded
2026-12-06): `p_in = $2.00`, `p_cache_read = $0.20`, `p_cache_write = $2.50`,
`p_out = $10.00` per MTok. A request with a 2,000-token prompt of which 1,500 tokens are a
cache hit, plus 400 output tokens:

| Component | Tokens | Cost |
|---|---|---|
| Uncached input | 500 | 500 × 2.00 / 1e6 = $0.00100 |
| Cache read | 1,500 | 1,500 × 0.20 / 1e6 = $0.00030 |
| Output | 400 | 400 × 10.00 / 1e6 = $0.00400 |
| **Total** | | **$0.00530** |

Without caching the same request costs 2,000 × 2.00 / 1e6 + $0.004 = $0.00800. At
1,000,000 requests/month: $5,300 vs $8,000, a 33.75% saving. With a hypothetical batch
factor of 0.5, the cached request would cost $0.00265.

### Rules

- All LLM calls **MUST** go through the shared client wrapper; direct SDK calls fail code
  review.
- Token counts **MUST** come from the provider's response usage fields (or batch result
  files), not from local estimates; local tokenizers are used only for pre-flight budget
  checks.
- The price table is configuration: `provider, model, token_type, price_per_mtok,
  currency, effective_from, source_url`. A price change is a new row with a new
  `effective_from`; cost is computed with the price effective at request time.
- An **unknown model or token type is an error**: the request is recorded with
  `cost_status = unpriced`, a counter is incremented, and an alert fires. Cost is never
  silently 0.
- Every request records `provider, model, team, feature, customer_id (if B2B), request_id,
  token counts by type, cost, cost_status, latency, outcome`.
- Prometheus labels are limited to low-cardinality dimensions (`provider, model, team,
  feature, token_type`); customer and user attribution lives in the usage store.
- Budgets exist per team and feature (monthly), with alerts at 50/80/100% and an optional
  hard limit that switches the feature to a degraded mode (smaller model, cached answer,
  or a "try later" message) instead of failing silently.
- Monthly reconciliation: metered cost per provider must match the invoice within 2%;
  larger gaps are investigated (missing instrumentation, price-table drift).
- Model choices are revisited quarterly using an evaluation set: cost per successful
  task, not cost per token, is the comparison metric.

### Metering wrapper

```go
package llmcost

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

type Usage struct {
	UncachedInput int64
	CacheRead     int64
	CacheWrite    int64
	Output        int64 // includes reasoning tokens
}

func (u Usage) Total() int64 { return u.UncachedInput + u.CacheRead + u.CacheWrite + u.Output }

type Price struct { // USD per million tokens
	In, CacheRead, CacheWrite, Out float64
	BatchFactor                    float64 // e.g. 0.5; 1.0 if no batch discount
	EffectiveFrom                  time.Time
}

type PriceBook interface {
	Lookup(provider, model string, at time.Time) (Price, error)
}

var ErrUnpriced = errors.New("no price for model")

func Cost(u Usage, p Price, batch bool) float64 {
	c := (float64(u.UncachedInput)*p.In +
		float64(u.CacheRead)*p.CacheRead +
		float64(u.CacheWrite)*p.CacheWrite +
		float64(u.Output)*p.Out) / 1e6
	if batch {
		c *= p.BatchFactor
	}
	return c
}

var (
	tokens = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "llm_tokens_total", Help: "LLM tokens by type",
	}, []string{"provider", "model", "team", "feature", "token_type"})
	costUSD = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "llm_cost_usd_total", Help: "Metered LLM cost in USD",
	}, []string{"provider", "model", "team", "feature"})
	unpriced = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "llm_unpriced_requests_total", Help: "Requests whose model has no price",
	}, []string{"provider", "model"})
)

type Record struct {
	RequestID, Provider, Model, Team, Feature, CustomerID string
	Usage                                                 Usage
	Batch                                                 bool
	Cost                                                  float64
	CostStatus                                            string // priced | unpriced
	Latency                                               time.Duration
	At                                                    time.Time
}

type Store interface {
	Save(ctx context.Context, r Record) error
}

type Meter struct {
	prices PriceBook
	store  Store
}

func (m *Meter) Track(ctx context.Context, r Record) error {
	p, err := m.prices.Lookup(r.Provider, r.Model, r.At)
	switch {
	case errors.Is(err, ErrUnpriced):
		r.CostStatus = "unpriced"
		unpriced.WithLabelValues(r.Provider, r.Model).Inc()
		slog.WarnContext(ctx, "llm model has no price", "provider", r.Provider, "model", r.Model, "request_id", r.RequestID)
	case err != nil:
		return fmt.Errorf("lookup price: %w", err)
	default:
		r.Cost = Cost(r.Usage, p, r.Batch)
		r.CostStatus = "priced"
		costUSD.WithLabelValues(r.Provider, r.Model, r.Team, r.Feature).Add(r.Cost)
	}
	for typ, n := range map[string]int64{
		"input": r.Usage.UncachedInput, "cache_read": r.Usage.CacheRead,
		"cache_write": r.Usage.CacheWrite, "output": r.Usage.Output,
	} {
		tokens.WithLabelValues(r.Provider, r.Model, r.Team, r.Feature, typ).Add(float64(n))
	}
	if err := m.store.Save(ctx, r); err != nil {
		return fmt.Errorf("save llm usage: %w", err)
	}
	return nil
}
```

### Optimization levers

Savings depend on the workload; measure each lever with the formula above rather than
assuming a fixed percentage.

| Lever | How it saves | Watch out for |
|---|---|---|
| Prompt caching | Repeated prefixes (system prompt, tools, documents) billed at cache-read price | Cache writes may cost more than plain input; keep stable content first |
| Response caching | Identical requests served without a call (exact-match key = hash of model + normalized prompt + params) | Staleness, personalization; semantic caching needs quality evaluation |
| Model routing | Simple tasks go to a smaller model tier | Route by evaluated task class, not keywords; track quality per route |
| Prompt and output trimming | Fewer input/output tokens; explicit max output tokens | Quality regressions |
| Batch APIs | Asynchronous jobs at the provider's batch discount | Latency of hours; only for offline work |
| Retrieval tuning | Fewer, better chunks in context | Recall loss |

Streaming improves perceived latency but does not reduce cost.

Routing is configuration, mapping task classes to model **tiers** (e.g. `small`,
`medium`, `large`), with the concrete model per tier set in config and reviewed quarterly:

```yaml
routing:
  classify_ticket: small
  summarize_thread: medium
  generate_code_change: large
tiers:            # concrete model IDs live here and change without code changes
  small:  { provider: provider-a, model: <current small model> }
  medium: { provider: provider-a, model: <current medium model> }
  large:  { provider: provider-b, model: <current large model> }
```

### Alerts (Prometheus rules)

```yaml
groups:
- name: llm-cost
  rules:
  - alert: LLMHourlyCostSpike
    expr: sum by (team) (increase(llm_cost_usd_total[1h]))
          > 3 * sum by (team) (increase(llm_cost_usd_total[1h] offset 1w))
    for: 15m
    labels: { severity: warning }
    annotations:
      summary: "LLM cost for {{ $labels.team }} is 3x the same hour last week"
  - alert: LLMUnpricedModel
    expr: increase(llm_unpriced_requests_total[15m]) > 0
    labels: { severity: warning }
    annotations:
      summary: "Model {{ $labels.model }} has no price entry; costs are under-reported"
  - alert: LLMBudgetExceeded
    expr: llm_budget_used_ratio > 1
    labels: { severity: critical }
    annotations:
      summary: "{{ $labels.team }}/{{ $labels.feature }} exceeded its monthly LLM budget"
```

`llm_budget_used_ratio{team,feature}` is exported by the budget job (month-to-date cost /
monthly budget). Latency dashboards use
`histogram_quantile(0.95, sum by (le, model) (rate(llm_request_duration_seconds_bucket[5m])))`.

### Deployment

The metering and budget service follows the platform conventions: immutable image tags
(e.g. `registry.example.com/llm-cost-tracker:1.4.2`, never `latest`), distroless image,
`/livez` and `/readyz` probes ([ADR backend-005](../backend/005-use-healthcheck.md)),
metrics on the port declared in the scrape annotation, and secrets from the secret store.

## Consequences

### Positive

- Accurate, attributable LLM cost per team, feature and customer.
- Price changes are a config update with history, not a code change.
- Unpriced models and budget overruns are visible immediately.

### Negative / Trade-offs

- Every call must go through the wrapper; legacy integrations need migration.
- Keeping the price table current is an operational duty (owner: FinOps).
- Degraded modes on budget exhaustion need product design.

## Alternatives Considered

- **Provider dashboards only:** no feature/customer attribution and no cross-provider view.
- **Hard-coded prices:** simple, but stale within months; rejected.
- **Estimating tokens locally:** drifts from billed usage; only for pre-flight checks.

## References

- Provider pricing pages (link each price row's `source_url`)
- FinOps Foundation, "FinOps for AI" working group materials
