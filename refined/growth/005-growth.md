# ADR growth-005: Growth Engineering Framework

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-002](002-the-funnel.md), [ADR growth-006](006-strategy.md), [ADR growth-009](009-ab-testing-framework.md), [ADR growth-010](010-metrics-measurement.md)

## Context

Growth engineering combines product development, data and marketing to systematically
improve acquisition, activation, retention, referral and revenue. To do this we need:
(1) a common model of the growth funnel (AARRR), (2) a consistent way to report how
metrics change over time, in both absolute and relative terms, and (3) a way to design
and measure self-reinforcing growth loops. The original ADR labelled any period-over-period
change above 10% as "significant", which conflicts with the statistical meaning used by
our experimentation ADRs, and divided by zero when a previous value was 0.

## Decision

We model growth with **AARRR**, report it with periodic **metric snapshots** that store
both absolute ("dollar") and relative ("percentage") values, compare snapshots with a
**diff**, and manage **growth loops** as explicit, measured flows. Metric definitions come
from [ADR growth-010](010-metrics-measurement.md).

### AARRR stages and headline metrics

| Stage | Absolute metric | Relative metric |
|---|---|---|
| Acquisition | new signups | visit → signup conversion |
| Activation | newly activated users | activation rate (7-day window) |
| Retention | retained users (week 4) | week-4 retention |
| Referral | referred signups | referral rate; viral coefficient *K* |
| Revenue | revenue (net, in reporting currency) | revenue growth rate; ARPU |

### Rules

- Every snapshot **MUST** store, per metric, the absolute value, the relative value
  (rate/ratio) and the definition version used to compute it.
- Snapshots are taken daily, aggregated weekly and monthly; monthly snapshots are
  immutable once the month closes.
- Snapshot diffs report **absolute change** (`to − from`) and **relative change**
  (`(to − from) / from`, undefined when `from = 0`).
- A change is called **material** when it exceeds the threshold configured for that metric
  (default 10% relative, "high" above 25%). We do **not** call it "significant":
  statistical significance is reserved for controlled experiments
  ([ADR growth-009](009-ab-testing-framework.md)). Material changes trigger investigation,
  not conclusions.
- Absolute and relative values are always shown together: a rising rate on a shrinking
  base (or vice versa) is a common source of wrong conclusions.
- Each growth loop **MUST** define its steps, the conversion between steps, its cycle time
  and its output per cycle. Viral loops report
  `K = invitations sent per user × invitation conversion rate`; `K > 1` means
  self-sustaining growth, but we track it alongside retention because K without retention
  does not compound.

### Snapshots and diffs

```go
package growth

import (
	"math"
	"time"
)

type MetricValue struct {
	Absolute          float64 `json:"absolute"`
	Relative          float64 `json:"relative"` // rate or ratio, 0..1 where applicable
	Unit              string  `json:"unit"`     // users, usd, ratio
	DefinitionVersion string  `json:"definition_version"`
}

type Snapshot struct {
	TakenAt time.Time              `json:"taken_at"`
	Period  string                 `json:"period"` // daily, weekly, monthly
	Metrics map[string]MetricValue `json:"metrics"`
}

type Change struct {
	Metric         string  `json:"metric"`
	AbsoluteChange float64 `json:"absolute_change"`
	RelativeChange float64 `json:"relative_change"` // NaN when the base is zero
	Materiality    string  `json:"materiality"`     // none, material, high
}

func Diff(from, to Snapshot, threshold float64) []Change {
	var out []Change
	for name, t := range to.Metrics {
		f, ok := from.Metrics[name]
		if !ok || f.DefinitionVersion != t.DefinitionVersion {
			continue // never compare values computed with different definitions
		}
		c := Change{Metric: name, AbsoluteChange: t.Absolute - f.Absolute, RelativeChange: math.NaN()}
		if f.Absolute != 0 {
			c.RelativeChange = (t.Absolute - f.Absolute) / f.Absolute
		}
		switch rel := math.Abs(c.RelativeChange); {
		case math.IsNaN(rel):
			c.Materiality = "material" // new metric or zero base: always review
		case rel >= 2.5*threshold:
			c.Materiality = "high"
		case rel >= threshold:
			c.Materiality = "material"
		default:
			c.Materiality = "none"
		}
		out = append(out, c)
	}
	return out
}
```

With the default threshold of 0.10, a relative change of ≥ 10% is material and ≥ 25% is
high.

### Growth loops

A loop is a sequence of steps where the output of one cycle feeds the next, for example
*user creates content → content is shared → visitor views → visitor signs up → new user
creates content*. For each loop we track:

| Field | Meaning |
|---|---|
| steps | Ordered steps with their tracked events |
| step conversion | Distinct users completing step N+1 / reaching step N |
| cycle time | Median time from loop entry to the next loop entry it causes |
| output per cycle | New users (or content, or revenue) generated per entering user |
| status | draft, active, paused, retired |

Steps converting below 60% are reviewed first, because loop output is the product of all
step conversions. Changes to loop steps are validated with experiments.

### Storage

```sql
CREATE TABLE growth_snapshots (
    id                 BIGSERIAL PRIMARY KEY,
    period             TEXT        NOT NULL CHECK (period IN ('daily','weekly','monthly')),
    period_start       DATE        NOT NULL,
    metrics            JSONB       NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (period, period_start)
);

CREATE TABLE growth_loops (
    id            TEXT PRIMARY KEY,
    name          TEXT        NOT NULL,
    loop_type     TEXT        NOT NULL CHECK (loop_type IN ('viral','content','paid','product')),
    status        TEXT        NOT NULL DEFAULT 'draft',
    definition    JSONB       NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

AARRR events themselves live in the shared event pipeline ([ADR growth-002](002-the-funnel.md)),
not in a separate table.

### Dashboards

The growth dashboard shows, per AARRR stage, the absolute and relative values for the
last 12 monthly snapshots, the latest diff with materiality, and loop metrics. Real-time
tiles are limited to operational signals (event ingestion, error rates); growth metrics
are reported on closed periods to avoid reacting to noise.

## Consequences

### Positive

- One growth model and one way to report change across teams.
- Snapshots behave like financial statements: diffs show where growth came from.
- Clear separation between "worth investigating" (material) and "proven" (significant).

### Negative / Trade-offs

- Snapshot storage and definition versioning add maintenance.
- Attribution of growth to channels and loops remains approximate.
- Closed-period reporting delays visibility of fresh changes by design.

## Alternatives Considered

- **Relative-only dashboards:** concise but hide base effects; rejected.
- **Pirate metrics replaced by a single North Star:** we keep a North Star
  ([ADR growth-010](010-metrics-measurement.md)) *and* AARRR as its drivers.
