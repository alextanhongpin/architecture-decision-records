# ADR growth-009: A/B Testing Framework and Statistical Standard

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-012](../architecture/012-ab-testing.md) (assignment, flags and data collection), [ADR growth-010](010-metrics-measurement.md), [ADR growth-011](011-product-experimentation.md) (hypothesis process)

## Context

A/B tests are how we establish that a product change *caused* a metric to move. Results
are only trustworthy if every team designs and analyzes experiments the same way. The
original ADR named its analysis engine `BayesianEngine` but ran a frequentist z-test, found
the control by the literal ID `"control"` instead of the `IsControl` flag, counted
conversion *events* (allowing rates above 100%), required only 100 users per arm, and
allowed variant weights to sum to less than 100%. Related ADRs used different significance
levels and power targets.

**Division of responsibility:** [ADR architecture-012](../architecture/012-ab-testing.md)
owns the technical platform (deterministic assignment, targeting, feature-flag integration,
event collection). This ADR owns **experiment design and the statistical standard**, which
all growth ADRs reference. [ADR growth-011](011-product-experimentation.md) owns the
hypothesis and learning process around experiments.

## Decision

We run **fixed-horizon frequentist experiments** by default, with a pre-registered primary
metric, minimum detectable effect (MDE) and sample size; sequential designs are allowed
only when declared up front. Analysis is per user, includes a sample-ratio-mismatch check,
and corrects for multiple comparisons.

### Statistical standard

| Parameter | Standard |
|---|---|
| Unit of randomization | User (logged-in ID; stable anonymous ID before login) |
| Assignment | Deterministic hash of `experiment_id:user_id` into 10,000 buckets, sticky for the experiment's life (implemented by architecture-012) |
| Variant weights | Integer percentages summing to exactly 100, fixed for the experiment's life (same scale as architecture-012) |
| Significance level | α = 0.05, two-sided |
| Power | 1 − β = 0.80 |
| MDE | Pre-registered, relative to baseline, chosen as the smallest effect worth shipping |
| Minimum sample size | Computed per variant from baseline, MDE, α and power (formula below); no fixed minimum such as "100 users" |
| Duration | At least 7 full days and whole weeks; at most 6 weeks |
| Metric unit | Distinct users converting within the analysis window after assignment (default 7 days) |
| Primary metrics | Exactly one; others are secondary (exploratory) or guardrails |
| Multiple comparisons | > 1 treatment arm or > 1 confirmatory metric: Holm–Bonferroni |
| Sample ratio mismatch | Automatic χ² test of exposure counts against configured weights (run by the architecture-012 platform); p < 0.001 invalidates results until explained |
| Peeking | Not allowed for decisions under fixed horizon (see below) |

### Rules

- Before launch the experiment record **MUST** contain: hypothesis (link to
  [ADR growth-011](011-product-experimentation.md)), primary metric, guardrail metrics,
  baseline, MDE, required sample size per variant, planned duration, audience and
  variant weights. Changing any of these after launch restarts the experiment.
