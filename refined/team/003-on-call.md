# ADR team-003: On-Call Rotation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR infra-002](../infra/002-alerts.md), [ADR team-009](009-noisy-alerts.md), [ADR team-011](011-burnout.md)

## Context

The on-call rotation should involve all engineers, but several issues are usually not
addressed when the schedule is created:

- **Experience:** on-call is tough for new joiners who lack context on the system.
- **Action under pressure:** without guidance it is easy to be clueless, or careless, while
  trying to resolve an incident.
- **Responsibility:** an issue can span frontend, backend and infrastructure, and the team may
  not have engineers who know every part of the stack.
- **Unknown services:** we sometimes have to deal with services written by other teams, with
  zero context on what they do.

## Decision

On-call is planned deliberately: every rotation has backup, every page is actionable and
documented, and every incident improves the runbook.

Rotation:

- All engineers in the owning squad join the rotation. Each shift MUST have a **primary** and
  a **secondary** on-call engineer.
- New joiners MUST shadow a more senior engineer (as secondary) for at least one full rotation
  before becoming primary, and SHOULD do a reverse-shadow (primary with the senior as
  secondary) next.
- Escalation paths (secondary, squad lead, owning team of a dependency) MUST be written down
  and reachable from the paging tool.

Alerts that page:

- Only alerts that follow [ADR infra-002](../infra/002-alerts.md) may page: symptom-based,
  actionable, owned by exactly one squad. Noisy alerts are fixed or removed per
  [ADR team-009](009-noisy-alerts.md).
- Every paging alert MUST link to:
  - the runbook, with mitigation steps and previous resolutions;
  - the relevant dashboard and pre-filtered centralized logs (e.g. Kibana/Grafana), filtered
    by `service` and `env` (see [ADR infra-001](../infra/001-logging.md));
  - the project repository;
  - any other relevant documents (architecture diagram, owning team contacts).

During and after an incident:

- Mitigate first, then fix. Prefer safe, reversible mitigations: roll back, scale, or switch
  off the offending feature with a feature toggle. Feature toggles for risky or non-core
  functionality are therefore mandatory.
- A quick fix is not always desirable; if a mitigation could cause more damage (data loss,
  inconsistent state), escalate before acting.
- For services owned by another team, contact the owners first. If no owner is reachable,
  toggle the feature off where possible, then take time to understand the service before
  deciding on a resolution.
- When an issue is resolved and is expected to recur, the resolution steps MUST be added to the
  runbook.
- Unexpected, high-priority incidents (customer impact or SLO breach) MUST get a blameless
  post-mortem with action items that have owners and due dates.

Wellbeing:

- On-call load is tracked (pages per shift, out-of-hours pages). Out-of-hours pages are
  compensated with time off, in line with [ADR team-011](011-burnout.md).

## Consequences

### Positive

- New joiners ramp up safely; no one is alone on an unfamiliar system.
- Runbooks and linked context shorten time to mitigate.
- Post-mortems turn incidents into systemic improvements.

### Negative / Trade-offs

- Primary plus secondary doubles the number of people on the rota at any time.
- Maintaining runbooks and alert links takes continuous effort.
- Mandatory feature toggles add some code and configuration overhead.

## Alternatives Considered

- **Dedicated ops/SRE team on-call for everything:** removes the feedback loop between those who
  build a service and those who operate it.
- **Single on-call without backup:** cheaper but fragile and stressful.
