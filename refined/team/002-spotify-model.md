# ADR team-002: Team Structure Based on the Spotify Model

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-007](007-documentation.md)

## Context

As the engineering organization grows, a single team with a shared backlog stops scaling:
ownership becomes unclear, decisions slow down, and engineers working on the same technology
in different teams stop sharing knowledge. We need a structure that keeps teams autonomous and
aligned on outcomes, while still letting specialists share practices across teams.

The "Spotify model" (squads, tribes, chapters, guilds) is a well-known reference for this. It
is also widely criticized when copied literally: Spotify itself never fully operated this way,
and adopting the vocabulary without the underlying autonomy and alignment changes nothing.

## Decision

We adopt the **concepts** of the Spotify model as a lightweight structure, not as a rigid
framework.

- **Squad:** a small (5-9 people), cross-functional, long-lived team that owns a product area
  or set of services end to end (build, deploy, operate, on-call). Each squad has a clear
  mission and owns its backlog and ways of working.
- **Tribe:** a group of squads working in a related area (target: fewer than ~100 people) that
  share planning and dependencies.
- **Chapter:** people with the same skill across squads in a tribe (e.g. backend, frontend,
  infra). Chapters own craft standards (coding conventions, ADRs for their stack, hiring bar,
  career growth). The chapter lead is typically the line manager.
- **Guild:** an opt-in community of interest across the whole organization (e.g. testing,
  observability). Guilds share knowledge through talks, codelabs and recommendations.

Rules:

- Every service, alert and repository MUST have exactly one owning squad.
- Squads MUST be able to ship without hand-offs for the common case; recurring cross-squad
  dependencies are a signal to adjust squad boundaries.
- Cross-cutting technical decisions are recorded as ADRs and owned by the relevant chapter.
- We review the structure at least yearly; we change it when it gets in the way rather than
  forcing the work to fit the model.

## Consequences

### Positive

- Clear ownership of services, alerts and on-call (see [ADR team-003](003-on-call.md)).
- Autonomous squads move faster; chapters and guilds keep practices consistent.

### Negative / Trade-offs

- Matrix management (squad for work, chapter for craft) can blur accountability if roles are
  not explicit.
- Autonomy can lead to divergent tooling; chapters must actively curate shared standards.

## Alternatives Considered

- **Component teams (frontend/backend/infra):** strong specialization but every feature needs
  hand-offs.
- **Team Topologies:** compatible with this ADR; we borrow its "stream-aligned" and
  "platform" team notions for squads and the infra/platform squad.

## References

- Atlassian, "The Spotify model for scaling agile": https://www.atlassian.com/agile/agile-at-scale/spotify
