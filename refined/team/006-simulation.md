# ADR team-006: Career Path Simulations

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-001](001-codelab.md)

## Context

Most developers have a fixed set of responsibilities and stay in that comfort zone for years.
That does not encourage growth.

Throwing people out of their comfort zone, for example by suddenly making them lead a real
project, is not the answer either: they lack both the confidence and the knowledge, and the
real project bears the risk.

## Decision

We use **career path simulations**: time-boxed exercises in which an engineer practices the
next role on a realistic but safe scenario before doing it on a real project.

How it works:

1. The engineer and their manager pick a target role or skill (e.g. tech lead, system
   design, incident commander).
2. The engineer receives a simulation prompt describing the scenario, for example:

   ```text
   You are a backend lead in an AI company.
   You are expected to lead a new project.
   ```

3. From the prompt, the engineer outlines their approach (scope, architecture, plan, risks,
   team setup), writes the artifacts the role would produce (e.g. an ADR, a project plan),
   and executes a small slice of the project.
4. A mentor who has done the role reviews the output and gives feedback in a debrief.

Rules:

- Simulations are time-boxed (typically one to two weeks of part-time effort) and agreed with
  the manager as part of the growth plan.
- Scenarios SHOULD reuse our real constraints and stack so the learning transfers.
- Successful simulations are followed by a real, scoped opportunity in the target role.

## Consequences

### Positive

- Engineers build confidence and skills without putting real projects at risk.
- Managers get a concrete signal of readiness for a new role.

### Negative / Trade-offs

- Takes time from delivery work and from mentors.
- A simulation cannot fully reproduce real stakeholder and time pressure.

## Alternatives Considered

- **Learning on the job:** realistic, but risky for the project and stressful for the engineer.
- **Courses only:** low risk but rarely transfer to our context.
