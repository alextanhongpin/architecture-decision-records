# Frameworks and Templates

A collection of frameworks and templates for product engineering.

Do not use them for the sake of using them. Every process adds overhead and can slow
development down; the goal is to make the process seamless — as natural as breathing.

| ADR | Title | Status |
|---|---|---|
| [frameworks-001](001-quadrant.md) | Quadrant Technique for Relative Decisions | Accepted |
| [frameworks-002](002-package.md) | Shared Packages for Cross-Cutting Concerns | Accepted |
| [frameworks-003](003-quality.md) | Measuring Package Quality | Accepted |

## Template: change docs

Each team keeps an engineering **change doc** log. It records changes, and the reasons for
them, that cannot be tracked in version control at the time they are made.

Example: an API suffers heavy latency, and the root cause is a slow query caused by a
missing index on a Postgres table. Migrations normally run as a pipeline step
([ADR database-006](../database/006-migration.md)), but the fix is needed faster than the
pipeline allows. The on-call engineer creates the index manually in production
(`CREATE INDEX CONCURRENTLY ...`).

That emergency action must then be:

1. recorded in a change doc — what was run, when, by whom, why, and who was informed
   (tag the relevant people);
2. **backfilled as a normal migration** in the same day, written idempotently
   (`CREATE INDEX CONCURRENTLY IF NOT EXISTS ...`), so every environment and the schema
   history converge; the change doc links to that migration.

A change doc entry contains: date and time (UTC), author, system, action taken (exact
commands), reason, impact, follow-up (migration/PR link) and people notified.

## Planned templates

The following templates are planned and will be added as separate documents:

- onboarding steps;
- on-call runbook;
- development guide: setting up databases, Redis and other infrastructure; running the
  local server; running dependent services;
- deployment guide;
- database migration guide;
- change docs for applying scripts.
