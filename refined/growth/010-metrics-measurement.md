# ADR growth-010: Metrics Measurement and Canonical Definitions

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-002](002-the-funnel.md), [ADR growth-003](003-segment-users.md), [ADR growth-005](005-growth.md), [ADR growth-008](008-adoption-rate.md), [ADR growth-009](009-ab-testing-framework.md), [ADR backend-012](../backend/012-use-metrics.md) (technical metrics)

## Context

It is easy to measure everything and hard to measure what matters. Before this ADR,
growth ADRs defined activation, retention, adoption and "active user" differently, and
the original version of this document scored "impact" with arbitrary weights, treated any
metric labelled *critical* as the North Star while also penalizing more than three
critical metrics, and offered correlation-based "causal" analysis despite warning that
correlation is not causation.

## Decision

We maintain a **metric catalog** organized as a hierarchy (one North Star → driver
metrics → tactical → operational), with an owner and a versioned definition per metric.
This ADR is the **owner of the canonical growth metric definitions** below; every other
ADR references them instead of redefining them.

### Hierarchy

| Level | Count | Example | Review |
|---|---|---|---|
| North Star | exactly 1 per product | weekly active teams completing a report | quarterly |
| Driver | 3–6 | activation rate, week-4 retention, feature adoption rate | monthly |
| Tactical | per team | onboarding step conversion, invite send rate | weekly |
| Operational | per service | RED metrics, ingestion lag, data freshness | continuous |

Vanity metrics (cumulative signups, raw page views, total downloads) may be displayed
but never as targets.

### Canonical definitions

| Term | Definition |
|---|---|
| **Core action** | The product-specific action that delivers value, declared in the catalog. Logins and page views are not core actions. |
| **Active user (DAU / WAU / MAU)** | Distinct users with ≥ 1 core action in the trailing 1 / 7 / 28 days. |
| **Activation** | User completes the declared activation (first-value) event **within 7 days of signup**. **Activation rate** = activated users / signups in the cohort; reported only once the 7-day window has elapsed. |
| **Retention (day-N / week-N)** | Users of a signup cohort with ≥ 1 core action on day N (or in week N = days 7N…7N+6) / cohort size. Week-4 retention is the default driver. |
| **Churn rate (monthly)** | Users active in month M−1 with no core action in month M / users active in month M−1. |
| **Lifecycle states** | new (signed up ≤ 7 days), active (last core action ≤ 7 days), at-risk (8–30), dormant (31–90), churned (> 90), reactivated (was dormant/churned, core action in last 28 days). |
| **Activity frequency** | Distinct core-action days in last 28: daily ≥ 20, weekly 4–19, monthly 1–3. |
| **Conversion rate (funnel step)** | Distinct users completing step B within the step's conversion window (default 7 days) after step A / distinct users reaching step A. |
| **Feature adoption rate** | Adopters / eligible active users in a 28-day window; adopter = core action of the feature on ≥ 2 distinct days within 28 days of first use (details in [growth-008](008-adoption-rate.md)). |
| **Experiment conversion** | Distinct assigned users converting within the analysis window after assignment (default 7 days), per [growth-009](009-ab-testing-framework.md). |
| **ARPU** | Net revenue in the period / active users in the period. |
| **Viral coefficient K** | Invitations per user × invitation conversion rate. |

All timestamps are UTC; "day" means UTC calendar day unless the catalog states a
product timezone.

### Rules

- Every metric **MUST** have: ID, name, level, owner, definition (SQL or reference
  query), unit, dimensions, refresh frequency, target (with baseline and date) and a
  definition **version**. Changing the definition bumps the version; dashboards never mix
  versions in one series.
- Driver metrics **MUST** have alert thresholds (warning, critical) and data-quality
  checks (freshness, volume, null rate).
- A metric without an owner for 30 days is deprecated.
- Selecting metrics: prefer metrics the team can influence, mix leading and lagging
  indicators, and pair every target metric with a guardrail (e.g. activation with
  week-4 retention) to avoid local optimization.
- Relationships between metrics are explored with correlation (with lag analysis) only
  to generate hypotheses. Causal relationships are claimed only from experiments
  ([ADR growth-009](009-ab-testing-framework.md)).
- Prometheus is used for operational metrics. Business metrics are computed in the
  warehouse; exporting them as gauges is allowed for dashboards, with labels limited to
  low-cardinality dimensions (`metric_id`, `segment`), never user IDs.

### Catalog entry

```yaml
id: retention_w4
name: Week-4 retention
level: driver
owner: growth-retention
version: 3
unit: ratio
definition: >
  Share of a weekly signup cohort with >= 1 core action during days 28-34 after signup.
query_ref: warehouse/metrics/retention_w4.sql
dimensions: [signup_week, acquisition_channel, platform, plan]
refresh: daily
target: { value: 0.32, baseline: 0.28, baseline_as_of: 2026-12-01, by: 2027-06-30 }
thresholds: { warning: 0.26, critical: 0.24 }
guardrail_for: [activation_rate]
quality_checks: [freshness_24h, cohort_size_min_500]
```

### Portfolio health review

Quarterly, each product reviews its catalog with a simple checklist:

- exactly one North Star and 3–6 drivers;
- every metric has an owner and current definition version;
- vanity metrics are not used as targets;
- driver metrics pass data-quality checks ≥ 95% of days;
- each driver has moved a decision in the last quarter, or is reconsidered.

```go
package metrics

type Level string

const (
	NorthStar   Level = "north_star"
	Driver      Level = "driver"
	Tactical    Level = "tactical"
	Operational Level = "operational"
)

type Definition struct {
	ID      string
	Level   Level
	Owner   string
	Version int
	Vanity  bool
}

type Finding struct{ Severity, Message string }

func ReviewPortfolio(defs []Definition) []Finding {
	var out []Finding
	northStars, drivers := 0, 0
	for _, d := range defs {
		switch d.Level {
		case NorthStar:
			northStars++
		case Driver:
			drivers++
		}
		if d.Owner == "" {
			out = append(out, Finding{"high", d.ID + " has no owner"})
		}
		if d.Vanity && d.Level != Operational {
			out = append(out, Finding{"medium", d.ID + " is a vanity metric used above operational level"})
		}
	}
	if northStars != 1 {
		out = append(out, Finding{"high", "product must have exactly one North Star metric"})
	}
	if drivers < 3 || drivers > 6 {
		out = append(out, Finding{"medium", "product should have 3-6 driver metrics"})
	}
	return out
}
```

### Dashboards

Executive dashboards show the North Star and drivers on closed periods with targets.
Each tile shows current value, previous period, absolute and relative change
([ADR growth-005](005-growth.md)), target progress and segment breakdowns, and links to
its catalog entry.

## Consequences

### Positive

- Every ADR, dashboard and experiment uses the same meaning for core growth metrics.
- Versioned definitions make metric changes visible instead of silently breaking trends.
- Clear ownership and review keep the catalog small and relevant.

### Negative / Trade-offs

- Catalog maintenance and data-quality checks require ongoing effort.
- Canonical thresholds (7-day activation, 28-day adoption) may not fit every product;
  deviations must be recorded in the catalog with a reason.
- Changing a definition breaks historical comparability unless backfilled.

## Alternatives Considered

- **Weighted "impact scores" for metrics:** the original arbitrary weights gave false
  precision; replaced by the hierarchy and review checklist.
- **Per-team definitions:** maximum flexibility, no comparability; rejected.
