# ADR prompt-005: Prompting Models for Code Review

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR prompt-001](001-basics.md), [ADR team-005](../team/005-git-pull-request.md)

## Context

Having a second pair of eyes on code is useful, and a model can give fast, constructive feedback
before a human review. Unstructured "review this code" prompts produce generic or nitpicky
comments and miss what matters.

## Decision

We use a **structured code review prompt pattern** ([ADR prompt-001](001-basics.md)) as a
pre-review step; it complements, and never replaces, human review
([ADR team-005](../team/005-git-pull-request.md)).

The prompt provides:

- **Context:** the purpose of the change (PR description), the diff, and relevant surrounding
  code or ADRs.
- **Rubric, in priority order:** correctness and bugs, security, error handling, concurrency,
  performance, tests, readability and naming, consistency with our conventions.
- **Tone:** constructive and specific; explain why and suggest a fix.
- **Output format:** a list of findings, each with severity (`blocker`, `major`, `minor`,
  `nit`), file and line, explanation and suggested change; plus a short summary. "No issues
  found" is an acceptable answer.

Rules:

- The author remains responsible for every change; findings are suggestions, verified before
  acting on them.
- Only approved providers/tools are used, and secrets are never included in the prompt.

## Consequences

### Positive

- Faster feedback and fewer trivial issues reaching human reviewers.

### Negative / Trade-offs

- False positives cost time; the rubric and severities keep the signal high.
