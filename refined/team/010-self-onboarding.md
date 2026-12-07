# ADR team-010: Self-Onboarding

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR team-008](008-onboarding.md), [ADR team-001](001-codelab.md)

## Context

A new engineer should be productive quickly in a new team, but not every team has a proper
onboarding process ([ADR team-008](008-onboarding.md) describes the one we aim for). Without it,
new engineers do not know what to look for, are afraid to ask questions, and context-switch
constantly when starting a task because of missing access or knowledge.

## Decision

New engineers take ownership of their own onboarding: they do not assume everything will be
provided, and they use the available sources before and alongside asking questions.

Expectations for the new engineer:

- **Ask questions.** It is the most obvious and effective starting point. Ask in the team's
  public channels rather than in private messages so answers are searchable for the next
  person.
- **Explore before asking**, in this order:
  1. the knowledge base (Confluence/Notion), repository READMEs and ADRs;
  2. code, pull/merge requests and issues on GitHub/GitLab/Bitbucket, to see how similar
     changes were made and reviewed;
  3. past conversations in Slack (or the team's chat tool).
- **Write down what you learn.** Keep notes of setup steps, gotchas and answers, and turn them
  into documentation or codelab fixes.
- **Request access early.** List the access a first task needs and request it in one batch.

Expectations for the team:

- Questions from new joiners are always welcome. In large organizations, the same questions
  being asked repeatedly is itself a red flag that documentation is missing or hard to find;
  the fix is to improve documentation, not to discourage questions.

## Consequences

### Positive

- New engineers become productive even where formal onboarding is weak.
- Each new joiner leaves the onboarding material better than they found it.

### Negative / Trade-offs

- Relies on the new engineer's initiative; it complements, and does not replace, structured
  onboarding.
