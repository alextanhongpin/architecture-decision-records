# ADR growth-001: Defining Value with an Impact-Effort Framework

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR frameworks-001](../frameworks/001-quadrant.md) (general quadrant technique), [ADR growth-002](002-the-funnel.md), [ADR growth-009](009-ab-testing-framework.md), [ADR growth-010](010-metrics-measurement.md)

## Context

Not all work produces the same value. Doing more work does not mean delivering more value,
especially when the impact of that work is low. Without a shared way to compare growth
initiatives we see the same failure modes repeatedly:

- high-impact initiatives are delayed because they *look* expensive;
- low-impact work consumes a disproportionate share of capacity;
- teams cannot explain why one initiative was chosen over another;
- return on investment (ROI) is estimated differently by every team.

The absolute value of an initiative is hard to measure up front, but we can measure it
*relative* to other initiatives. This ADR is the first in the growth sequence (value →
funnel → segmentation → design → growth → strategy → optimization → adoption → A/B
testing → metrics → experimentation); later ADRs use its vocabulary.

## Decision

We prioritize growth initiatives with an **impact-effort quadrant** (an application of the
generic technique in [ADR frameworks-001](../frameworks/001-quadrant.md)). Every candidate
initiative gets an impact score and an effort score on a 1–10 scale, is placed in one of
four quadrants, and is ranked by its value score (impact ÷ effort). High-effort winners are
decomposed into milestones that each deliver measurable value.

### Rules

- Every initiative on the roadmap **MUST** have an impact score, an effort score, the
  reasoning for both, and the success metric it is expected to move (a metric from the
  catalog in [ADR growth-010](010-metrics-measurement.md)).
- Impact is the weighted average of three 1–10 sub-scores: business value (weight 0.40),
  user value (0.35) and strategic value (0.25). Product owns impact scores.
- Effort is the plain average of four 1–10 sub-scores: time, people, complexity and
  technical risk. Engineering owns effort scores. Time and people are scored with the
  rubric below, so we do not need to normalize raw days or headcount.
- The quadrant threshold is **6.0** on both axes.
- Initiatives **SHOULD** be ranked by value score; ties are broken by strategic value.
- Initiatives with effort ≥ 6.0 **MUST** be decomposed into milestones of at most
  4 weeks, and each milestone must have its own success metric.
- Impact claims for anything other than a Quick Win **SHOULD** be validated with an
  experiment ([ADR growth-009](009-ab-testing-framework.md)) before full rollout.
- Scores are reviewed monthly; after delivery we record actual impact and effort so we
  can calibrate future estimates.

### Effort rubric (time and people)

| Score | Time to deliver | People involved |
|---|---|---|
| 1–2 | < 1 week | 1 |
| 3–4 | ~1 month | 2 |
| 5–6 | ~1 quarter | 3–4 |
| 7–8 | ~2 quarters | 5–8 |
| 9–10 | > 2 quarters | > 8 or several teams |

### Quadrants

| Quadrant | Impact | Effort | Strategy | Typical horizon |
|---|---|---|---|---|
| **Quick wins** | ≥ 6 | < 6 | Do first; build momentum | 1–4 weeks |
| **Major projects** | ≥ 6 | ≥ 6 | Plan; decompose into milestones | 1–2 quarters |
| **Fill-ins** | < 6 | < 6 | Use spare capacity; good onboarding work | 1–2 weeks |
| **Money pits** | < 6 | ≥ 6 | Avoid; challenge assumptions or find a cheaper path | Deferred |

### Scoring example

```go
package value

import "sort"

type Initiative struct {
	ID       string
	Name     string
	Business int // 1-10
	User     int // 1-10
	Strategy int // 1-10
	Time     int // 1-10, from the rubric
	People   int // 1-10, from the rubric
	Complex  int // 1-10
	Risk     int // 1-10

	Impact   float64
	Effort   float64
	Value    float64
	Quadrant string
}

const threshold = 6.0

func Assess(in Initiative) Initiative {
	in.Impact = 0.40*float64(in.Business) + 0.35*float64(in.User) + 0.25*float64(in.Strategy)
	in.Effort = float64(in.Time+in.People+in.Complex+in.Risk) / 4
	in.Value = in.Impact / in.Effort // effort is always >= 1

	switch {
	case in.Impact >= threshold && in.Effort < threshold:
		in.Quadrant = "quick_win"
	case in.Impact >= threshold:
		in.Quadrant = "major_project"
	case in.Effort < threshold:
		in.Quadrant = "fill_in"
	default:
		in.Quadrant = "money_pit"
	}
	return in
}

// Prioritize scores and ranks initiatives by value score, highest first.
func Prioritize(items []Initiative) []Initiative {
	for i := range items {
		items[i] = Assess(items[i])
	}
	sort.SliceStable(items, func(i, j int) bool {
		if items[i].Value == items[j].Value {
			return items[i].Strategy > items[j].Strategy
		}
		return items[i].Value > items[j].Value
	})
	return items
}
```

Worked example: a checkout simplification with business 8, user 7, strategy 5 has impact
0.40·8 + 0.35·7 + 0.25·5 = 6.90. With time 3, people 2, complexity 4 and risk 3 the
effort is 3.0, the value score is 2.30 and it is a **quick win**.

### ROI

When an initiative needs a monetary case we use the same formulas as
[ADR growth-007](007-optimization.md):

```
ROI            = (expected benefit − cost) / cost
payback period = cost / expected benefit per month
```

Benefit and cost are estimated in currency, not derived from the 1–10 scores; the scores
rank initiatives, they do not price them.

### Milestone decomposition

A Major Project is split into milestones of ≤ 4 weeks. Each milestone states its
dependencies, effort, expected value and success metric, and is ordered so that the
earliest milestones deliver user-visible value (not only infrastructure). If the first
milestone cannot show movement on its metric, we re-score the whole initiative before
continuing.

## Consequences

### Positive

- One shared, explainable way to prioritize across product and engineering.
- Large bets are broken into measurable steps, so we learn early when they do not pay off.
- Recorded estimates versus actuals let us improve estimation over time.

### Negative / Trade-offs

- Scores are subjective; the rubric and calibration reduce but do not remove bias.
- A small, regular overhead for scoring and monthly review.
- Ratios favour small tasks; strategic work may need an explicit capacity allocation
  instead of competing purely on value score.

## Alternatives Considered

- **RICE (reach, impact, confidence, effort):** more precise when reach data exists; we
  may add reach and confidence as extra impact inputs later, but the quadrant is easier
  to communicate.
- **Weighted shortest job first (WSJF):** useful for flow-based planning; heavier to run.
- **HiPPO / gut feel:** fast, but unexplainable and inconsistent.

## References

- [ADR frameworks-001: Quadrant Technique](../frameworks/001-quadrant.md)
- [ADR growth-010: Metrics Measurement](010-metrics-measurement.md)
