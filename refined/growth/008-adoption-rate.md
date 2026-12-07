# ADR growth-008: Feature Adoption Rate

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-002](002-the-funnel.md), [ADR growth-003](003-segment-users.md), [ADR growth-006](006-strategy.md), [ADR growth-010](010-metrics-measurement.md) (canonical definition)

## Context

Feature adoption shows whether users discover, try and keep using what we build. It
tells us which features drive retention, how quickly new features are picked up, and
where to invest. The original ADR defined "adoption rate" three different ways (adopters ÷
trialists in Go, adopters ÷ discoverers in the SQL view, and an unstated denominator in the
dashboard), used different event names for the same step (`feature_used`, `feature_completed`,
`feature_adopted`), labelled weekly adoption counts as "retention", used the Go layout
`2006-W02` (which is not an ISO week), and interpolated an interval into SQL with `%s`
while also passing query arguments.

## Decision

We use a single headline **feature adoption rate** with the canonical definition owned by
[ADR growth-010](010-metrics-measurement.md), and an **adoption funnel** whose step
conversions have distinct names so they cannot be confused with the headline rate.

### Definitions

| Metric | Definition (28-day window unless stated) |
|---|---|
| **Eligible users** | Active users (≥ 1 core action in the window) who have access to the feature (plan, flag, platform) |
| **Exposure rate** | Users who saw the feature entry point / eligible users |
| **Trial rate** | Users who used the feature at least once / exposed users |
| **Adopter** | User who used the feature's core action on **≥ 2 distinct days within 28 days of first use** (a feature may set a stricter threshold in the catalog) |
| **Trial-to-adoption conversion** | Adopters / users who tried |
| **Feature adoption rate** (headline) | Adopters / eligible users |
| **Feature retention** | Adopters in window W who use the feature again in window W+1 / adopters in W |
| **Time to adopt** | Median time from first exposure to becoming an adopter |
| **Depth** | Median uses per adopter per week |

### Rules

- Dashboards and targets use the **headline** adoption rate unless a funnel step is named
  explicitly. The words "adoption rate" alone always mean adopters ÷ eligible users.
- Each feature **MUST** register in the catalog: feature ID, core action event, entry-point
  exposure event, eligibility rule and adoption threshold.
- Canonical feature event names: `feature_exposed`, `feature_used`; adoption and retention
  are **derived** in the warehouse, never emitted by clients (no `feature_adopted` events).
- Counts are distinct users. Cohort charts group users by **ISO week of first exposure**.
- Low adoption alerts require a minimum population (default ≥ 100 exposed users per week)
  to avoid noise.
- Interventions that aim to raise adoption (tours, prompts, emails) are tested per
  [ADR growth-009](009-ab-testing-framework.md); guardrails include retention and
  support-ticket volume, not only adoption.

### Calculation

```go
package adoption

import (
	"fmt"
	"time"
)

type Use struct {
	UserID string
	At     time.Time
}

type Funnel struct {
	Eligible, Exposed, Tried, Adopted int
}

func (f Funnel) ExposureRate() float64    { return ratio(f.Exposed, f.Eligible) }
func (f Funnel) TrialRate() float64       { return ratio(f.Tried, f.Exposed) }
func (f Funnel) TrialToAdoption() float64 { return ratio(f.Adopted, f.Tried) }
func (f Funnel) AdoptionRate() float64    { return ratio(f.Adopted, f.Eligible) } // headline

func ratio(n, d int) float64 {
	if d == 0 {
		return 0
	}
	return float64(n) / float64(d)
}

// IsAdopter applies the default threshold: >= minDays distinct UTC days of use
// within 28 days of the first use. uses must be sorted by time.
func IsAdopter(uses []time.Time, minDays int) bool {
	if len(uses) == 0 {
		return false
	}
	deadline := uses[0].Add(28 * 24 * time.Hour)
	days := map[string]struct{}{}
	for _, t := range uses {
		if t.After(deadline) {
			break
		}
		days[t.UTC().Format(time.DateOnly)] = struct{}{}
	}
	return len(days) >= minDays
}

// CohortKey returns the ISO week label (e.g. "2026-W49") of the first exposure.
func CohortKey(t time.Time) string {
	y, w := t.ISOWeek()
	return fmt.Sprintf("%d-W%02d", y, w)
}
```

### Warehouse query (PostgreSQL, parameterized window)

```sql
-- $1 = window start (timestamptz), $2 = window end
WITH eligible AS (
  SELECT DISTINCT e.user_id
  FROM events e JOIN feature_access a ON a.user_id = e.user_id AND a.feature_id = 'reports_export'
  WHERE e.is_core_action AND e.occurred_at >= $1 AND e.occurred_at < $2
),
uses AS (
  SELECT user_id, occurred_at
  FROM events
  WHERE event_name = 'feature_used' AND properties->>'feature_id' = 'reports_export'
    AND occurred_at >= $1 AND occurred_at < $2
),
first_use AS (SELECT user_id, MIN(occurred_at) AS t0 FROM uses GROUP BY user_id),
adopters AS (
  SELECT u.user_id
  FROM uses u JOIN first_use f USING (user_id)
  WHERE u.occurred_at < f.t0 + INTERVAL '28 days'
  GROUP BY u.user_id
  HAVING COUNT(DISTINCT date_trunc('day', u.occurred_at)) >= 2
)
SELECT
  (SELECT COUNT(*) FROM eligible)                                   AS eligible_users,
  (SELECT COUNT(*) FROM adopters a JOIN eligible USING (user_id))    AS adopters,
  (SELECT COUNT(*) FROM adopters a JOIN eligible USING (user_id))::float
    / NULLIF((SELECT COUNT(*) FROM eligible), 0)                     AS adoption_rate;
```

Results are cached for 15 minutes under a key following the Redis convention, e.g.
`prod:analytics:adoption_report:reports_export:2026-W49`.

### Rollout phases

1. **Tracking:** exposure and use events, catalog registration, data-quality checks.
2. **Analysis:** cohort curves by first-exposure week, segment breakdowns
   ([ADR growth-003](003-segment-users.md)), correlation of adoption with retention
   (correlation only; causal claims need experiments).
3. **Optimization:** progressive disclosure, contextual onboarding and social proof,
   validated with A/B tests.

### Pitfalls

- Counting first use as adoption (vanity metric).
- Comparing features with different eligibility without stating denominators.
- Ignoring novelty effects: judge adoption after the 28-day window, not launch week.
- Seasonality and concurrent launches affecting adoption curves.

## Consequences

### Positive

- One unambiguous adoption number across dashboards, strategy targets and experiments.
- Funnel steps pinpoint whether the problem is discovery, first use or repeat use.
- Derived (not emitted) adoption avoids client-side inconsistencies.

### Negative / Trade-offs

- The 28-day threshold delays the final adoption figure for new features.
- Eligibility data (plans, flags) must be joined, which adds pipeline work.
- Detailed tracking must be balanced against privacy and consent.
