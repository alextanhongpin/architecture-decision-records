# ADR node-006: Database Migrations in Node Projects

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR database-006](../database/006-migration.md) (canonical), [ADR database-002](../database/002-migration-files.md), [ADR docker-004](../docker/004-version-tag.md)

## Context

Node services need versioned schema migrations. The original version of this ADR used
`db-migrate` with a JavaScript wrapper per SQL file, dash-separated file names, credentials in
an `.env` file and `rollback` (down) as a routine command. That conflicts with our canonical
migration rules ([ADR database-006](../database/006-migration.md)): plain SQL, versioned,
forward-only in production, one logical change per file, named
`YYYYMMDDHHMMSS_description.up.sql`, and run as a separate pipeline step before deploy.

## Decision

Node projects write **plain SQL migrations** in the canonical format and run them with the
language-agnostic **golang-migrate CLI** (the same tool and file layout as our other
services), wrapped in Makefile targets for local use.

Rules:

- Migrations live in `migrations/` as `YYYYMMDDHHMMSS_description.up.sql` (and an optional
  `.down.sql` for local development only).
- One logical change per file; breaking changes follow expand/contract.
- Production is forward-only: fixes are new migrations, never `down`.
- Migrations run as a dedicated CI/CD step (a job using a pinned `migrate/migrate` image)
  before the new application version is deployed, never on application start.
- The connection string comes from the `DATABASE_URL` environment variable; credentials are
  never committed. A local `.env` is git-ignored.

Makefile (`Makefile.db.mk`, included from the main `Makefile` with `include Makefile.db.mk`):

```makefile
MIGRATE_IMAGE := migrate/migrate:v4.17.1
migrate = docker run --rm --network host -v $(PWD)/migrations:/migrations \
	$(MIGRATE_IMAGE) -path /migrations -database "$(DATABASE_URL)"

migration: ## make migration name=create_table_users
	docker run --rm -v $(PWD)/migrations:/migrations $(MIGRATE_IMAGE) \
		create -ext sql -dir /migrations -format 20060102150405 $(name)

migrate:
	$(migrate) up

rollback: ## local development only
	$(migrate) down 1
```

Usage:

```bash
make migration name=create_table_users   # creates 20261206120000_create_table_users.up.sql
make migrate
make rollback                            # local only
```

## Consequences

### Positive

- One migration format and tool across Node, Go and other services.
- Plain SQL is reviewable and portable; no JavaScript wrappers.
- Migrations are decoupled from application startup and deploys.

### Negative / Trade-offs

- Requires Docker (or the `migrate` binary) locally instead of an npm package.
- Data migrations that need application logic must be written as separate scripts/jobs.

## Alternatives Considered

- **db-migrate (original choice):** npm-native, but generates JS wrappers and non-canonical
  file names, and encourages down migrations.
- **ORM migrations (Prisma, TypeORM, Knex):** convenient, but tie the schema to one ORM and
  often run on startup.