- **Peeking / early stopping:** with a fixed-horizon design, results are not used for a
  ship decision before the planned sample size *and* duration are reached. Dashboards may
  show interim data for health monitoring only. If a team needs to stop early for
  efficacy, it **MUST** pre-register a sequential design (group-sequential with
  O'Brien–Fleming alpha spending, or an always-valid mSPRT method) and analyze with it.
- **Guardrails may stop an experiment at any time** for harm (e.g. error ratio, latency,
  revenue per user, unsubscribes) using pre-declared thresholds.
- Conversion is counted per user (`COUNT(DISTINCT user_id)`), so rates are bounded by 1.
  Continuous metrics (revenue per user) use Welch's t-test; ratio metrics whose unit is
  not the randomization unit (e.g. clicks per session) use the delta method.
- Variance reduction (CUPED with a pre-period covariate) **MAY** be used if declared.
- Bayesian analysis **MAY** be used only if pre-registered with priors and a decision rule;
  it must be named as such and not mixed with p-values.
- Overlapping experiments on the same surface are isolated with mutually exclusive layers
  (handled by architecture-012); independent surfaces may overlap.
- Results are reported as the effect estimate with a 95% confidence interval, not just
  "significant / not significant". A non-significant result means "no effect ≥ MDE
  detected", not "no effect".
- Novelty and primacy effects: experiments run at least one full week; for changes to
  habitual flows we inspect the effect by week.

### Sample size (two proportions, per variant)

```
n = ( z_{1−α/2} · √(2·p̄·(1−p̄)) + z_{1−β} · √(p1(1−p1) + p2(1−p2)) )² / (p2 − p1)²
p2 = p1 · (1 + MDE),  p̄ = (p1 + p2) / 2,  z_{0.975} = 1.960,  z_{0.80} = 0.842
```

| Baseline p1 | Relative MDE | n per variant |
|---|---|---|
| 10% | 10% | 14,751 |
| 5% | 10% | 31,234 |
| 10% | 5% | 57,763 |
| 3% | 20% | 13,914 |

Example: baseline 10%, MDE 10%, two variants → 2 × 14,751 = 29,502 users. With 2,000
eligible users per day that takes 14.8 days, so we plan **21 days** (whole weeks).

```go
package abtest

import (
	"errors"
	"math"

	"gonum.org/v1/gonum/stat/distuv"
)

var std = distuv.Normal{Mu: 0, Sigma: 1}

// SampleSizePerVariant returns the users needed per variant for a two-sided
// two-proportion z-test.
func SampleSizePerVariant(p1, relMDE, alpha, power float64) int {
	p2 := p1 * (1 + relMDE)
	pBar := (p1 + p2) / 2
	zA := std.Quantile(1 - alpha/2)
	zB := std.Quantile(power)
	num := zA*math.Sqrt(2*pBar*(1-pBar)) + zB*math.Sqrt(p1*(1-p1)+p2*(1-p2))
	return int(math.Ceil(num * num / ((p2 - p1) * (p2 - p1))))
}

type Arm struct {
	VariantID  string
	IsControl  bool
	Users      int64 // distinct assigned users
	Converters int64 // distinct users who converted in the analysis window
}

type Result struct {
	AbsLift, RelLift float64
	CILow, CIHigh    float64 // 95% CI of the absolute lift
	PValue           float64
}

var ErrNoData = errors.New("insufficient data")

// TwoProportionTest compares one treatment arm with control (pooled z-test).
func TwoProportionTest(control, treatment Arm) (Result, error) {
	if control.Users == 0 || treatment.Users == 0 {
		return Result{}, ErrNoData
	}
	n1, n2 := float64(control.Users), float64(treatment.Users)
	p1, p2 := float64(control.Converters)/n1, float64(treatment.Converters)/n2
	pPool := (float64(control.Converters) + float64(treatment.Converters)) / (n1 + n2)
	sePool := math.Sqrt(pPool * (1 - pPool) * (1/n1 + 1/n2))
	if sePool == 0 {
		return Result{}, ErrNoData
	}
	z := (p2 - p1) / sePool
	se := math.Sqrt(p1*(1-p1)/n1 + p2*(1-p2)/n2) // unpooled SE for the interval
	return Result{
		AbsLift: p2 - p1,
		RelLift: (p2 - p1) / p1,
		CILow:   p2 - p1 - 1.96*se,
		CIHigh:  p2 - p1 + 1.96*se,
		PValue:  2 * (1 - std.CDF(math.Abs(z))),
	}, nil
}
```

The control arm is selected by `IsControl`, never by ID. With several treatment arms each
comparison's p-value is adjusted with Holm–Bonferroni before comparing with α.

### Per-user conversion query

```sql
SELECT a.variant_id,
       COUNT(DISTINCT a.user_id)                                  AS users,
       COUNT(DISTINCT c.user_id)                                  AS converters,
       COALESCE(SUM(c.value), 0) / COUNT(DISTINCT a.user_id)      AS value_per_user
FROM experiment_assignments a
LEFT JOIN conversion_events c
       ON c.user_id = a.user_id
      AND c.metric_name = $2
      AND c.occurred_at >= a.assigned_at
      AND c.occurred_at <  a.assigned_at + INTERVAL '7 days'
WHERE a.experiment_id = $1
GROUP BY a.variant_id;
```

### Lifecycle

`draft → active → (paused) → completed | stopped`. Pre-flight checks before `active`:
weights sum to 100%, tracking validated in staging, sample size computed, no conflicting
experiment in the same layer. On completion we record the decision (ship, iterate,
discard) and the learning in the knowledge base ([ADR growth-011](011-product-experimentation.md)).

### Platform metrics

Experiment health is exported as Prometheus metrics, e.g.
`experiment_assignments_total{experiment_id, variant_id}` (counter) and
`experiments_active` (gauge). These are for monitoring, not for analysis.

## Consequences

### Positive

- One statistical standard across all teams; results are comparable and defensible.
- Pre-registration and peeking rules control false positives.
- SRM checks catch assignment and tracking bugs before they mislead decisions.

### Negative / Trade-offs

- Fixed horizons and realistic MDEs mean experiments often take 2–4 weeks.
- Low-traffic surfaces may be unable to detect useful effects and must rely on weaker
  evidence.
- Requires statistical literacy; analysis is done with shared, reviewed code.

## Alternatives Considered

- **Bayesian-by-default:** intuitive outputs, but prior choice and decision rules are
  easy to misuse; allowed when pre-registered.
- **Always-valid sequential testing by default:** permits continuous monitoring at the
  cost of power; allowed when declared, not the default.
- **Multi-armed bandits:** good for short-lived optimization (e.g. headlines) where
  learning is not the goal; not used for product decisions requiring effect estimates.

## References

- Kohavi, Tang, Xu — *Trustworthy Online Controlled Experiments* (2020)
- [ADR architecture-012: A/B Testing Architecture](../architecture/012-ab-testing.md)
