# ADR architecture-013: Diagram as Code

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-007](007-system-flow.md), [ADR backend-007](../backend/007-system-flow.md)

## Context

Diagrams drawn in GUI tools are binary or proprietary artifacts: they cannot be reviewed in pull
requests, diffed, or searched, and they drift from the system within weeks. We want architecture
diagrams that live next to the code and change in the same pull request as the code they describe.

## Decision

We write diagrams as **Mermaid** code blocks inside Markdown (ADRs, READMEs, module docs).
GitHub/GitLab render Mermaid natively, so no build step is required to view them. **PlantUML** MAY be
used only for diagrams Mermaid cannot express well (detailed UML, deployment diagrams).

### Rules

1. **Choose the diagram by question asked:**

   | Question | Diagram |
   |---|---|
   | Who calls whom, in what order? (API, system flow, jobs) | `sequenceDiagram` |
   | What are the components and dependencies? | `flowchart`/`graph` (C4 container level) |
   | What are the decision points of a use case? | `flowchart` |
   | What are the data entities and relations? | `erDiagram` |
   | What states can an entity be in? | `stateDiagram-v2` |

2. **One idea per diagram.** Keep diagrams small (roughly ≤ 15 nodes); split by level of detail
   instead of drawing everything at once. Every diagram has a sentence of context above it.
3. **Diagrams describe what we actually build.** A diagram MUST be updated in the same PR as the
   behavior it shows; reviewers check this. Diagrams must agree with our ADRs (e.g. jobs go through
   the Postgres queue, events through the outbox).
4. **Naming:** services/modules in Title Case (`Order Service`), datastores as cylinders
   (`[(Orders DB)]`), external systems prefixed `Ext:`.
5. **Styling** is minimal and consistent: use `classDef` classes (client, service, datastore,
   external) rather than ad-hoc colors.
6. **CI validation.** A docs job renders every Mermaid block with `@mermaid-js/mermaid-cli` to catch
   syntax errors; it does not need to publish images.

### Examples

Sequence diagram (system flow):

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Auth module
    participant DB as Postgres
    C->>+API: POST /v1/auth/login
    API->>+DB: SELECT user by email
    DB-->>-API: user row
    API->>API: bcrypt compare
    API->>DB: INSERT session, UPDATE last_login_at
    API-->>-C: 200 {"data": {"token": "..."}}
```

Scheduled job (consistent with [ADR architecture-010](010-cron-job.md)):

```mermaid
sequenceDiagram
    participant S as Scheduler (any replica)
    participant DB as Postgres
    participant W as Job worker
    S->>DB: INSERT cron_runs (job, slot) ON CONFLICT DO NOTHING + enqueue job
    W->>DB: claim job FOR UPDATE SKIP LOCKED
    W->>DB: BEGIN; UPDATE rankings; INSERT outbox event; COMMIT
    W->>DB: mark job completed
```

Component overview (modular monolith, [ADR architecture-011](011-modular-monolith.md)):

```mermaid
flowchart LR
    Web[Web App] --> API
    Mobile[Mobile App] --> API
    subgraph API[API binary]
        Auth[Auth module]
        Order[Order module]
        Notify[Notification module]
    end
    Auth --> PG[(Postgres)]
    Order --> PG
    Notify --> PG
    Auth --> Redis[(Redis)]
    Notify --> ExtEmail[Ext: Email provider]
    classDef datastore fill:#fff3e0
    classDef external fill:#fce4ec
    class PG,Redis datastore
    class ExtEmail external
```

State diagram:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed: payment succeeded
    Pending --> Cancelled: payment failed / user cancelled
    Confirmed --> Shipped: dispatched
    Confirmed --> Cancelled: out of stock
    Shipped --> Delivered: received
    Delivered --> Returned: return requested
    Delivered --> [*]
    Cancelled --> [*]
    Returned --> [*]
```

CI validation:

```yaml
# .github/workflows/docs.yml
name: Validate diagrams
on:
  pull_request:
    paths: ['**/*.md']
jobs:
  mermaid:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: npm install -g @mermaid-js/mermaid-cli
      - name: Render all Mermaid blocks
        run: |
          git ls-files '*.md' | while read -r f; do
            grep -q '```mermaid' "$f" && mmdc -i "$f" -o "/tmp/$(basename "$f" .md).md"
          done
```

(`mmdc` with a Markdown input renders each Mermaid block and fails on syntax errors.)

## Consequences

### Positive

- Diagrams are versioned, reviewed and diffed with the code.
- Rendered natively where we read docs; searchable text.
- Consistent notation across teams.

### Negative / Trade-offs

- Learning Mermaid syntax; limited layout control for complex diagrams.
- Large diagrams become unreadable — must be split.
- Keeping diagrams current still requires review discipline.

### Anti-patterns

- Screenshots or binary exports committed instead of source.
- One giant diagram of the whole system.
- Diagrams without explanatory text or that contradict the ADRs.
