# ADR database-009: Database Design Records (DDR)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-002](../database/002-migration-files.md), [ADR database-006](../database/006-migration.md), [ADR database-010](../database/010-state-machine.md)

## Context

A schema outlives the code that first used it. Years later, developers find tables, constraints,
triggers and denormalized columns with no record of why they exist. This leads to business rules
scattered across the app and the database, services implementing the same logic differently,
indexes nobody dares drop, missing constraints, and knowledge lost when people leave.

General ADRs record architectural choices. They do not describe *a specific schema*: its tables,
invariants, indexes and expected query patterns. The original ADR also proposed a custom
`schema_changes` table to track DDL history. That duplicates the migration tool's version table and
the migration files ([ADR database-006](../database/006-migration.md)), so we drop it.

## Decision

Every significant database feature (a new aggregate, a new set of related tables, a non-trivial
constraint/trigger design, a partitioning or denormalization decision) gets a **Database Design
Record (DDR)**: a short Markdown document kept in the owning service's repository next to its
migrations, reviewed in the same pull request as the first migration that implements it.

Rules:

- DDRs live in `db/ddr/NNN-kebab-case-title.md` (sequence per service, like ADRs). The title line is
  `# DDR-NNN: Title`.
- A DDR **MUST** contain the sections of the template below. Status is one of `Accepted` or
  `Superseded by DDR-NNN`; drafts live in the pull request, not in `main`.
- A DDR documents **intent and invariants**; the migration files remain the source of truth for the
  exact DDL. Include the key DDL excerpts, not a full dump.
- Each migration implementing a DDR references it in its header comment
  (`-- DDR-007: order management`), and the DDR lists its migration files. No extra tracking tables.
- Business rules enforced in the database (constraints, triggers) **MUST** be listed with the
  reason they live in the database rather than the application.
- When the schema changes materially, update the DDR in the same pull request, or supersede it.
- Small changes (adding a nullable column, an index for a new query) do not need a DDR; the
  migration's comment is enough.
- CI checks only structure (required headings present). It does not scan for "dangerous SQL";
  migration safety is covered by linting ([ADR database-003](../database/003-migrating-sql.md)).

### Template

```markdown
# DDR-NNN: <Title>

- **Status:** Accepted
- **Date:** YYYY-MM-DD
- **Migrations:** 20261206101500_create_orders_table.up.sql, ...
- **Related:** DDR-..., ADR ...

## Context
Business requirement, data volume and growth, access patterns, constraints.

## Options Considered
For each option: description, pros, cons, performance implications.

## Decision
The chosen design and why.

## Schema
Key DDL excerpts (tables, types, constraints). Migrations hold the full DDL.

## Invariants and Business Rules
Each rule, and whether it is enforced in the database or the application, and why.

## Indexes and Query Patterns
The main queries, the index serving each, expected cardinalities.

## Lifecycle and Retention
State transitions, archival, partitioning, deletion/PII rules.

## Consequences
Positive, negative, follow-ups.
```

### Example (abridged): DDR-003 Order Management

```markdown
# DDR-003: Order Management

- **Status:** Accepted
- **Date:** 2026-12-06
- **Migrations:** 20261206101500_create_orders_table.up.sql, 20261206101600_create_order_items_table.up.sql
- **Related:** ADR database-010 (state machine), ADR database-007 (optimistic locking)

## Context
Orders with multiple items, several payment attempts and a fulfillment lifecycle; ~50k orders/day,
reads dominated by "orders of a customer, newest first".

## Options Considered
- A. Single denormalized orders table: simple reads, but duplicated item data and weak integrity.
- B. Normalized orders / order_items / order_payments: integrity via FKs, flexible; needs joins.
- C. B plus JSONB for variable product attributes: flexible, but weaker typing on those fields.

## Decision
B, with item name/SKU/price copied into order_items so historical orders do not change when the
catalog does.

## Schema
CREATE TYPE order_status AS ENUM ('pending','processing','shipped','delivered','cancelled','refunded');

CREATE TABLE orders (
    id             bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id    bigint NOT NULL REFERENCES customers (id),
    status         order_status NOT NULL DEFAULT 'pending',
    subtotal_cents bigint NOT NULL CHECK (subtotal_cents >= 0),
    tax_cents      bigint NOT NULL DEFAULT 0 CHECK (tax_cents >= 0),
    total_cents    bigint NOT NULL,
    currency       char(3) NOT NULL,
    version        bigint NOT NULL DEFAULT 1,
    created_at     timestamptz NOT NULL DEFAULT now(),
    updated_at     timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT orders_total_matches CHECK (total_cents = subtotal_cents + tax_cents)
);

## Invariants and Business Rules
- Total equals subtotal + tax: database CHECK (cheap, must hold for every writer).
- Allowed status transitions: application state machine + conditional UPDATE (ADR database-010).
- Quantity > 0 and line_total = unit_price * quantity: database CHECK on order_items.

## Indexes and Query Patterns
- Customer order list: (customer_id, created_at DESC, id DESC), keyset pagination.
- Ops dashboard by status: partial index on (status, created_at) WHERE status IN ('pending','processing').
```

## Consequences

### Positive

- Schema intent, invariants and index rationale are preserved and reviewable.
- New team members can understand a domain's data model without reverse-engineering migrations.
- Alternatives are evaluated explicitly before an expensive-to-change schema ships.

### Negative / Trade-offs

- Writing and maintaining DDRs takes time; stale DDRs mislead, so updates are part of review.
- Two artifacts (DDR + migrations) must stay consistent; migrations win on conflicts.

## Alternatives Considered

- **Comments in migrations only** — too fragmented to explain a whole model.
- **Generated ER diagrams** — show structure, not intent; may be attached to a DDR.
- **A `schema_changes` tracking table and DDR management tool** (original proposal) — rejected as a
  duplicate of the migration history.
