# ADR backend-006: Document Significant Decisions as ADRs

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-007](007-system-flow.md) (system flows); `refined/CONVENTIONS.md` (repository template and status vocabulary)

## Context

Many technical decisions are not visible in code: why we chose one database, why a pattern is
forbidden, which trade-off we accepted. Code comments explain *how*, rarely *why*, and do not
survive rewrites or language migrations. Without written decisions, teams relitigate settled
questions, onboard slowly, and lose the context needed to change a decision safely.

The original version of this ADR proposed its own templates (`# [Number]. [Title]`, a status line
of `[Proposed | Accepted | Deprecated | Superseded]`, mandatory "Implementation" and "Mitigation"
sections) that differ from the template this repository actually uses. This revision makes this
ADR agree with `refined/CONVENTIONS.md`.

## Decision

We record significant technical decisions as **Architecture Decision Records (ADRs)**: short,
version-controlled Markdown files using the repository template. Larger designs use RFCs and
operational procedures use runbooks.

### Document types

| Type | Purpose | Location |
|---|---|---|
| ADR | One decision, its context and consequences | `docs/adr/<category>/NNN-slug.md` (this repository for cross-team decisions) |
| RFC / design doc | Design of a feature or system before building it; may produce several ADRs | `docs/rfc/NNN-slug.md` |
| Runbook | Operational steps (deploy, incident response, migrations) | `docs/runbooks/` |
| System flow | Step-by-step behavior of a use case before coding ([ADR backend-007](007-system-flow.md)) | Next to the feature code |

### When an ADR is required

| Impact | Examples | ADR | Review |
|---|---|---|---|
| High: multiple teams, hard to reverse | Database choice, inter-service communication, security frameworks | Required | Architecture review (tech leads) |
| Medium: one team, moderate reversal cost | Library selection, code organization, testing strategy | Required | Team lead + one senior engineer |
| Low: team-internal, easy to reverse | Formatting rules, local tooling | Not required | Normal code review |

### Template

All ADRs use this structure and order (identical to `refined/CONVENTIONS.md`):

```markdown
# ADR <category>-NNN: <Title in Title Case>

- **Status:** Accepted
- **Date:** YYYY-MM-DD
- **Supersedes / Related:** <links or "—">

## Context
Problem, forces, constraints. Short and specific.

## Decision
What we do. Lead with a one-paragraph summary, then the rules (MUST / SHOULD / MAY),
then concise examples.

## Consequences
### Positive
### Negative / Trade-offs

## Alternatives Considered   (optional but preferred)
## References                (optional)
```

Rules:

- **Naming:** `NNN-kebab-case-slug.md`, zero-padded, numbers never reused; slugs are lowercase
  and spell-checked.
- **Status vocabulary:** `Accepted` or `Superseded by ADR <category>-NNN`. Proposals are
  discussed in the pull request; an ADR is merged only once accepted, so drafts and placeholder
  text never land on the main branch.
- **Immutability:** an accepted ADR's decision is not rewritten. To change it, write a new ADR
  that links to the old one and set the old one's status to
  `Superseded by ADR <category>-NNN`. Typo fixes and link updates are allowed.
- **Content:** every ADR has Context, Decision and Consequences; implementation guidance and code
  live inside Decision as concise examples, not full implementations.
- **Cross-references** are relative links to existing files.
- **Diagrams** are text-based (Mermaid, PlantUML, D2) and committed next to the ADR, not binary
  images.
- **Co-location:** team-specific ADRs live in the service repository so they evolve with the code;
  cross-team ADRs live in this repository.

### Tooling and process

- A script scaffolds new ADRs from the template with the next free number:

  ```bash
  #!/usr/bin/env bash
  # scripts/new-adr.sh <category> "<Title>"
  set -euo pipefail
  dir="docs/adr/$1"; title="$2"
  mkdir -p "$dir"
  last=$(ls "$dir" | grep -Eo '^[0-9]{3}' | sort -n | tail -1 || true)
  num=$(printf "%03d" $((10#${last:-0} + 1)))
  slug=$(echo "$title" | tr '[:upper:]' '[:lower:]' | sed -E 's/[^a-z0-9]+/-/g; s/^-|-$//g')
  file="$dir/$num-$slug.md"
  sed -e "s/<category>/$1/; s/NNN/$num/; s/<Title in Title Case>/$title/; s/YYYY-MM-DD/$(date +%F)/" \
      docs/adr/TEMPLATE.md > "$file"
  echo "$file"
  ```

- CI validates every changed ADR: title line format, presence of Status/Date bullets and of the
  `## Context`, `## Decision`, `## Consequences` headings, allowed status values, no `TODO`
  or template placeholders, and no broken relative links (`markdown-link-check`). Mermaid files
  are rendered to catch syntax errors.
- The pull request template asks authors to classify the change's impact and tick "ADR added or
  updated" for medium/high impact changes.
- Each ADR directory has a `README.md` index (number, title, status) so decisions are
  discoverable; it is regenerated by script, not edited by hand.
- Code comments MAY reference an ADR (`// See ADR backend-004`) where a non-obvious rule is
  applied.
- Active ADRs are reviewed quarterly; outdated ones are superseded rather than silently edited.

## Consequences

### Positive

- Decisions and their reasoning survive team changes and rewrites.
- Faster onboarding and fewer repeated debates; changing a decision starts from its recorded
  context.
- One template across the repository makes ADRs easy to scan and to validate automatically.

### Negative / Trade-offs

- Writing and reviewing ADRs takes time; we limit the requirement to medium/high impact changes.
- Superseding instead of editing means more files; the index keeps them navigable.
- Process only works if reviewers ask for ADRs; leads model the behavior.

## Alternatives Considered

- **Wiki pages (e.g. Confluence)**: not versioned with code, drift silently, hard to review.
- **Code comments only**: lose the "why" and the rejected alternatives.
- **Heavyweight templates with many mandatory sections**: increased friction and produced
  boilerplate; the short template above captures what we need.

## References

- [Michael Nygard: Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [adr.github.io](https://adr.github.io/)
