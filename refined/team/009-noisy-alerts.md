# ADR team-009: Eliminating Noisy Alerts

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR infra-002](../infra/002-alerts.md), [ADR team-003](003-on-call.md), [ADR team-011](011-burnout.md)

## Context

Noisy alerts add fatigue. When most alerts are false positives, flapping, duplicated or not
actionable, on-call engineers learn to ignore them, real incidents are missed, and out-of-hours
pages for nothing burn people out.

Typical sources of noise: cause-based alerts on resource metrics (CPU spikes) that do not
affect users, error-rate thresholds evaluated on very low traffic, alerts without an owner,
duplicate alerts for one underlying problem, and alerts nobody knows how to act on.

## Decision

We treat alert noise as a defect. Every alert must be **actionable, symptom-based and owned**,
as defined in [ADR infra-002](../infra/002-alerts.md), and noisy alerts are fixed or deleted.

Rules:

- An alert that pages MUST require human action now. If the right response is "wait and see"
  or "look tomorrow", it becomes a ticket-level alert or a dashboard, not a page.
- Every alert MUST have exactly one owning squad and a runbook link. Alerts without an owner
  are deleted.
- Page on user-facing symptoms (error rate, latency, availability against an SLO); use cause
  metrics (CPU, memory, queue depth) for dashboards and diagnosis unless they predict imminent
  user impact (e.g. disk full within hours).
- Error-rate alerts MUST require a minimum request volume and a sustained window to avoid
  firing on a handful of requests.
- Related alerts are grouped/deduplicated in the alert manager so one incident produces one
  page.
- After every on-call shift, the outgoing engineer reviews each page: was it actionable? If
  not, a follow-up ticket to tune or delete the alert is created and prioritized.
- The squad reviews alert statistics monthly (pages per week, percentage actionable,
  out-of-hours pages). Target: at least 80% of pages actionable, and on average no more than
  two pages per on-call shift.

## Consequences

### Positive

- On-call engineers trust alerts and respond faster.
- Less fatigue and fewer out-of-hours interruptions.

### Negative / Trade-offs

- Tuning thresholds and removing alerts carries a risk of missing an edge case; SLO-based
  alerting and dashboards mitigate it.
- Regular alert reviews cost time.
