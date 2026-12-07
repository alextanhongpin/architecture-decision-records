# ADR team-001: Codelabs for Technical Onboarding

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-008](008-onboarding.md), [ADR team-010](010-self-onboarding.md), [ADR team-007](007-documentation.md)

## Context

Onboarding engineers onto an existing project is hard, especially when the project already
has an established structure, conventions and tooling. New joiners spend their first weeks
reverse-engineering the codebase instead of adding value, and the same core concepts are
explained one-to-one, over and over, by the same senior engineers.

Several teams use the same technology stack (for example Go services with Postgres), so much
of this knowledge is not project-specific and could be shared.

## Decision

We create **codelabs**: short, hands-on tutorials and workshops that walk an engineer through
the core concepts of a project by building or changing something small and real. Codelabs are
versioned alongside the code and are shared and extended across teams using the same
technology.

Rules:

- Each project MUST have at least one "first change" codelab that covers: cloning, running
  locally, running tests, the request flow through the main layers, and shipping a trivial
  change through CI.
- Codelabs SHOULD cover the project's core concepts (e.g. layering, error handling, migrations,
  testing approach) and link to the relevant ADRs instead of restating them.
- A codelab MUST be runnable end to end in under ~2 hours and MUST state its prerequisites,
  goals and expected outcome.
- Stack-wide codelabs (e.g. "writing a repository test with dockertest") live in a shared
  repository so other teams can reuse and extend them; project-specific ones live in the
  project's `docs/codelabs/` folder.
- Codelabs are maintained like code: they are reviewed in PRs, and any change that breaks a
  codelab updates it in the same PR. New joiners are asked to fix the issues they hit.
- Workshops (live sessions run from a codelab) MAY be recorded and linked from the codelab.

Suggested structure of a codelab:

```markdown
# Codelab: <topic>
Goal: what you will be able to do afterwards
Prerequisites: tools, access, prior codelabs
Steps: 1..n, each with a command or code change and the expected result
Check: how to verify you are done (a passing test, a working endpoint)
Further reading: related ADRs and docs
```

## Consequences

### Positive

- New engineers become productive faster and with less one-to-one hand-holding.
- Knowledge is captured once and reused across teams sharing the same stack.
- Codelabs double as living documentation and as a smoke test of the developer setup.

### Negative / Trade-offs

- Codelabs need maintenance; stale codelabs are worse than none. Ownership sits with the team
  owning the project.
- Upfront time investment from senior engineers to write the first codelabs.

## Alternatives Considered

- **Pairing only:** effective but does not scale and depends on who is available.
- **Static wiki pages:** cheaper to write but not hands-on and drift quickly from the code.
