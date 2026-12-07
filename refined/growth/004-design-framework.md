# ADR growth-004: Growth Design Framework

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR growth-002](002-the-funnel.md), [ADR growth-009](009-ab-testing-framework.md), [ADR backend-026](../backend/026-red-monitoring.md) (RED metrics)

## Context

Growth work changes user experiences, and those changes must move business metrics
without eroding trust or usability. We also need services to be described in terms the
business understands, so product, design and engineering can agree on what a service
does, what can go wrong, and how success is measured. The original ADR mixed these ideas
with large speculative code (simulated "grandmother tests", per-form auto-analysis) and a
few errors: RED was expanded as "Request, Error, Duration" (it is **Rate**, Errors,
Duration), a CTA checker treated "learn more" as both clear and vague, and an experiment
table used the experiment ID as a primary key for per-user rows.

## Decision

Every growth-facing change is designed with two artifacts: a **service definition**
(business actions, consequences, failure scenarios and metrics) and a **journey design**
(touchpoints, friction points and success criteria). Design follows four principles and
is validated with real users and, where traffic allows, an A/B test.

### Design principles

1. **Measurable** — every design change states its success metric (from the catalog in
   [ADR growth-010](010-metrics-measurement.md)) and a guardrail metric before it is built.
2. **Low friction** — minimize steps, fields and decisions; ask only for data we use now
   (progressive profiling for the rest); validate inline.
3. **Progressive disclosure** — show the minimum needed for the current goal; introduce
   advanced features in context (see [ADR growth-008](008-adoption-rate.md)).
4. **Ethical persuasion** — social proof, defaults and reminders are allowed; dark
   patterns (fake urgency, hidden costs, confirm-shaming, hard-to-cancel flows) are not.

### Rules

- A service definition **MUST** describe each user-facing action in plain language:
  who can perform it, prerequisites, expected outcome, success metrics, and failure
  scenarios with user-visible behaviour and mitigation.
- Each service **MUST** expose RED metrics — **Rate** (requests/s), **Errors**
  (failed requests/s or error ratio) and **Duration** (latency histogram, p50/p95/p99) —
  per action, per [ADR backend-026](../backend/026-red-monitoring.md), plus the business
  metric each action is meant to move.
- Journeys **MUST** be instrumented as funnels ([ADR growth-002](002-the-funnel.md)) so
  drop-off per touchpoint is measurable.
- New or changed flows **MUST** pass a moderated usability test with at least five
  participants from the target segment ("grandmother test": a first-time user completes
  the task without help). Automated heuristics may flag issues but do not replace it.
- Accessibility: flows **MUST** meet WCAG 2.2 AA (keyboard navigation, labels, contrast,
  screen-reader support).
- Changes expected to move a metric **SHOULD** ship behind a flag as an A/B test
  ([ADR growth-009](009-ab-testing-framework.md)); low-traffic surfaces may use a staged
  rollout with before/after comparison, clearly labelled as non-causal.

### Service definition (example)

```yaml
service: user_authentication
description: Lets people sign in securely to reach their own data.
business_value: Protects user data and enables personalized experiences.
actions:
  - id: login
    name: Sign in
    actor: anonymous
    prerequisites: [registered_email, password_or_passkey]
    expected_outcome: Authenticated session created
    success_metrics: [login_success_ratio, time_to_login_p95]
    failure_scenarios:
      - id: wrong_credentials
        user_sees: Inline error and a password-reset link
        mitigation: Rate limit per account and IP (backend-004)
      - id: identity_provider_down
        user_sees: Retry message; existing sessions keep working
        mitigation: Circuit breaker and status-page update
  - id: logout
    name: Sign out
    actor: authenticated
    expected_outcome: Session revoked on all devices that share it
consequences:
  - id: session_created
    description: User can access profile, preferences and history
    impact: immediate
    risk: medium
metrics:
  red: per_action
  business: [login_success_ratio, activation_rate]
```

### Friction checklist (journey review)

| Check | Default target |
|---|---|
| Form fields on first screen | ≤ 5; everything else optional or deferred |
| Autocomplete / sensible defaults | Enabled for name, email, address, payment |
| Inline validation | On every field, with the fix stated in the message |
| Primary CTA | One per screen; verb + object ("Create project"); avoid "Submit", "Click here" |
| Time to first value | Measured; target set per product in the catalog |
| Error states | Every failure scenario in the service definition has a designed state |

### Storage for design experiments

Design experiments reuse the shared experimentation tables from
[ADR architecture-012](../architecture/012-ab-testing.md); journey events go to the event
pipeline of [ADR growth-002](002-the-funnel.md). If a team needs a local journey table, it
follows the same shape:

```sql
CREATE TABLE user_journey_events (
    id             BIGSERIAL PRIMARY KEY,
    journey_id     TEXT        NOT NULL,
    user_id        TEXT        NOT NULL,
    touchpoint_id  TEXT        NOT NULL,
    event_type     TEXT        NOT NULL CHECK (event_type IN ('enter','interact','complete','abandon')),
    properties     JSONB,
    occurred_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_journey_events_user ON user_journey_events (user_id, occurred_at);
CREATE INDEX idx_journey_events_touchpoint ON user_journey_events (touchpoint_id, occurred_at);
```

## Consequences

### Positive

- Business and engineering share one description of each service and its failure modes.
- Every design change has a metric and guardrail, so impact is measurable.
- Accessibility and usability are part of the definition of done, not afterthoughts.

### Negative / Trade-offs

- Writing service definitions and running usability sessions takes time.
- Low-traffic surfaces cannot always be A/B tested; their evidence is weaker.
- Tension between persuasion and user trust requires judgment; we err towards trust.

## Alternatives Considered

- **Automated "grandmother test" simulation:** cheap, but it measures our assumptions,
  not real users; rejected as a gate, kept as a linting aid.
- **Design-only review without metrics:** faster, but outcomes cannot be evaluated.
