# ADR database-002: Migration File Naming and Layout

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-006](../database/006-migration.md) (owner of the migration decision), [ADR database-003](../database/003-migrating-sql.md), [ADR database-004](../database/004-dockertest.md)

## Context

Schema changes must be versioned, reviewed and applied identically in every environment. Our
original migration ADRs disagreed on the tool (dbmate vs. embedded Go migrations), the file format
(single file with `-- migrate:up` sections vs. separate up/down files) and on whether down
migrations exist. This ADR fixes **what a migration file looks like and where it lives**. How the
SQL inside must be written is [ADR database-003](../database/003-migrating-sql.md); how and when
migrations run is [ADR database-006](../database/006-migration.md).

## Decision

Migrations are plain SQL files managed with **golang-migrate** (`migrate` CLI and
`github.com/golang-migrate/migrate/v4`), named with a UTC timestamp version, one logical change per
file, forward-only in production.

Rules:

- Files **MUST** live in `db/migrations/` of the service that owns the schema.
- File names **MUST** be `YYYYMMDDHHMMSS_description.up.sql`, with `description` in `snake_case`
  starting with a verb: `20261206101500_create_users_table.up.sql`.
- Create files with the CLI so the version format is consistent:
  `migrate create -ext sql -dir db/migrations -format 20060102150405 create_users_table`.
- Each file **MUST** contain one logical change (one table, one index, one backfill step). Statements
  that cannot run inside a transaction (e.g. `CREATE INDEX CONCURRENTLY`) **MUST** be alone in their
  file.
- Migrations are **forward-only in production**. A `.down.sql` file **MAY** exist to make local
  iteration easier, but it is never run against shared environments; undoing a change is a new
  forward migration.
- A merged migration file **MUST NOT** be edited or renamed. Fix mistakes with a new migration.
- golang-migrate tracks only the latest applied version, so a file whose version is older than one
  already on `main` would be silently skipped. CI **MUST** fail if a branch adds a migration with a
  version lower than the newest on `main`; regenerate the timestamp when rebasing.
- Plain SQL only: no Go-coded migrations, no ORM auto-migration.
- Reference data required by the application (roles, enum lookup rows) is inserted by migrations.
  Development and test fixtures **MUST NOT** be migrations; they live in `db/seeds/`.
- After applying migrations locally, regenerate `db/schema.sql`
  (`pg_dump --schema-only --no-owner --no-privileges`) and commit it. CI applies all migrations to
  an empty database and fails if the dump differs, which catches drift and makes schema review easy.
- Each file starts with a short comment stating intent and, for multi-step changes, which
  expand/contract phase it belongs to ([ADR database-003](../database/003-migrating-sql.md)).

### Layout

```
db/
├── migrations/
│   ├── 20261201090000_create_users_table.up.sql
│   ├── 20261201090000_create_users_table.down.sql   # optional, local only
│   ├── 20261202110000_add_users_created_at_idx.up.sql
│   └── 20261203140000_create_orders_table.up.sql
├── schema.sql          # generated, committed
└── seeds/
    ├── development.sql
    └── test.sql
```

### Example

```sql
-- 20261201090000_create_users_table.up.sql
-- Creates the users table.
CREATE TABLE users (
    id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    email         text NOT NULL,
    username      text NOT NULL,
    password_hash text NOT NULL,
    is_active     boolean NOT NULL DEFAULT true,
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT users_email_key UNIQUE (email),
    CONSTRAINT users_username_key UNIQUE (username),
    CONSTRAINT users_email_length CHECK (char_length(email) <= 254),
    CONSTRAINT users_username_length CHECK (char_length(username) BETWEEN 3 AND 50)
);
```

```sql
-- 20261202110000_add_users_created_at_idx.up.sql
-- Runs outside a transaction; must be the only statement in this file.
CREATE INDEX CONCURRENTLY IF NOT EXISTS users_created_at_idx ON users (created_at);
```

### CI checks

```yaml
# .github/workflows/migrations.yml (excerpt)
- name: Apply migrations to empty database
  run: migrate -path db/migrations -database "$DATABASE_URL" up
- name: Verify schema dump is current
  run: |
    pg_dump --schema-only --no-owner --no-privileges "$DATABASE_URL" > /tmp/schema.sql
    diff -u db/schema.sql /tmp/schema.sql
- name: Lint migrations
  run: squawk db/migrations/*.up.sql
```

## Consequences

### Positive

- One unambiguous file format across services; the same files run in tests, CI and production.
- Timestamps avoid merge conflicts on sequence numbers; the CI ordering check prevents skipped files.
- `schema.sql` gives reviewers the resulting schema without replaying history.

### Negative / Trade-offs

- Forward-only means mistakes are corrected with new migrations, so history grows.
- Developers must regenerate timestamps when rebasing over newer migrations.
- golang-migrate's single-version tracking requires the extra CI ordering guard.

## Alternatives Considered

- **dbmate** (single file with `-- migrate:up/down`) — fine tool, but its naming differs from our
  canonical `.up.sql` convention; standardizing on one tool avoids two formats.
- **Sequential numbers (`000001_...`)** — frequent conflicts between parallel branches.
- **ORM auto-migration / Atlas declarative diffing** — hides the executed SQL; Atlas diff output
  MAY be used to *draft* a migration, which is then committed as a plain SQL file.
