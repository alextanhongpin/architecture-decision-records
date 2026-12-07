# ADR infra-002: Alerting Strategy

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-009](../team/009-noisy-alerts.md), [ADR team-003](../team/003-on-call.md), [ADR infra-001](001-logging.md)

## Context

We need a consistent way to create alerts for services, monitor them in real time and notify
developers (pager, Slack, email).

Two well-known metric sets apply:

- **RED** for request-driven services: Rate, Errors, Duration.
- **USE** for resources: Utilization, Saturation, Errors.

Naive error-rate alerts are noisy. The error rate (errors / requests in a window) ignores
volume: 1 error out of 2 requests and 1,000 errors out of 2,000 are both 50%. On low traffic a
handful of failures fires the alert, which leads teams to raise thresholds to absurd levels
(e.g. "only alert above 50%"), which in turn hides real incidents on busy services.

Assigning static priorities to alerts also does not work well: every alert ends up "high
priority". What matters is how fast a problem is consuming our reliability budget and
therefore how fast someone must act.

## Decision

We alert on **user-facing symptoms measured against SLOs**, using **burn-rate** alerts whose
**speed of escalation** decides whether they page or open a ticket. Every alert is actionable,
owned by one squad, and links to a runbook.

SLIs and SLOs:

- Every service defines SLIs from its RED metrics (availability = non-5xx / total requests;
  latency = share of requests faster than a threshold) and an SLO over a 28-day window (e.g.
  99.9% availability).
- An **SLA** is the external, contractual promise and is looser than the SLO (e.g. less than
  10% errors over a week for an internal beta). We alert on SLOs, never directly on SLAs.
- USE metrics (CPU, memory, connection pools, queue depth) feed dashboards and diagnosis. They
  only alert when they predict imminent user impact (e.g. disk full within 4 hours, queue age
  above the processing SLO).

Escalation speed (multi-window burn rate):

| Severity | Condition (both windows must hold) | Action |
|---|---|---|
| Fast burn | burn rate > 14.4 over 1h **and** over 5m (2% of the monthly budget in 1 hour) | Page on-call |
| Medium burn | burn rate > 6 over 6h **and** over 30m | Page on-call during business hours, otherwise ticket |
| Slow burn | burn rate > 1 over 3d **and** over 6h | Ticket to the owning squad |

- The short window makes alerts resolve quickly once the problem stops; the long window gives
  confidence (this replaces "90% errors in the last 5 minutes" style thresholds).
- Every error-rate or latency alert MUST also require a minimum request volume in the window
  (e.g. at least 100 requests) so low traffic cannot trigger it. Low-traffic services use
  synthetic probes against `/readyz` or longer windows instead.

Alert requirements:

- **Actionable:** a page means a human must act now; otherwise it is a ticket or a dashboard.
- **Owned:** exactly one owning squad, encoded as an alert label (`team`), matching the service
  catalog.
- **Documented:** annotations link to the runbook, dashboard, pre-filtered logs
  (`service`, `env`) and repository ([ADR team-003](../team/003-on-call.md)).
- **Defined as code:** alert rules live in version control next to the service (e.g.
  Prometheus rules or Grafana alerting provisioning) and are reviewed in PRs.
- **Deduplicated:** the alert manager groups by `service` and `alertname` so one incident sends
  one notification.

Notification channels:

- Pages go to the paging tool (e.g. PagerDuty/Opsgenie) for the owning squad's rotation.
- Tickets and non-urgent alerts go to the squad's Slack alerts channel and create an issue.
- Email is not used for actionable alerts.

## Consequences

### Positive

- Fewer, more meaningful pages that reflect real user impact.
- Low-traffic noise is eliminated without hiding incidents on busy services.
- Consistent alert definitions and ownership across services.

### Negative / Trade-offs

- Each service must define SLIs/SLOs before it can be alerted on properly.
- Burn-rate rules are less intuitive than static thresholds and need tooling/templates.
- Cause-only problems that do not yet affect users may surface later than with resource alerts.

## Alternatives Considered

- **Static error-rate thresholds:** simple but noisy on low traffic and blind on high traffic.
- **Static priority levels per alert:** degrade into "everything is P1".

## References

- Google SRE Workbook, "Alerting on SLOs".
