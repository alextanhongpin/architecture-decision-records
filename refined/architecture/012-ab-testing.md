# ADR architecture-012: A/B Testing Architecture

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-009](../growth/009-ab-testing-framework.md) (experiment design and statistics, owner), [ADR growth-011](../growth/011-product-experimentation.md) (experimentation process), [ADR architecture-002](002-event-driven.md)

## Context

Product teams run A/B tests to compare variants of a feature. The *methodology* (hypotheses,
metrics, sample size, significance) is owned by [ADR growth-009](../growth/009-ab-testing-framework.md)
and the experimentation process by [ADR growth-011](../growth/011-product-experimentation.md). This
ADR covers the *technical architecture*: how users are assigned to variants, how assignment and
outcome events reach analysis, and how experiments integrate with feature flags.

Requirements:

- A user always sees the same variant for the duration of an experiment, across devices and
  instances.
- Assignment adds negligible latency to requests (no network call on the hot path).
- Assignment ("exposure") and conversion events are complete and joinable for analysis.
- Experiments can be paused or ended without a deploy.

## Decision

Assignment is **deterministic hashing done in-process** against experiment definitions cached from
a central config store. Exposure and conversion events are written to an event pipeline and analyzed
in the warehouse/SQL, not computed in Redis on the request path.

### Assignment rules

1. **Deterministic bucketing.** `bucket = hash(experimentSalt + ":" + unitID) mod 10000`
   (0–9999, i.e. basis points), using a stable non-cryptographic hash (e.g. xxHash/FNV-1a 64-bit).
   The salt defaults to the experiment ID, so buckets are independent across experiments.
2. **Weights are percentages** that sum to exactly 100 (validated on save, consistent with
   growth-009); variant ranges are contiguous slices of the 10 000 buckets.
3. **Traffic allocation** (e.g. 20% of users in the experiment) is applied with a separate hash
   (`hash("alloc:" + salt + unitID)`) so changing allocation does not reshuffle variants.
4. **Stable assignment.** Weights and salt MUST NOT change while an experiment is running; changing
   them means a new experiment (new salt). Optionally persist the first assignment for experiments
   whose eligibility can change mid-test.
5. **Unit of randomization** is explicit per experiment: `userId` for logged-in features,
   anonymous device ID otherwise; never mix units within one experiment.
6. **Eligibility first.** Targeting rules are evaluated before bucketing. Ineligible users get the
   default experience and **no exposure event** (they are not part of the experiment).
7. **Inactive experiments** (draft, paused, ended) return the control/default variant and log no
   exposure.
8. **Exposure is logged when the variant is actually rendered/used**, not when it is computed, and
   is deduplicated per unit per experiment in analysis.

### Event pipeline rules

1. Exposure (`experiment.exposed`) and conversion events carry `experimentId`, `variantId`, `unitId`,
   `occurredAt` and `request_id`, and are sent asynchronously through our event pipeline
   ([ADR architecture-002](002-event-driven.md); high-volume client events via the analytics stream,
   [ADR architecture-004](004-streaming.md)).
2. Raw events land in an append-only store (warehouse table / partitioned Postgres table); results
   are computed by SQL over exposures joined to conversions after the exposure time.
3. Real-time dashboards MAY show counts for monitoring, but decisions are made only on the
   pre-registered analysis defined in growth-009 (fixed sample size, α = 0.05, power 80% by default,
   no stopping on peeking, guardrail metrics, correction for multiple comparisons).
4. **Sample ratio mismatch (SRM)** is checked automatically (chi-square on exposure counts vs.
   configured weights); an SRM alert invalidates results until explained.

### Feature flag integration

An experiment is a feature flag with variants. The flag service evaluates the experiment first; if
the experiment is inactive or the user is ineligible, the flag's default rule applies. Variant
configuration is typed per flag, not an untyped map passed around.

### Example: bucketing

```go
type Variant struct {
	ID        string
	WeightPct int // percentages summing to 100
	IsControl bool
}

type Experiment struct {
	ID          string
	Salt        string
	Status      ExperimentStatus
	AllocPct    int // share of eligible units included in the experiment
	Variants    []Variant
	Eligibility func(Unit) bool
}

func bucket(salt, unitID string) int {
	h := fnv.New64a()
	h.Write([]byte(salt + ":" + unitID))
	return int(h.Sum64() % 10000)
}

// Assign returns the variant and whether the unit is in the experiment (i.e. should log exposure).
func (e *Experiment) Assign(u Unit) (Variant, bool) {
	if e.Status != ExperimentStatusActive || !e.Eligibility(u) {
		return e.control(), false
	}
	if bucket("alloc:"+e.Salt, u.ID) >= e.AllocPct*100 {
		return e.control(), false
	}
	b := bucket(e.Salt, u.ID)
	upper := 0
	for _, v := range e.Variants {
		upper += v.WeightPct * 100
		if b < upper {
			return v, true
		}
	}
	return e.control(), false // unreachable when weights sum to 100
}
```

### Example: results query (conversion within the experiment window)

```sql
WITH exposures AS (
    SELECT unit_id, variant_id, MIN(occurred_at) AS first_exposed_at
    FROM experiment_exposures
    WHERE experiment_id = $1
    GROUP BY unit_id, variant_id
)
SELECT e.variant_id,
       COUNT(*)                                   AS units,
       COUNT(c.unit_id)                           AS converted_units,
       COUNT(c.unit_id)::float / COUNT(*)         AS conversion_rate
FROM exposures e
LEFT JOIN LATERAL (
    SELECT unit_id FROM conversions c
    WHERE c.unit_id = e.unit_id AND c.metric = $2 AND c.occurred_at >= e.first_exposed_at
    LIMIT 1
) c ON true
GROUP BY e.variant_id;
```

The statistical test applied to these counts (two-proportion test for conversion metrics at the
pre-registered sample size) is defined in growth-009; the platform reports p-values and confidence
intervals, never "confidence = (1 − p) × 100%".

## Consequences

### Positive

- Assignment is fast, stateless and consistent across instances and restarts.
- Analysis works on complete raw events and can be re-run with corrected definitions.
- SRM checks and pre-registration protect against the most common invalid results.

### Negative / Trade-offs

- Results are not "real time"; decisions wait for the planned sample size.
- Changing weights mid-test requires a new experiment.
- Requires an event pipeline and warehouse queries rather than a single service.

### Anti-patterns

- Assigning with `rand` per request (users flip variants).
- Logging exposure for ineligible users or at computation time.
- Counting results in Redis sets on the request path.
- Declaring winners from a live dashboard before the planned sample size.

## References

- Kohavi, Tang, Xu — *Trustworthy Online Controlled Experiments*.
- Optimizely — How to calculate sample size of A/B tests.
