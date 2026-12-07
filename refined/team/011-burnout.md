# ADR team-011: Avoiding Burnout

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-003](003-on-call.md), [ADR team-009](009-noisy-alerts.md)

## Context

A lot of context switching is bad. Engineers who are constantly interrupted by support
requests, chat messages, meetings, reviews and alerts lose the long uninterrupted time that
deep work needs, deliver less, and burn out over time. On-call and noisy alerts make it worse.

## Decision

We protect focus time and make interrupt-driven work explicit and bounded.

- **Separate coding time from interrupt time.** Each engineer blocks focus time in the calendar
  (at least two half-day blocks per week). Meetings are not scheduled in these blocks.
- **Batch interruptions.** Reviews, chat and email are handled in set windows rather than
  continuously; urgent matters go through the on-call channel.
- **Interrupt shield.** Each squad rotates an "interrupt" role (often the on-call primary) that
  handles support requests and ad-hoc questions, so the rest of the squad can focus.
- **Limit work in progress.** An engineer has at most one main task and one small side task at
  a time.
- **Sustainable on-call.** Noisy alerts are fixed ([ADR team-009](009-noisy-alerts.md));
  out-of-hours pages are compensated with time off ([ADR team-003](003-on-call.md)).
- **Watch the signals.** Managers track overtime, out-of-hours pages and unused leave, and
  discuss workload in one-on-ones.

## Consequences

### Positive

- More deep work and better quality.
- Lower risk of burnout and attrition.

### Negative / Trade-offs

- Slower responses to non-urgent requests.
- The interrupt role carries a heavier load and must rotate fairly.
