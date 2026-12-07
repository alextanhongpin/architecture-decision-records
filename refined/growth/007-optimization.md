# ADR growth-007: Growth Optimization Framework

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-001](001-defining-value.md), [ADR growth-006](006-strategy.md), [ADR growth-009](009-ab-testing-framework.md), [ADR finops-001](../finops/001-rationality.md)

## Context

Growth optimization means increasing value while reducing cost and time: cheaper
infrastructure per user, faster time-to-value, higher revenue per user, and leaner
internal processes (handbooks, decisions, hand-offs). The original ADR described "continuous
optimization engines" that automatically implemented changes and judged them by comparing
metrics 24 hours before and after, which contradicts our experimentation standard, and
contained ROI formulas that were wrong (an "annualized ROI" that ignored benefit duration)
plus string comparisons such as `impact >= 'medium'`.

## Decision

We run optimization as a **portfolio of opportunities** in four areas (cost, time,
revenue, process), each scored with expected benefit, cost, risk and confidence, ranked by
ROI and validated before being declared a success. Automation is allowed only for
low-risk, reversible changes behind feature flags with guardrails; anything user-facing
that claims a metric improvement is validated by an experiment.

### Optimization areas

| Area | Objective | Examples |
|---|---|---|
| Cost | Minimize cost per unit of value | Right-sizing and scheduling ([finops-001](../finops/001-rationality.md)), cache hit rate, vendor consolidation |
| Time | Minimize time-to-value and cycle time | Onboarding steps, approval hops, build/deploy time, decision latency |
| Revenue | Maximize revenue per user and retention | Pricing and packaging tests, upsell prompts, churn interventions |
| Process | Remove waste (lean) | Handbooks, decision templates, fewer hand-offs, less rework |

### Rules

- Every opportunity **MUST** record: area, baseline value, target value, expected
  benefit (currency/month or hours/month), implementation cost, risk (low/medium/high),
  confidence (0–1) and owner.
- Opportunities are ranked by **risk-adjusted ROI** = `confidence × ROI`, using the
  formulas below; risk level is an explicit gate, not a hidden weight.
- **Automatic implementation** is allowed only if all hold: risk is low, the change is
  reversible within minutes (feature flag or config), guardrail metrics are defined, and
  rollback is automatic when a guardrail breaches. Everything else requires human review.
- A user-facing optimization **MUST NOT** be declared successful from a before/after
  comparison; it needs an A/B test ([ADR growth-009](009-ab-testing-framework.md)) or, when
  traffic is too low, is reported as "unvalidated" with the before/after data.
- Realized benefit is measured after rollout and recorded next to the estimate, so
  estimation and the prediction model can be calibrated.
- Lean reviews look for the classic wastes: waiting, rework/defects, overproduction,
  unnecessary motion/hand-offs, over-processing, inventory (unshipped work), unused talent.

### Financial formulas

```
ROI                 = (B × H − C) / C
payback (months)    = C / B
NPV                 = Σ_{t=1..H} B / (1 + r)^t − C        (monthly rate r = annual rate / 12)
```

where `B` is benefit per month, `H` the benefit horizon in months (default 12) and `C` the
one-off implementation cost.

Example: a change costing $12,000 that saves $2,500/month over 12 months has
ROI = (2,500 × 12 − 12,000) / 12,000 = 1.5 (150%), payback = 4.8 months, and at a 10%
annual discount rate (r ≈ 0.00833) NPV ≈ 2,500 × 11.38 − 12,000 ≈ $16,450.

```go
package optimization

import "math"

type Opportunity struct {
	ID              string
	Area            string  // cost, time, revenue, process
	BenefitPerMonth float64 // currency
	Cost            float64 // one-off implementation cost
	HorizonMonths   int
	Confidence      float64 // 0..1
	Risk            string  // low, medium, high
}

func (o Opportunity) ROI() float64 {
	if o.Cost == 0 {
		return math.Inf(1)
	}
	return (o.BenefitPerMonth*float64(o.HorizonMonths) - o.Cost) / o.Cost
}

func (o Opportunity) PaybackMonths() float64 {
	if o.BenefitPerMonth <= 0 {
		return math.Inf(1)
	}
	return o.Cost / o.BenefitPerMonth
}

func (o Opportunity) NPV(annualRate float64) float64 {
	r := annualRate / 12
	pv := 0.0
	for t := 1; t <= o.HorizonMonths; t++ {
		pv += o.BenefitPerMonth / math.Pow(1+r, float64(t))
	}
	return pv - o.Cost
}

func (o Opportunity) RiskAdjustedROI() float64 { return o.Confidence * o.ROI() }

var riskRank = map[string]int{"low": 1, "medium": 2, "high": 3}

// AutoApplicable reports whether the change may be applied without human review.
func (o Opportunity) AutoApplicable(reversible, hasGuardrails bool) bool {
	return riskRank[o.Risk] == riskRank["low"] && reversible && hasGuardrails
}
```

### Guarded automatic changes

For auto-applicable changes (e.g. cache TTLs, autoscaling targets, batch sizes):

1. Apply behind a flag to a canary slice (≤ 10% of traffic or capacity).
2. Monitor guardrails (error ratio, p95 latency, conversion of the affected funnel step)
   against a concurrent control slice, not against yesterday.
3. Roll back automatically on breach; promote after the observation window (default
   24 hours covering peak traffic) without breach.
4. Record the change, its measured effect and any rollback in the opportunity log.

### Process and handbook optimization

Repeated processes (onboarding, incident response, releases, approvals) are documented as
handbooks with: purpose, owner, steps, inputs/outputs, SLA, and decision rules. Each
handbook records baseline duration and rework rate so improvements are measurable.
Decisions that recur get a template and an explicit decision owner, with escalation only
when the decision exceeds a stated threshold (cost, risk, or reversibility).

### Prediction (optional)

Teams with enough history (≥ 50 completed opportunities) may train a model to predict
realized benefit from opportunity features. Its output is an input to `Confidence`, not a
replacement for review, and its error is reported alongside predictions.

## Consequences

### Positive

- Comparable ROI across cost, time, revenue and process work.
- Automation delivers small, safe improvements continuously without bypassing evidence.
- Estimates versus actuals improve forecasting over time.

### Negative / Trade-offs

- Benefit estimates are uncertain; confidence scores are partly subjective.
- Requiring experiments for user-facing claims slows some changes.
- Canary infrastructure and guardrails need upfront investment.

## Alternatives Considered

- **Fully automatic optimization with before/after checks:** fast, but confounded by
  seasonality and concurrent changes; rejected.
- **ML-driven multi-objective optimizer as the decision maker:** opaque and data-hungry;
  kept as an optional input.
