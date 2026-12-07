# Growth ADRs

Decisions on how we define value, measure user behaviour and run experiments. The ADRs
form a sequence: value → funnel → segmentation → design → growth → strategy →
optimization → adoption → A/B testing → metrics → experimentation.

Canonical growth metric definitions (core action, active user, activation, retention,
churn, conversion, feature adoption) are owned by [growth-010](010-metrics-measurement.md).
The experiment statistical standard (α = 0.05, power 0.80, pre-registered MDE, no peeking
without a sequential design) is owned by [growth-009](009-ab-testing-framework.md); the
technical experimentation platform is [architecture-012](../architecture/012-ab-testing.md).

| ADR | Title | Status |
|---|---|---|
| [growth-001](001-defining-value.md) | Defining Value with an Impact-Effort Framework | Accepted |
| [growth-002](002-the-funnel.md) | Growth Funnel Analysis | Accepted |
| [growth-003](003-segment-users.md) | User Segmentation | Accepted |
| [growth-004](004-design-framework.md) | Growth Design Framework | Accepted |
| [growth-005](005-growth.md) | Growth Engineering Framework | Accepted |
| [growth-006](006-strategy.md) | Growth Strategy Framework | Accepted |
| [growth-007](007-optimization.md) | Growth Optimization Framework | Accepted |
| [growth-008](008-adoption-rate.md) | Feature Adoption Rate | Accepted |
| [growth-009](009-ab-testing-framework.md) | A/B Testing Framework and Statistical Standard | Accepted |
| [growth-010](010-metrics-measurement.md) | Metrics Measurement and Canonical Definitions | Accepted |
| [growth-011](011-product-experimentation.md) | Hypothesis-Driven Product Experimentation | Accepted |
