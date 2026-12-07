# ADR finops-004: Infrastructure Right-Sizing

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR finops-001](001-rationality.md), [ADR backend-012](../backend/012-use-metrics.md), [ADR backend-026](../backend/026-red-monitoring.md)

## Context

Over-provisioning is one of the largest sources of cloud waste: instances and containers
sized for a launch-day guess and never revisited. Right-sizing must save money without
hurting latency or availability. The original ADR had problems that would cause harm or
wrong results: a hard-coded 2024 price table (with an arithmetic error: `1.53 × 730` is
1,116.90, not 1,117.90); downsizing by halving CPU *and* memory without checking that
memory headroom survives; resizing production instances by stop → modify → start (downtime);
rollback triggered when CPU utilization rose after a downsize (which is the expected effect
of downsizing); divisions by a zero baseline error rate; unexported `vCPUs` struct fields that
JSON silently drops; and success metrics that conflicted with finops-001 (">60% average CPU"
vs ">70% average CPU/memory") and with the approval workflow (">80% executed automatically").

## Decision

We right-size from **percentile utilization over at least 14 days** (30 by default),
recommend the cheapest size whose **projected p95 utilization stays inside the target
band**, roll out production changes **without downtime** (rolling replacement or canary),
and judge success by **service SLO metrics**, not by utilization going up. Prices come from
the provider price list at analysis time.

### Target bands (canonical, referenced by finops-001)

| Resource | Metric | Target |
|---|---|---|
| CPU | p95 utilization | 40–70% |
| Memory | p95 utilization | ≤ 80% (never downsize if projected p95 > 80%) |
| Burstable instances | CPU credit balance | never exhausted during the window |
| Containers (Kubernetes) | requests vs p95 usage | requests ≈ p95 usage × 1.2; limits per service policy |

Resources whose p95 CPU is below 40% **and** whose projected memory fits are downsize
candidates; above 70% p95 CPU (or memory > 80%) are upsize candidates.

### Projection formula

```
projected_p95 = current_p95 × current_capacity / target_capacity
monthly_savings = (hourly_price_current − hourly_price_target) × 730
```

**Example** (hypothetical prices, recorded 2026-12-06): a 4 vCPU / 16 GB instance at
$0.20/hour with CPU p95 25% and memory p95 35%. Candidate 2 vCPU / 8 GB at $0.10/hour:
projected CPU p95 = 25 × 4/2 = 50% (inside 40–70%), projected memory p95 = 35 × 16/8 = 70%
(≤ 80%). Recommend; savings = (0.20 − 0.10) × 730 = **$73.00/month**. A candidate with
2 vCPU / 4 GB would project memory at 140% and is rejected.

### Rules

- Recommendations **MUST** use ≥ 14 days of data (30 by default) at ≤ 5-minute
  resolution, include weekly peaks, and require memory metrics (agent-based) — no memory
  data, no downsize.
- A recommendation **MUST** satisfy both CPU and memory projections, and network/disk
  throughput must not exceed the target type's limits.
- Minimum savings to act: $10/month per resource (configurable); batch small ones.
- Dev/staging changes may be applied automatically after a 48-hour notice to the owner.
  **Production changes require owner approval** and are applied through infrastructure
  as code.
- Production changes **MUST NOT** cause downtime: use autoscaling-group instance refresh /
  launch-template updates, Kubernetes rolling updates of requests/limits, or blue-green
  for databases (managed DB modify during the maintenance window with a standby).
- After a change, success is judged against SLOs and RED metrics ([ADR backend-026](../backend/026-red-monitoring.md)):
  rollback if p95 latency rises > 10%, error ratio rises by > 0.1 percentage points
  (absolute — baselines may be 0), throughput drops > 10% at equal demand, or projected
  utilization bands are breached (CPU p95 > 85%, memory p95 > 90%, OOM kills > 0).
  Rising utilization inside the band is the intended outcome, not a rollback trigger.
- Limits: at most N production resources changed per day per service (default 1 replica
  group), no changes during blackout windows (releases, peak events).
- Commitment purchases (Savings Plans, reservations) happen **after** right-sizing
  stabilizes ([ADR finops-001](001-rationality.md)).

### Recommendation engine (core)

