# ADR finops-005: Multi-Cloud Cost Management

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR finops-001](001-rationality.md), [ADR finops-003](003-storage-cost-optimization.md), [ADR finops-004](004-infrastructure-rightsizing.md)

## Context

We run workloads on more than one cloud. Each provider has its own billing schema,
service names, discount models and currency handling, so there is no unified view of
spend, allocation is inconsistent, and cross-cloud data transfer is a hidden cost.

The original ADR pulled costs through per-provider query APIs (AWS Cost Explorer with
`BlendedCost`, the deprecated track-1 Azure Go SDK, and the GCP Cloud Billing API, which
does not return cost line items), failed the whole collection if one provider failed,
silently skipped currency conversion when a rate was missing, and ranked providers with a
cost score `100 − (monthlyCost/1000)×10` that becomes negative above $10,000. Its
"potential savings" compared the best-*scored* option with the most expensive one, which
overstates savings. It also alerted on "provider cost imbalance", which is not a cost
problem.

## Decision

We normalize all providers' billing data into one warehouse table using the **FinOps
Open Cost and Usage Specification (FOCUS)** exports that the major providers publish,
enforce a **common tagging schema**, report in a single **reporting currency** using the
rate of the billing date, and evaluate placement and transfer decisions with
**total-cost-of-ownership (TCO) comparisons against the current state**.

### Rules

- **Ingestion (MUST):** use scheduled billing exports, not interactive cost APIs:
  AWS Data Exports (FOCUS or CUR 2.0) to S3, Azure Cost Management exports (FOCUS) to
  Blob storage, GCP Cloud Billing export to BigQuery (mapped to FOCUS). Each provider is
  loaded independently; a failed provider marks its data stale and alerts, without
  blocking the others.
- **Cost measure (MUST):** report `EffectiveCost` (amortized commitments, after discounts)
  for allocation and `BilledCost` for invoice reconciliation. Never mix them in one chart.
- **Allocation keys (MUST):** `team`, `service`, `env`, `cost_center` as tags (AWS),
  tags (Azure) and labels (GCP), normalized to lowercase snake_case keys. Untagged spend
  is reported per account/subscription/project owner and must stay below 2%.
- **Currency (MUST):** convert to the reporting currency (USD) with the daily rate for the
  charge date from the finance-approved rate source; a missing rate is an ingestion error,
  not a silent pass-through.
- **Service taxonomy:** map provider services to FOCUS `ServiceCategory` (compute,
  storage, databases, networking, analytics, AI and machine learning, …) for cross-cloud
  comparison; we do not maintain our own synonym tables beyond FOCUS.
- **Comparisons (MUST):** a placement or migration proposal compares the *current* cost
  with each alternative's TCO: compute + storage + data transfer (egress and inter-region)
  + support + migration effort + operational cost, over 12 months. Savings are
  `current − alternative`, never `most expensive − cheapest`.
- **Data transfer:** cross-cloud and inter-region traffic is reported as its own category;
  architectures keep chatty services and their data in the same provider and region.
- **Budgets:** per team and per provider, monthly, with 50/80/100% and forecast-overrun
  alerts, computed from the unified table.

### Unified table (FOCUS subset)

```sql
CREATE TABLE cost_line_items (
    billing_period_start  DATE          NOT NULL,
    charge_period_start   TIMESTAMPTZ   NOT NULL,
    provider_name         TEXT          NOT NULL,   -- aws, azure, gcp
    billing_account_id    TEXT          NOT NULL,
    sub_account_id        TEXT,                     -- account / subscription / project
    service_category      TEXT          NOT NULL,   -- FOCUS ServiceCategory
    service_name          TEXT          NOT NULL,
    region_id             TEXT,
    resource_id           TEXT,
    charge_category       TEXT          NOT NULL,   -- usage, purchase, tax, credit, adjustment
    billed_cost           NUMERIC(18,6) NOT NULL,
    effective_cost        NUMERIC(18,6) NOT NULL,
    billing_currency      TEXT          NOT NULL,
    effective_cost_usd    NUMERIC(18,6) NOT NULL,
    fx_rate_date          DATE          NOT NULL,
    consumed_quantity     NUMERIC(24,6),
    consumed_unit         TEXT,
    tags                  JSONB         NOT NULL DEFAULT '{}'
);
CREATE INDEX idx_cost_period_provider ON cost_line_items (billing_period_start, provider_name);
CREATE INDEX idx_cost_team ON cost_line_items ((tags->>'team'), billing_period_start);
```

