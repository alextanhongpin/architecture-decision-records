# ADR team-008: Structured Engineer Onboarding

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-001](001-codelab.md), [ADR team-010](010-self-onboarding.md), [ADR team-003](003-on-call.md)

## Context

Ad-hoc onboarding leaves new engineers waiting for access, unsure what to work on and afraid
to ask questions. The time to first meaningful contribution varies widely depending on who
happens to help them. Industry guides on engineer onboarding converge on the same idea: a
structured plan with clear milestones, a buddy, and early, small wins.

## Decision

Every team runs a **structured onboarding plan** owned by the hiring manager, with a named
onboarding buddy for each new engineer.

Before day one:

- Accounts and access (SSO, repositories, cloud, CI/CD, observability, chat channels) are
  requested via the standard access-request flow (access as code where available) so they are
  ready on day one.
- The buddy and a starter task are assigned.

Milestones:

- **Week 1:** meet the team and key stakeholders; understand roles and responsibilities; set
  up the development environment; complete the project's "first change" codelab
  ([ADR team-001](001-codelab.md)); merge a first small PR.
- **First 30 days:** deliver a few scoped tasks across the main parts of the codebase; read the
  core ADRs and architecture docs; attend team rituals (standup, grooming, retrospective).
- **First 60 days:** own a medium-sized feature end to end; shadow on-call
  ([ADR team-003](003-on-call.md)).
- **First 90 days:** work independently; join the on-call rotation; give feedback on the
  onboarding plan.

Rules:

- The buddy has explicit time allocated (around 20% in the first two weeks) and holds regular
  check-ins.
- The manager holds 30/60/90-day check-ins against the milestones.
- New joiners update the onboarding docs with anything that was missing or wrong.
- New joiners are also expected to self-serve where possible ([ADR team-010](010-self-onboarding.md)).

## Consequences

### Positive

- Predictable ramp-up and earlier contributions.
- Onboarding docs stay current because each new joiner improves them.

### Negative / Trade-offs

- Requires preparation before every start date and buddy time away from delivery.

## References

- https://www.greenhouse.com/blog/structured-approach-engineer-onboarding
- https://codesubmit.io/blog/guide-to-onboarding-developers/
- https://medium.com/@allencoded/one-approach-to-onboarding-engineers-beb105c6a434
