# ADR team-005: Pull Request Guidelines

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-007](007-documentation.md)

## Context

A pull request (PR) is not just about adding or removing lines of code. It is the unit of
review, the record of why a change was made, and often the only documentation of a decision.

A good PR lets someone without prior context understand the change well enough to have
implemented it themselves. Large PRs with no description get superficial reviews, take long to
merge, and are hard to revert.

## Decision

We keep PRs **small, focused and self-explanatory**.

Size and scope:

- A PR SHOULD do one thing (one feature slice, one fix, one refactor). Refactors and behavior
  changes go in separate PRs.
- A PR SHOULD be reviewable in under ~30 minutes; as a guideline, aim for fewer than ~400
  changed lines excluding generated files and snapshots.
- Large features are split into a stack of incremental PRs, using feature toggles to merge
  unfinished work safely.

Description (enforced via a PR template):

- **What** changed and **why** (link to the issue/ADR).
- **How** it works: key design choices and anything non-obvious.
- **How to test**: commands, test cases, screenshots or snapshot diffs.
- **Risk and rollout**: migrations, toggles, rollback plan.

Hygiene:

- Commits follow the team's commit message convention; the PR title is a good squash-commit
  message.
- CI (lint, tests) MUST be green before review is requested.
- Authors review their own diff first and annotate tricky parts.

## Consequences

### Positive

- Faster, deeper reviews and fewer defects.
- PR history becomes useful documentation for future readers.
- Small changes are easier to revert.

### Negative / Trade-offs

- Splitting work takes planning, and stacked PRs add some coordination overhead.

## Alternatives Considered

- **Large feature PRs:** fewer PRs to track, but slow, shallow reviews and risky merges.