### Normalization

```go
package multicloud

import (
	"errors"
	"fmt"
	"strings"
	"time"
)

type LineItem struct {
	Provider        string
	ChargeStart     time.Time
	EffectiveCost   float64
	Currency        string
	ServiceCategory string
	Tags            map[string]string
}

type Rates interface {
	// USDRate returns the finance-approved rate for currency on the given date.
	USDRate(currency string, day time.Time) (float64, error)
}

var ErrMissingRate = errors.New("missing exchange rate")

func Normalize(in LineItem, rates Rates) (LineItem, float64, error) {
	tags := make(map[string]string, len(in.Tags))
	for k, v := range in.Tags {
		key := strings.ToLower(strings.ReplaceAll(strings.ReplaceAll(k, "-", "_"), ":", "_"))
		tags[key] = v
	}
	in.Tags = tags

	if in.Currency == "USD" {
		return in, in.EffectiveCost, nil
	}
	rate, err := rates.USDRate(in.Currency, in.ChargeStart)
	if err != nil {
		return LineItem{}, 0, fmt.Errorf("%w: %s on %s: %w", ErrMissingRate, in.Currency, in.ChargeStart.Format(time.DateOnly), err)
	}
	return in, in.EffectiveCost * rate, nil
}
```

### Placement comparison

```go
type Option struct {
	Name           string
	MonthlyRun     float64 // compute + storage + transfer + support, from TCO model
	MigrationCost  float64 // one-off
	MeetsRequirements bool // performance, compliance, data residency
}

// Savings12m returns 12-month savings of alt versus the current placement.
func Savings12m(current, alt Option) (float64, bool) {
	if !alt.MeetsRequirements {
		return 0, false
	}
	return 12*(current.MonthlyRun-alt.MonthlyRun) - alt.MigrationCost, true
}
```

**Example** (illustrative figures, 2026-12-06): current run cost $18,000/month; alternative
$15,500/month including $900/month of new cross-cloud egress, migration $20,000.
Savings over 12 months = 12 × (18,000 − 15,500) − 20,000 = **$10,000**; payback = 20,000 /
2,500 = 8 months. Requirements (latency, compliance) are gates, not weighted scores.

### Data transfer optimization

Ordered by typical leverage:

1. **Co-locate** services and their data in one provider/region; avoid cross-cloud
   synchronous calls.
2. **CDN** for public static and cacheable API content (origin egress replaced by cheaper
   CDN egress plus cache hits).
3. **Compression and efficient formats** (e.g. zstd, Parquet) for bulk transfers.
4. **Private interconnects** when sustained cross-cloud volume makes them cheaper than
   internet egress (compare the port fee plus per-GB rate with the egress rate).
5. **Batch replication** instead of per-event replication for non-critical data.

### Alerts

- Ingestion stale for a provider > 36 hours.
- Daily effective cost per provider or team > 30% above the trailing 4-week average for
  the same weekday.
- Data transfer category up > 50% week over week.
- Untagged spend > 2% of the month to date.
- Budget thresholds and forecast overruns.

Dashboards are built on the warehouse table; Prometheus gauges (e.g.
`cloud_effective_cost_usd{provider,team,env}`) are optional mirrors for alert routing.

## Consequences

### Positive

- One schema (FOCUS) across providers, maintained by the providers themselves.
- Reliable, reconcilable numbers with explicit currency handling.
- Placement decisions are honest about migration and transfer costs.

### Negative / Trade-offs

- Exports arrive with up to ~24–48 hours of delay; not suitable for real-time control.
- FOCUS coverage differs slightly per provider version; some columns need mapping.
- Warehouse storage and pipeline maintenance cost.

## Alternatives Considered

- **Per-provider cost APIs:** per-request charges (AWS Cost Explorer), rate limits and
  inconsistent schemas; rejected for bulk ingestion.
- **Commercial multi-cloud cost platform:** viable; we may adopt one later, and FOCUS keeps
  our data portable.
- **Weighted provider scorecards:** produced misleading rankings; replaced by
  requirement gates plus TCO.

## References

- FOCUS specification: https://focus.finops.org/
- AWS Data Exports, Azure Cost Management exports, Google Cloud Billing export to BigQuery
