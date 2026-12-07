# ADR growth-011: Hypothesis-Driven Product Experimentation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-009](009-ab-testing-framework.md) (experiment design and statistics), [ADR growth-006](006-strategy.md), [ADR growth-010](010-metrics-measurement.md), [ADR architecture-012](../architecture/012-ab-testing.md)

## Context

Product decisions are often made on opinion. Hypothesis-driven development turns them
into testable bets: state the problem, the assumptions behind the solution, how each will
be tested, and what we learned. This ADR overlaps with growth-009, which originally also
defined experiment structures and success criteria; the overlap was reconciled rather than
merged because the two ADRs make different decisions: **growth-009 decides how a single
controlled experiment is designed and analyzed; this ADR decides how hypotheses and
assumptions are formed, which test method fits each assumption, and how learnings are
captured.** The original version also used `Significance: 0.95` (a confidence level) where
growth-009 uses α = 0.05, and treated "assumption confidence ≥ 70%" as a statistical
success criterion.

## Decision

Every non-trivial product bet is recorded as a **hypothesis** with a problem statement,
solution statement, explicit assumptions ranked by criticality, a test method per critical
assumption, and success criteria defined before testing. A/B tests within this process
follow [ADR growth-009](009-ab-testing-framework.md) without exception. Results — positive,
negative or inconclusive — are captured as **learnings** in a shared knowledge base.

### Process

`Problem → Hypothesis → Assumptions → Tests → Measurement → Learning → Decision`

Hypothesis statuses: `draft → testing → validated | refuted | inconclusive`.

### Rules

- A hypothesis **MUST** have: problem statement with evidence, solution statement in the
  form *"By ⟨intervention⟩ for ⟨segment⟩, we expect ⟨metric⟩ to change by ≥ ⟨MDE⟩ within
  ⟨window⟩, because ⟨rationale⟩"*, at least one assumption, success metrics from the
  catalog ([ADR growth-010](010-metrics-measurement.md)), owner and target decision date.
- Each assumption has a type (user, market, technical, business), criticality
  (low/medium/high) and a test method. **High-criticality assumptions are tested first**,
  with the cheapest method that can refute them.
- Test methods by assumption type (defaults; teams may choose a stronger method):

  | Assumption type | Default method | Typical duration |
  |---|---|---|
  | User (understanding, need) | Moderated user tests / interviews (≥ 5 participants) | 1 week |
  | Market (demand) | Analytics, fake-door or waitlist test | 2 weeks |
  | Technical (feasibility, performance) | Prototype / spike with benchmark | ≤ 1 week |
  | Business (metric impact) | A/B test per growth-009 | duration from sample size (≥ 1 week, whole weeks) |

- Success criteria are stated before the test. For A/B tests they are exactly the
  pre-registered primary metric, MDE, α = 0.05 and power 0.80 of growth-009. For
  qualitative tests they are explicit thresholds, e.g. "≥ 4 of 5 participants complete the
  task unaided". Qualitative results are never described as "statistically significant".
- A hypothesis is **validated** only when its business assumption passes an A/B test (or,
  for low-traffic surfaces, when the decision owner explicitly accepts weaker evidence and
  records it). It is **refuted** when a critical assumption fails, and **inconclusive** when
  the test could not detect the MDE.
- Every concluded test produces a learning record within 5 working days, including
  negative and inconclusive results.
- Learnings are searchable and tagged by segment, surface and metric; new hypotheses
  must link related learnings.

### Hypothesis record

```yaml
id: HYP-77
title: Guided first report increases activation
owner: product-growth
status: testing
problem:
  description: 41% of new signups never create a report in their first 7 days.
  evidence: [funnel signup->activation 2026-11, 12 support tickets, 6 interviews]
solution: >
  By adding a guided first-report flow for new self-serve signups, we expect the
  7-day activation rate to increase by >= 10% relative within the experiment window,
  because users do not know which data source to connect first.
assumptions:
  - id: A1
    type: user
    criticality: high
    statement: Users understand the value of a report within the first session.
    test: { method: user_testing, criteria: ">= 4 of 5 participants explain the value unaided" }
  - id: A2
    type: business
    criticality: high
    statement: Guided setup raises activation rate.
    test: { method: ab_test, experiment_id: EXP-311 }   # design per growth-009
success_metrics: [activation_rate]
guardrails: [retention_w4, support_tickets_per_signup]
decision_date: 2027-01-31
```

### Learning record

```go
package experimentation

import "time"

type Outcome string

const (
	Validated    Outcome = "validated"
	Refuted      Outcome = "refuted"
	Inconclusive Outcome = "inconclusive"
)

type Learning struct {
	ID           string    `json:"id"`
	HypothesisID string    `json:"hypothesis_id"`
	ExperimentID string    `json:"experiment_id,omitempty"`
	Outcome      Outcome   `json:"outcome"`
	Summary      string    `json:"summary"`
	EffectCI     *[2]float64 `json:"effect_ci,omitempty"` // 95% CI from growth-009 analysis
	Evidence     []string  `json:"evidence"`
	AppliesTo    []string  `json:"applies_to"` // segments, surfaces
	NextAction   string    `json:"next_action"` // continue, iterate, stop, investigate
	Tags         []string  `json:"tags"`
	CreatedBy    string    `json:"created_by"`
	CreatedAt    time.Time `json:"created_at"`
}
```

### Hypothesis templates

Common patterns have templates with suggested metrics:

| Template | Problem template | Suggested metrics |
|---|---|---|
| Onboarding | "Users experience ⟨pain⟩ during ⟨stage⟩, resulting in ⟨outcome⟩" | activation rate, time to first value, onboarding step conversion |
| Feature adoption | "Users do not adopt ⟨feature⟩ because ⟨barrier⟩" | exposure rate, trial rate, feature adoption rate, feature retention |
| Conversion | "Conversion from ⟨step A⟩ to ⟨step B⟩ is below target due to ⟨barrier⟩" | step conversion rate, revenue per visitor, guardrail: refund rate |

### Program metrics

| Metric | Definition | Healthy range |
|---|---|---|
| Learning velocity | Learning records per team per month | ≥ 2 |
| Validation rate | Validated / concluded hypotheses (90 days) | 20–50%; much higher suggests tests are too safe |
| Criteria completeness | Hypotheses with pre-defined success criteria | 100% |
| Knowledge reuse | New hypotheses linking ≥ 1 prior learning | ≥ 60% |

## Consequences

### Positive

- Bets become explicit and cheap to refute early; fewer features are built on untested
  assumptions.
- Clear split with growth-009 avoids duplicated or conflicting statistical guidance.
- Negative results are preserved, preventing repeated failed experiments.

### Negative / Trade-offs

- Writing hypotheses and learning records adds overhead to each bet.
- Requires cultural acceptance that most hypotheses are refuted.
- Qualitative tests carry weaker evidence and require judgment.

## Alternatives Considered

- **Merging growth-009 and growth-011:** would mix process and statistics in one very
  long ADR; rejected in favour of a clear ownership split with cross-references.
- **Build-measure-learn without written hypotheses:** faster to start, but results are
  rationalized after the fact (HARKing).
