# ADR growth-006: Growth Strategy Framework

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-001](001-defining-value.md), [ADR growth-005](005-growth.md), [ADR growth-007](007-optimization.md), [ADR growth-008](008-adoption-rate.md), [ADR growth-009](009-ab-testing-framework.md), [ADR growth-010](010-metrics-measurement.md), [ADR growth-011](011-product-experimentation.md)

## Context

We want growth work to produce value quickly while building toward sustainable long-term
growth. In practice teams either chase quick wins without measurement, or start large
programmes that take quarters to show any result. The original ADR expressed the strategy
as hundreds of lines of placeholder Go structs (with a receiver named `os`, shadowing the
standard library) and promised fixed lifts ("20–30%") for generic actions. What it did
contain is a sound structure: four strategic pillars, each with a small set of rates to
manage.

## Decision

Our growth strategy has **four pillars** — product value, experimentation, optimization
and analytics — each with a few headline rates, a target, an owner and a quarterly review.
Work inside each pillar is prioritized with the impact-effort framework
([ADR growth-001](001-defining-value.md)); detailed practices live in the ADRs referenced
per pillar.

### Pillar 1: Product value (deliver value immediately)

| Rate | Definition | Detail |
|---|---|---|
| Adoption rate | Feature adopters / eligible active users (28-day window) | [growth-008](008-adoption-rate.md) |
| Success rate | Users who complete the job the feature exists for (success event within the time-to-success target) / users who start it | Defined per feature in the catalog |
| Demand rate | Users expressing demand (waitlist joins, feature requests, upgrade-intent clicks) / active users | Leading indicator for roadmap bets |

Rules:

- Each feature **MUST** declare its success event and time-to-success target before launch.
- Pillar targets are set as absolute values with a baseline date (e.g. "adoption rate from
  18% on 2026-12-01 to 25% by 2027-03-31"), never as unmeasured "lifts".

### Pillar 2: Experimentation (learn fast)

| Rate | Definition |
|---|---|
| Experiment velocity | Experiments concluded per team per month |
| Win rate | Concluded experiments whose primary metric improved significantly / concluded experiments |
| Average realized uplift | Mean relative effect of shipped winners, measured on the primary metric |
| Power compliance | Experiments that reached their pre-registered sample size / concluded experiments |

Rules:

- Experiments follow the statistical standard of [ADR growth-009](009-ab-testing-framework.md)
  (α = 0.05, power 0.80, pre-registered MDE) and the hypothesis process of
  [ADR growth-011](011-product-experimentation.md).
- A low win rate is normal (we expect roughly 20–40%); we optimize **learning velocity**,
  not win rate, and never tune analysis to raise it.

### Pillar 3: Optimization (reduce cost and time, increase revenue)

Cost, time-to-value, revenue and process optimization follow
[ADR growth-007](007-optimization.md). The headline rates are cost per active user,
median time-to-value for new users, and net revenue retention.

### Pillar 4: Analytics (measure effectively, visualize simply)

- One metric catalog with canonical definitions ([ADR growth-010](010-metrics-measurement.md)).
- Three dashboard tiers: executive (North Star + AARRR, monthly), team (driver metrics,
  weekly), operational (real-time health, owned by on-call).
- Every dashboard tile links to its metric definition and owner.
- Insights are written as decisions or questions with an owner ("activation dropped 3 pts
  for Android signups since release 5.2 — owner: mobile team, investigate by Friday").

### Operating cadence

| Cadence | Activity |
|---|---|
| Weekly | Team reviews driver metrics, running experiments and quick wins |
| Monthly | Growth review: pillar rates vs targets, roadmap re-scoring |
| Quarterly | Strategy review: targets reset, pillar capacity rebalanced |

Capacity guideline: about 60% on validated major projects, 25% on experiments and quick
wins, 15% on analytics and optimization foundations; rebalanced quarterly.

### Strategy record

Each quarter's strategy is recorded in a short document per pillar:

```yaml
pillar: product_value
owner: product-growth
quarter: 2027-Q1
rates:
  - name: adoption_rate.reports_export
    baseline: { value: 0.18, as_of: 2026-12-01 }
    target: { value: 0.25, by: 2027-03-31 }
  - name: success_rate.reports_export
    baseline: { value: 0.62, as_of: 2026-12-01 }
    target: { value: 0.70, by: 2027-03-31 }
initiatives:
  - id: GRO-142
    quadrant: quick_win
    hypothesis_id: HYP-77
```

## Consequences

### Positive

- A small, stable set of rates per pillar that everyone can name.
- Immediate value (pillar 1) and learning (pillar 2) are balanced with foundations
  (pillars 3–4).
- Targets with baselines and dates make progress auditable.

### Negative / Trade-offs

- Rates require reliable instrumentation before targets are meaningful.
- Capacity splits are guidelines; strong opportunities may justify deviating.
- Quarterly cadence can feel slow for very early products, which may use monthly cycles.

## Alternatives Considered

- **OKRs only:** we use OKRs to express targets, but the pillar structure keeps metric
  definitions and ownership stable across quarters.
- **Code-driven strategy engines:** the original struct-heavy design added no decision
  value; strategy is a document plus dashboards.