```go
package rightsizing

import (
	"math"
	"sort"
)

type Shape struct {
	Type        string  `json:"type"`
	VCPUs       int     `json:"vcpus"`
	MemoryGB    float64 `json:"memory_gb"`
	HourlyPrice float64 `json:"hourly_price"` // from the price list at analysis time
}

type Utilization struct {
	CPUP95, MemP95 float64 // percent, 0..100
	Days           int
	HasMemory      bool
}

type Bands struct {
	CPUMin, CPUMax, MemMax float64
}

var DefaultBands = Bands{CPUMin: 40, CPUMax: 70, MemMax: 80}

type Recommendation struct {
	Current, Target        Shape
	ProjCPUP95, ProjMemP95 float64
	MonthlySavings         float64
}

const hoursPerMonth = 730.0

// Recommend returns the cheapest shape whose projected p95 utilization stays in band.
func Recommend(cur Shape, u Utilization, catalog []Shape, b Bands) (Recommendation, bool) {
	if u.Days < 14 || !u.HasMemory {
		return Recommendation{}, false
	}
	sort.Slice(catalog, func(i, j int) bool { return catalog[i].HourlyPrice < catalog[j].HourlyPrice })
	for _, s := range catalog {
		cpu := u.CPUP95 * float64(cur.VCPUs) / float64(s.VCPUs)
		mem := u.MemP95 * cur.MemoryGB / s.MemoryGB
		if cpu > b.CPUMax || mem > b.MemMax {
			continue
		}
		if s.Type == cur.Type {
			return Recommendation{}, false // current shape is already the cheapest that fits
		}
		return Recommendation{
			Current: cur, Target: s,
			ProjCPUP95: cpu, ProjMemP95: mem,
			MonthlySavings: (cur.HourlyPrice - s.HourlyPrice) * hoursPerMonth,
		}, true
	}
	return Recommendation{}, false // nothing fits: upsize review needed
}

// Percentile uses the nearest-rank method on a sorted copy.
func Percentile(values []float64, p float64) float64 {
	if len(values) == 0 {
		return 0
	}
	v := append([]float64(nil), values...)
	sort.Float64s(v)
	rank := int(math.Ceil(p/100*float64(len(v)))) - 1
	return v[max(0, min(rank, len(v)-1))]
}
```

A negative `MonthlySavings` means the cheapest fitting shape costs more (an upsize); it is
reported as a performance-risk item, not a saving. Family changes (e.g. memory-light
workloads to compute-optimized shapes) fall out naturally because the catalog contains all
allowed families; excluded families are filtered before calling `Recommend`.

### Rollout flow

1. Weekly analysis job writes recommendations (resource, current, target, projections,
   savings, confidence) to the FinOps store and opens a pull request per service in the
   infrastructure repo.
2. Owner approves (production) or the 48-hour notice expires (non-production).
3. CI applies via Terraform / Helm: rolling instance refresh or rolling deployment, one
   replica group at a time.
4. A 24-hour observation compares SLO/RED metrics with the previous week at equal demand;
   breach → automatic revert of the pull request and an alert to the owner.
5. Realized savings are recorded from the billing export after 30 days.

### Metrics

Exported metrics (low-cardinality labels; resource IDs only in the recommendation store):

- `rightsizing_potential_savings_usd{team, service}` (gauge)
- `rightsizing_recommendations{team, state}` (gauge: open, approved, applied, reverted)
- `resource_utilization_p95_percent{team, service, resource_kind, metric}` (gauge)

Jobs run as Kubernetes CronJobs with immutable image tags (never `latest`).

### Success metrics

- 15–30% reduction in compute cost for analyzed services within two quarters.
- ≥ 90% of compute resources analyzed monthly.
- ≥ 80% of resources inside the target bands.
- < 5% of applied changes reverted; zero SLO breaches attributable to right-sizing.
- Recommendation-to-decision time < 2 weeks (approved or explicitly rejected).

## Consequences

### Positive

- Savings without downtime, with safety defined by SLOs.
- Projections make recommendations explainable and reviewable.
- Price changes and new instance families need no code changes.

### Negative / Trade-offs

- Requires memory metrics everywhere (agents) and a reliable price-list feed.
- Owner approval slows production savings compared with full automation.
- Peak events outside the analysis window can still surprise; blackout windows and
  autoscaling are the mitigation.

## Alternatives Considered

- **Provider recommendation tools only (Compute Optimizer, Azure Advisor, GCP
  Recommender):** good inputs and used as cross-checks, but they do not know our SLOs or
  rollout process.
- **Fully automatic production resizing:** faster savings, unacceptable availability risk.
- **Average-based sizing:** hides peaks; rejected in favour of p95.
