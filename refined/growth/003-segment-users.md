# ADR growth-003: User Segmentation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-002](002-the-funnel.md), [ADR growth-008](008-adoption-rate.md), [ADR growth-010](010-metrics-measurement.md) (lifecycle and activity definitions), [ADR architecture-012](../architecture/012-ab-testing.md) (experiment targeting)

## Context

Averages hide behaviour: a funnel that converts at 20% overall may convert at 45% for one
acquisition channel and 5% for another. Segmentation divides users into groups with
shared characteristics so we can personalize experiences, target experiments, and focus
effort where it pays off. The original version of this ADR defined user activity tiers
that disagreed with the funnel ADR (different day thresholds and names), mislabelled RFM
segments, and stored segment membership in Bloom filters that cannot remove users who
leave a segment.

## Decision

We maintain a **segment catalog** of declarative, rule-based segments evaluated over a
user profile built from tracked events. Lifecycle and activity segments use the canonical
definitions from [ADR growth-010](010-metrics-measurement.md); value segments use RFM.
Membership is materialized in the warehouse (batch) and in a key-value store for online
lookups; it is recomputed, never only appended.

### Rules

- Every segment **MUST** be declared in the catalog with an ID, owner, description,
  criteria and refresh cadence. Ad-hoc segments in dashboards are fine for exploration but
  may not drive targeting or experiments.
- Criteria are combinations (`all` / `any`) of **event criteria** (event occurred / did
  not occur / count above or below N within a window) and **property criteria** (equals,
  in, greater than, contains).
- Lifecycle and activity-frequency segments **MUST** use the canonical thresholds below
  (owned by [ADR growth-010](010-metrics-measurement.md)); teams must not redefine
  "active" or "churned".
- Segment membership is **recomputed** on each refresh (daily batch by default; streaming
  for segments used in real-time personalization). Users who no longer match are removed.
- Online membership is stored as sets keyed per user, following the Redis naming
  convention `<env>:<service>:<entity>:<id>[:<attr>]` with a TTL slightly longer than the
  refresh interval, e.g. `prod:segments:user:42:segments` (TTL 26h for a daily refresh).
- Approximate structures (Bloom filters) **MAY** be used only as a pre-filter in front of
  an exact store, never as the source of truth: they have false positives and cannot
  delete members.
- Segments based on sensitive attributes (gender, age, health, etc.) **MUST NOT** be used
  for targeting without legal review; demographic data is collected only with consent.
- Segments used as experiment audiences are evaluated at assignment time by the targeting
  rules of [ADR architecture-012](../architecture/012-ab-testing.md).

### Segment families

| Family | Examples | Source |
|---|---|---|
| Lifecycle | new, active, at-risk, dormant, churned, reactivated | Canonical, growth-010 |
| Activity frequency | daily, weekly, monthly users | Canonical, growth-010 |
| Behavioural | feature adopters ([ADR growth-008](008-adoption-rate.md)), power users of a workflow | Events |
| Value | RFM segments, plan tier, predicted CLV band | Billing + events |
| Acquisition | channel, campaign, referral | Attribution |
| Demographic / firmographic | country, language, company size | Profile (with consent) |

Canonical lifecycle states (days since last **core action**, evaluated daily):

| State | Rule |
|---|---|
| new | signed up ≤ 7 days ago (takes precedence) |
| active | last core action ≤ 7 days ago |
| at-risk | 8–30 days |
| dormant | 31–90 days |
| churned | > 90 days |
| reactivated | was dormant or churned and performed a core action in the last 28 days |

Activity frequency uses distinct days with a core action in the last 28 days (L28):
**daily** ≥ 20, **weekly** 4–19, **monthly** 1–3.

### Segment definition and evaluation

```go
package segmentation

import "time"

type Combinator string

const (
	All Combinator = "all"
	Any Combinator = "any"
)

type EventCriterion struct {
	EventName string        `json:"event_name"`
	Op        string        `json:"op"` // occurred, not_occurred, count_gte, count_lte
	Count     int           `json:"count,omitempty"`
	Window    time.Duration `json:"window"`
}

type PropertyCriterion struct {
	Property string `json:"property"`
	Op       string `json:"op"` // eq, in, gt, lt, contains
	Value    any    `json:"value"`
}

type Segment struct {
	ID         string              `json:"id"`
	Owner      string              `json:"owner"`
	Combinator Combinator          `json:"combinator"`
	Events     []EventCriterion    `json:"events"`
	Properties []PropertyCriterion `json:"properties"`
}

type Profile struct {
	UserID      string
	Properties  map[string]any
	EventCounts func(name string, window time.Duration) int
}

func (s Segment) Matches(p Profile) bool {
	results := make([]bool, 0, len(s.Events)+len(s.Properties))
	for _, c := range s.Events {
		n := p.EventCounts(c.EventName, c.Window)
		switch c.Op {
		case "occurred":
			results = append(results, n > 0)
		case "not_occurred":
			results = append(results, n == 0)
		case "count_gte":
			results = append(results, n >= c.Count)
		case "count_lte":
			results = append(results, n <= c.Count)
		default:
			results = append(results, false) // unknown operators never match
		}
	}
	for _, c := range s.Properties {
		results = append(results, matchProperty(p.Properties[c.Property], c.Op, c.Value))
	}
	return combine(s.Combinator, results)
}

func combine(c Combinator, rs []bool) bool {
	if len(rs) == 0 {
		return false
	}
	for _, r := range rs {
		if c == Any && r {
			return true
		}
		if c == All && !r {
			return false
		}
	}
	return c == All
}
```

### RFM value segmentation

Recency, frequency and monetary value are each scored 1–5 by quintile within the
customer base (5 = most recent / most frequent / highest spend). Users with no purchases
are excluded from RFM and belong to the "never purchased" segment.

| Segment | Rule (R, F, M) |
|---|---|
| Champions | R ≥ 4, F ≥ 4, M ≥ 4 |
| Loyal | R ≥ 3, F ≥ 3, M ≥ 3 |
| New customers | R ≥ 4, F ≤ 2 |
| Potential loyalists | R ≥ 3, F ≤ 2, M ≥ 3 |
| Can't lose them | R ≤ 2, F ≥ 4, M ≥ 4 |
| At risk | R ≤ 2, F ≥ 3 |
| Hibernating | R ≤ 2, F ≤ 2 |

Rules are evaluated top to bottom; the first match wins.

### Customer lifetime value

For value bands we use **predictive** CLV, not lifetime-to-date revenue:

```
CLV = (average monthly revenue per user × gross margin) / monthly churn rate
```

Example: $40 ARPU, 75% margin and 3% monthly churn give 40 × 0.75 / 0.03 = $1,000.
Monthly churn follows the definition in [ADR growth-010](010-metrics-measurement.md).

## Consequences

### Positive

- One vocabulary for "active", "churned" and value tiers across funnel, adoption,
  experimentation and marketing.
- Declarative criteria are reviewable and reusable as experiment audiences.
- Recomputed membership keeps targeting accurate as behaviour changes.

### Negative / Trade-offs

- Users belong to several segments at once; reports must state which segment family is
  used to avoid double counting.
- Daily refresh means membership can be up to a day stale unless a segment is streamed.
- Maintaining the catalog and consent handling is ongoing work.

## Alternatives Considered

- **Bloom-filter-only membership:** memory-efficient, but no deletion and false positives
  make targeting and measurement wrong; kept only as an optional pre-filter.
- **ML clustering as the primary segmentation:** useful for discovery, but clusters are
  hard to explain and unstable over time; we promote useful clusters into rule-based
  segments instead.
