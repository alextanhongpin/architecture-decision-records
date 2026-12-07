# ADR team-007: Documentation Structure

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-001](001-codelab.md), [ADR team-005](005-git-pull-request.md), [ADR team-003](003-on-call.md)

## Context

Documenting our work helps others understand the decisions made while designing a project.
However, we have no clear guidelines on what good documentation looks like, and there is no
single template for documenting technical decisions. Instead there are many formats for
different purposes: changelogs, deployment changelogs, runbooks, architecture diagrams,
architecture decision records (ADRs), user stories, use cases, C4 diagrams, UML (sequence and
flow diagrams), ERDs and more.

Without guidance, documentation ends up scattered, duplicated or missing, and readers do not
know where to look.

## Decision

We classify documentation by **purpose**, use one standard format per purpose, and keep it in
the repository next to the code whenever possible. Good documentation starts from the
repository README.

| Category | Question it answers | Format | Location |
|---|---|---|---|
| Entry point | What is this and how do I run it? | `README.md` | repo root |
| Decisions | Why did we choose this? | ADR (see `refined/CONVENTIONS.md`) | `docs/adr/` or this ADR repo |
| Architecture | How do the parts fit together? | C4 context/container diagrams; Mermaid sequence diagrams | `docs/architecture/` |
| Data | What do we store? | ERD generated from the schema | `docs/data/` |
| Requirements | What should it do for whom? | User stories, use cases | issue tracker |
| Operations | What do I do when it breaks? | Runbook per service / alert | `docs/runbooks/` |
| Change history | What changed and when? | `CHANGELOG.md` (Keep a Changelog style), deployment log | repo root / CD tool |
| Learning | How do I get productive? | Codelabs ([ADR team-001](001-codelab.md)) | `docs/codelabs/` |

Rules:

- Every repository MUST have a README with: purpose, owner (squad and channel), how to run,
  test and deploy, configuration, and links to the other documents above.
- Every paging alert MUST link to a runbook ([ADR team-003](003-on-call.md)).
- Significant or hard-to-reverse technical decisions MUST be recorded as ADRs.
- Diagrams SHOULD be diagrams-as-code (Mermaid, PlantUML/C4) so they are reviewed and versioned
  with the code.
- Documentation changes ship in the same PR as the code change that makes them necessary.
- Templates for each category are kept in a shared templates repository so documents look
  consistent and are easy to digest.

## Consequences

### Positive

- Readers know where to find each kind of information.
- Docs-as-code keeps documentation reviewed and closer to the truth.

### Negative / Trade-offs

- Requires discipline in reviews to keep docs updated.
- Some audiences (non-engineers) prefer a wiki; we link from the wiki to the repository instead
  of duplicating content.

## Alternatives Considered

- **Wiki-only documentation (Confluence/Notion):** easy to edit but drifts from the code and is
  not reviewed.
- **One universal template:** simpler but fits no purpose well.
