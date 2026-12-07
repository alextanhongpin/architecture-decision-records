# ADR frameworks-001: Quadrant Technique for Relative Decisions

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-001](../growth/001-defining-value.md) (impact-effort application)

## Context

Not every decision can be measured quantitatively, but options can still be compared
*relative to one another*. Binary judgments (yes/no, build/don't build) throw away
information: "a weak yes" and "a strong yes" lead to the same outcome, and a feature that
is valuable but hard looks the same as one that is valuable and easy. We want a
lightweight, visual technique that adds range to decisions without pretending to be
precise.

## Decision

When choosing between options that are hard to quantify, we **plot them on a
two-dimensional quadrant**: pick two independent axes that matter for the decision, place
each option relative to the others, and act according to the quadrant it lands in.

### Rules

- Choose **two axes that are independent** (e.g. value and difficulty), each with a clear
  direction and a one-sentence definition written on the chart.
- Place options **relative to each other**, not on an absolute scale. If a numeric scale
  helps, use 1–10 with the midpoint as the quadrant boundary; consistency within one chart
  matters more than precision.
- **Decide what each quadrant means before placing options**, so the placement is not
  bent to justify a preferred outcome.
- Placement is done by the people with the relevant knowledge (e.g. product for value,
  engineering for difficulty) and the chart is kept with the decision record.
- Revisit the chart when new information arrives; positions are estimates.
- Use a quadrant to **rank and discuss**, not as an automated decision: an option near a
  boundary deserves conversation, not a mechanical verdict.

### Example 1: feature prioritization (value × difficulty)

| | Easy | Difficult |
|---|---|---|
| **High value** | Quick wins — do first | Major projects — plan and decompose |
| **Low value** | Fill-ins — use spare capacity | Money pits — avoid |

[ADR growth-001](../growth/001-defining-value.md) applies this pattern with a scoring
rubric for growth initiatives.

### Example 2: hiring decisions (direction × conviction)

One axis is the direction (no ↔ yes), the other the conviction (soft ↔ strong):

| | No | Yes |
|---|---|---|
| **Strong** | Strong no | Strong yes |
| **Soft** | Soft no | Soft yes |

Interviewers record both dimensions. A panel of soft yeses signals a different risk than a
mix of strong yes and strong no, which a plain yes/no tally would hide. Each placement is
backed by written evidence from the interview.

### Other uses

- Risk assessment: likelihood × impact.
- Technical debt: cost of delay × effort to fix.
- Vendor selection: fit to requirements × total cost.

## Consequences

### Positive

- Fast, visual and easy to explain to non-specialists.
- Captures nuance that binary decisions lose.
- Makes disagreement explicit: people can argue about a position on the chart.

### Negative / Trade-offs

- Subjective; positions reflect the judgment of whoever places them.
- Only two dimensions; decisions with more factors need a weighted scoring model.
- Boundaries are arbitrary; options near the middle need discussion.

## Alternatives Considered

- **Binary yes/no decisions:** simplest, but lose the strength of conviction.
- **Weighted scoring matrices:** better for many criteria, heavier to run and prone to
  false precision.
