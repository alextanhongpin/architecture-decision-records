# Refined Architecture Decision Records

This folder holds the reviewed, de-duplicated and **Accepted** versions of every ADR in this
repository. Treat the files here as the source of truth. The original folders are kept unchanged
for history.

- **[CONVENTIONS.md](CONVENTIONS.md)** covers the template, naming, status vocabulary and the
  table of **canonical cross-cutting decisions** that every ADR agrees with.
- Each category folder has its own `README.md` index.

## Categories

| Category | ADRs | Index |
|---|---|---|
| Architecture | 21 | [architecture/](architecture/README.md) |
| Backend | 36 | [backend/](backend/README.md) |
| Database | 24 | [database/](database/README.md) |
| Docker | 4 | [docker/](docker/README.md) |
| FinOps | 5 | [finops/](finops/README.md) |
| Frameworks | 3 | [frameworks/](frameworks/README.md) |
| Go | 88 | [golang/](golang/README.md) |
| Growth | 11 | [growth/](growth/README.md) |
| Infra | 7 | [infra/](infra/README.md) |
| Node / TypeScript | 9 | [node/](node/README.md) |
| Prompt engineering | 5 | [prompt/](prompt/README.md) |
| Python | 2 | [python/](python/README.md) |
| System design | 1 | [system-design/](system-design/README.md) |
| Team | 11 | [team/](team/README.md) |
| Testing | 11 | [test/](test/README.md) |
| **Total** | **238** | (from 250 originals) |

## What the review changed

1. **Normalized format.** Every ADR uses one template (`# ADR <category>-NNN: Title`, a Status /
   Date / Related header, then Context, Decision and Consequences). Status values like `draft`,
   `production`, `pending`, `proposed` and their bold/backtick variants are all now **Accepted**.
2. **Stubs completed.** About 70 short drafts (stubs and notes under 40 lines) are now complete ADRs that build
   on the author's notes.
3. **Bloat trimmed.** Several 1,000+ line "complete implementation" dumps are cut down to the
   decision, its rationale and the essential code. No distinct decision was dropped.
4. **Duplicates merged** (12 originals): see the mapping below.
5. **Duplicate numbers resolved:**
   - `golang/047-rate-limit` is now `golang/095`.
   - `golang/063-package` is now `golang/096`.
   - The root `062-running-python.md` is now `python/002`.
   - The identical `database/021-postgres-app-new` is merged into `database/021`.
6. **Filename typos fixed:** `vacumm`, `corelation`, `request-ate`, `perfirmance`, and a space in
   `037-use anonymous-struct`.
7. **Contradictions resolved.** Each cross-cutting topic has one owner ADR, and the others
   now defer to it (see the CONVENTIONS table):
   - **Errors:** codes are always `SCREAMING_SNAKE_CASE`. `authsvc.user/not_found`-style codes are
     gone, and namespaces sit in a separate field. Codes are unified to `VALIDATION_ERROR` (400),
     `RATE_LIMITED` (429) and `IDEMPOTENCY_KEY_MISMATCH` (422).
   - **Rate limiting:** GCRA in Redis, `429` + `Retry-After` + `RateLimit-*`, with no `X-` prefix
     and no fixed-window variant.
   - **Logging:** `slog` JSON, `snake_case` keys, `request_id` (no more `correlation_id`), and an
     error is logged once, at the boundary that handles it.
   - **Config:** a typed struct parsed from env vars and validated at startup. No global mutable
     config and no hot reload; dynamic values go through the runtime settings service
     (backend-015).
   - **Jobs and events:**
     - A single Postgres `SKIP LOCKED` queue (database-024) and transactional outbox
       (golang-022), with no dual writes.
     - Cron jobs claim a `cron_runs` slot instead of taking a Redis leader lock.
   - **Migrations:** golang-migrate, timestamped forward-only SQL, run as a separate pipeline
     step. Node uses the same rules.
   - **Locking:**
     - One Redis lock implementation (golang-009) with owner/fencing tokens, enforced at the
       resource (backend-024).
     - Advisory locks are transaction-scoped.
   - **Constructors and options:** constructors only when there are invariants or
     dependencies. An options struct is the default; functional options are only for libraries.
   - **Containers:** distroless by default, scratch for static Go, never `:latest`.
   - **Health checks:** `/livez` and `/readyz` only.
   - **Experimentation:** frequentist defaults (α 0.05, power 0.80, no peeking, SRM check), with
     growth-009 as the owner; canonical metric definitions live in growth-010.
8. **Correctness fixes in examples**, including:
   - SQL injection (backend-028)
   - XSS (backend-031)
   - lost updates on optimistic-lock retries (database-007)
   - leaked session advisory locks (database-008)
   - `FOR UPDATE SKIP LOCKED` outside a transaction (golang-022)
   - non-compiling generics
   - wrong pricing arithmetic (finops)
   - a "Bayesian" engine that actually ran a z-test (growth-009)

## Original → refined mapping

<details>
<summary>All 250 original files</summary>

| Original | Refined |
|---|---|
| `architecture/001-step-driven-development.md` |  [architecture/001-step-driven-development.md](architecture/001-step-driven-development.md) |
| `architecture/002-event-driven.md` |  [architecture/002-event-driven.md](architecture/002-event-driven.md) |
| `architecture/003-background-job.md` |  [architecture/003-background-job.md](architecture/003-background-job.md) |
| `architecture/004-streaming.md` |  [architecture/004-streaming.md](architecture/004-streaming.md) |
| `architecture/005-event-sourcing.md` |  [architecture/005-event-sourcing.md](architecture/005-event-sourcing.md) |
| `architecture/006-webhook.md` |  [architecture/006-webhook.md](architecture/006-webhook.md) |
| `architecture/007-system-flow.md` |  [architecture/007-system-flow.md](architecture/007-system-flow.md) |
| `architecture/008-domain-driven-design.md` |  [architecture/008-domain-driven-design.md](architecture/008-domain-driven-design.md) |
| `architecture/009-aggregate.md` |  [architecture/009-aggregate.md](architecture/009-aggregate.md) |
| `architecture/010-cron-job.md` |  [architecture/010-cron-job.md](architecture/010-cron-job.md) |
| `architecture/011-modular-monolith.md` |  [architecture/011-modular-monolith.md](architecture/011-modular-monolith.md) |
| `architecture/012-ab-testing.md` |  [architecture/012-ab-testing.md](architecture/012-ab-testing.md) |
| `architecture/013-diagram-as-code.md` |  [architecture/013-diagram-as-code.md](architecture/013-diagram-as-code.md) |
| `architecture/014-feature-driven-architecture.md` |  [architecture/014-feature-driven-architecture.md](architecture/014-feature-driven-architecture.md) |
| `architecture/015-storing-state.md` |  [architecture/015-storing-state.md](architecture/015-storing-state.md) |
| `architecture/016-pageviews.md` |  [architecture/016-pageviews.md](architecture/016-pageviews.md) |
| `architecture/017-error-rate.md` |  [architecture/017-error-rate.md](architecture/017-error-rate.md) |
| `architecture/018-metapatterns.md` |  [architecture/018-metapatterns.md](architecture/018-metapatterns.md) |
| `architecture/019-reusable-architecture.md` |  [architecture/019-reusable-architecture.md](architecture/019-reusable-architecture.md) |
| `architecture/020-agents.md` |  [architecture/020-agents.md](architecture/020-agents.md) |
| `architecture/021-naming.md` |  [architecture/021-naming.md](architecture/021-naming.md) |
| `backend/001-use-camel-case-for-rest-response.md` |  [backend/001-use-camel-case-for-rest-response.md](backend/001-use-camel-case-for-rest-response.md) |
| `backend/002-use-corelation-id.md` | renamed → [backend/002-correlation-id.md](backend/002-correlation-id.md) |
| `backend/003-maps-naming-convention.md` |  [backend/003-maps-naming-convention.md](backend/003-maps-naming-convention.md) |
| `backend/004-use-rate-limiting.md` |  [backend/004-use-rate-limiting.md](backend/004-use-rate-limiting.md) |
| `backend/005-use-healthcheck.md` |  [backend/005-use-healthcheck.md](backend/005-use-healthcheck.md) |
| `backend/006-document-decision.md` |  [backend/006-document-decision.md](backend/006-document-decision.md) |
| `backend/007-system-flow.md` |  [backend/007-system-flow.md](backend/007-system-flow.md) |
| `backend/008-use-circuit-breaker.md` |  [backend/008-use-circuit-breaker.md](backend/008-use-circuit-breaker.md) |
| `backend/009-resiliency.md` |  [backend/009-resiliency.md](backend/009-resiliency.md) |
| `backend/010-config.md` |  [backend/010-config.md](backend/010-config.md) |
| `backend/011-structure.md` |  [backend/011-structure.md](backend/011-structure.md) |
| `backend/012-use-metrics.md` |  [backend/012-use-metrics.md](backend/012-use-metrics.md) |
| `backend/013-logging.md` |  [backend/013-logging.md](backend/013-logging.md) |
| `backend/014-autoswitch.md` |  [backend/014-autoswitch.md](backend/014-autoswitch.md) |
| `backend/015-global-config.md` |  [backend/015-global-config.md](backend/015-global-config.md) |
| `backend/016-versioned-config.md` |  [backend/016-versioned-config.md](backend/016-versioned-config.md) |
| `backend/017-presign-put-vs-post.md` |  [backend/017-presign-put-vs-post.md](backend/017-presign-put-vs-post.md) |
| `backend/018-cache.md` |  [backend/018-cache.md](backend/018-cache.md) |
| `backend/019-request-ate.md` | renamed → [backend/019-request-rate.md](backend/019-request-rate.md) |
| `backend/020-business-logic.md` |  [backend/020-business-logic.md](backend/020-business-logic.md) |
| `backend/021-validator.md` |  [backend/021-validator.md](backend/021-validator.md) |
| `backend/022-thundering-herd.md` |  [backend/022-thundering-herd.md](backend/022-thundering-herd.md) |
| `backend/023-metastability.md` |  [backend/023-metastability.md](backend/023-metastability.md) |
| `backend/024-fencing.md` |  [backend/024-fencing.md](backend/024-fencing.md) |
| `backend/025-json-response.md` |  [backend/025-json-response.md](backend/025-json-response.md) |
| `backend/026-red-monitoring.md` |  [backend/026-red-monitoring.md](backend/026-red-monitoring.md) |
| `backend/027-checklist.md` |  [backend/027-checklist.md](backend/027-checklist.md) |
| `backend/028-url-query.md` |  [backend/028-url-query.md](backend/028-url-query.md) |
| `backend/029-background-job.md` |  [backend/029-background-job.md](backend/029-background-job.md) |
| `backend/030-notification-system.md` |  [backend/030-notification-system.md](backend/030-notification-system.md) |
| `backend/031-json-ui.md` |  [backend/031-json-ui.md](backend/031-json-ui.md) |
| `backend/032-nested-router.md` |  [backend/032-nested-router.md](backend/032-nested-router.md) |
| `backend/033-webhook-design.md` |  [backend/033-webhook-design.md](backend/033-webhook-design.md) |
| `backend/034-auth-token.md` |  [backend/034-auth-token.md](backend/034-auth-token.md) |
| `backend/035-redis-naming.md` |  [backend/035-redis-naming.md](backend/035-redis-naming.md) |
| `backend/036-external-config.md` |  [backend/036-external-config.md](backend/036-external-config.md) |
| `database/001-database-orm.md` |  [database/001-database-orm.md](database/001-database-orm.md) |
| `database/002-migration-files.md` |  [database/002-migration-files.md](database/002-migration-files.md) |
| `database/003-migrating-sql.md` |  [database/003-migrating-sql.md](database/003-migrating-sql.md) |
| `database/004-dockertest.md` |  [database/004-dockertest.md](database/004-dockertest.md) |
| `database/005-limit-text-length.md` |  [database/005-limit-text-length.md](database/005-limit-text-length.md) |
| `database/006-migration.md` |  [database/006-migration.md](database/006-migration.md) |
| `database/007-optimistic-locking.md` |  [database/007-optimistic-locking.md](database/007-optimistic-locking.md) |
| `database/008-pessimistic-locking.md` |  [database/008-pessimistic-locking.md](database/008-pessimistic-locking.md) |
| `database/009-database-design-record.md` |  [database/009-database-design-record.md](database/009-database-design-record.md) |
| `database/010-state-machine.md` |  [database/010-state-machine.md](database/010-state-machine.md) |
| `database/011-idempotency.md` |  [database/011-idempotency.md](database/011-idempotency.md) |
| `database/012-redis-convention.md` |  [database/012-redis-convention.md](database/012-redis-convention.md) |
| `database/013-logging.md` |  [database/013-logging.md](database/013-logging.md) |
| `database/014-version.md` |  [database/014-version.md](database/014-version.md) |
| `database/015-debug-redis-memory.md` |  [database/015-debug-redis-memory.md](database/015-debug-redis-memory.md) |
| `database/016-user-preferences.md` |  [database/016-user-preferences.md](database/016-user-preferences.md) |
| `database/017-deferred-computation.md` |  [database/017-deferred-computation.md](database/017-deferred-computation.md) |
| `database/018-rate-limit.md` |  [database/018-rate-limit.md](database/018-rate-limit.md) |
| `database/019-update.md` |  [database/019-update.md](database/019-update.md) |
| `database/020-storage.md` |  [database/020-storage.md](database/020-storage.md) |
| `database/021-postgres-app-new.md` | merged into [database/021-postgres-app.md](database/021-postgres-app.md) |
| `database/021-postgres-app.md` |  [database/021-postgres-app.md](database/021-postgres-app.md) |
| `database/022-independent-schema.md` |  [database/022-independent-schema.md](database/022-independent-schema.md) |
| `database/023-processing-outbox.md` |  [database/023-processing-outbox.md](database/023-processing-outbox.md) |
| `database/024-postgres-job-queue.md` |  [database/024-postgres-job-queue.md](database/024-postgres-job-queue.md) |
| `database/025-postgres-queue.md` | merged into [database/024-postgres-job-queue.md](database/024-postgres-job-queue.md) |
| `docker/001-use-exec-syntax.md` |  [docker/001-use-exec-syntax.md](docker/001-use-exec-syntax.md) |
| `docker/002-use-scratch-vs-alpine.md` |  [docker/002-use-scratch-vs-alpine.md](docker/002-use-scratch-vs-alpine.md) |
| `docker/003-use-distroless.md` |  [docker/003-use-distroless.md](docker/003-use-distroless.md) |
| `docker/004-version-tag.md` |  [docker/004-version-tag.md](docker/004-version-tag.md) |
| `finops/001-rationality.md` |  [finops/001-rationality.md](finops/001-rationality.md) |
| `finops/002-llm-cost-measurement.md` |  [finops/002-llm-cost-measurement.md](finops/002-llm-cost-measurement.md) |
| `finops/003-storage-cost-optimization.md` |  [finops/003-storage-cost-optimization.md](finops/003-storage-cost-optimization.md) |
| `finops/004-infrastructure-rightsizing.md` |  [finops/004-infrastructure-rightsizing.md](finops/004-infrastructure-rightsizing.md) |
| `finops/005-multicloud-cost-management.md` |  [finops/005-multicloud-cost-management.md](finops/005-multicloud-cost-management.md) |
| `frameworks/001-quadrant.md` |  [frameworks/001-quadrant.md](frameworks/001-quadrant.md) |
| `frameworks/002-package.md` |  [frameworks/002-package.md](frameworks/002-package.md) |
| `frameworks/003-quality.md` |  [frameworks/003-quality.md](frameworks/003-quality.md) |
| `golang/001-use-centralized-errors.md` | merged into [golang/018-errors-management.md](golang/018-errors-management.md) |
| `golang/002-use-data-types.md` | renamed → [golang/002-data-types-and-package-organization.md](golang/002-data-types-and-package-organization.md) |
| `golang/003-use-factory.md` | renamed → [golang/003-constructors-and-factories.md](golang/003-constructors-and-factories.md) |
| `golang/004-use-global-log.md` | renamed → [golang/004-logger-management.md](golang/004-logger-management.md) |
| `golang/005-use-graceful-shutdown.md` | renamed → [golang/005-graceful-shutdown.md](golang/005-graceful-shutdown.md) |
| `golang/006-use-repository.md` | renamed → [golang/006-repository-pattern.md](golang/006-repository-pattern.md) |
| `golang/007-use-timeout.md` | renamed → [golang/007-timeouts.md](golang/007-timeouts.md) |
| `golang/008-use-unit-of-work.md` | renamed → [golang/008-unit-of-work.md](golang/008-unit-of-work.md) |
| `golang/009-use-distributed-lock.md` | renamed → [golang/009-distributed-lock.md](golang/009-distributed-lock.md) |
| `golang/010-use-domain.md` | renamed → [golang/010-domain-layer.md](golang/010-domain-layer.md) |
| `golang/011-use-pseudo-code.md` | renamed → [golang/011-pseudo-code-use-cases.md](golang/011-pseudo-code-use-cases.md) |
| `golang/012-use-constant.md` | renamed → [golang/012-constants-and-enums.md](golang/012-constants-and-enums.md) |
| `golang/013-state-machine.md` |  [golang/013-state-machine.md](golang/013-state-machine.md) |
| `golang/014-http-snapshot-testing.md` |  [golang/014-http-snapshot-testing.md](golang/014-http-snapshot-testing.md) |
| `golang/015-better-api.md` | renamed → [golang/015-external-api-clients.md](golang/015-external-api-clients.md) |
| `golang/016-saga.md` |  [golang/016-saga.md](golang/016-saga.md) |
| `golang/017-use-locking.md` | renamed → [golang/017-locking-strategy.md](golang/017-locking-strategy.md) |
| `golang/018-errors-management.md` |  [golang/018-errors-management.md](golang/018-errors-management.md) |
| `golang/019-grpctest-and-grpcdump.md` | renamed → [golang/019-grpc-integration-testing.md](golang/019-grpc-integration-testing.md) |
| `golang/020-idempotency.md` |  [golang/020-idempotency.md](golang/020-idempotency.md) |
| `golang/021-status.md` | renamed → [golang/021-derived-status.md](golang/021-derived-status.md) |
| `golang/022-outbox-pattern.md` |  [golang/022-outbox-pattern.md](golang/022-outbox-pattern.md) |
| `golang/023-global-builder.md` |  [golang/023-global-builder.md](golang/023-global-builder.md) |
| `golang/024-use-concrete-dependencies.md` | renamed → [golang/024-concrete-dependencies.md](golang/024-concrete-dependencies.md) |
| `golang/025-use-circular-buffer-logs.md` | renamed → [golang/025-circular-buffer-logs.md](golang/025-circular-buffer-logs.md) |
| `golang/026-dual-types.md` |  [golang/026-dual-types.md](golang/026-dual-types.md) |
| `golang/027-retry-mechanism.md` |  [golang/027-retry-mechanism.md](golang/027-retry-mechanism.md) |
| `golang/028-vacumm.md` | renamed → [golang/028-adaptive-vacuum.md](golang/028-adaptive-vacuum.md) |
| `golang/029-ttl.md` |  [golang/029-ttl.md](golang/029-ttl.md) |
| `golang/030-events-library.md` |  [golang/030-events-library.md](golang/030-events-library.md) |
| `golang/031-dataloader.md` |  [golang/031-dataloader.md](golang/031-dataloader.md) |
| `golang/032-use-expvars.md` | renamed → [golang/032-expvars.md](golang/032-expvars.md) |
| `golang/033-custom-type.md` | renamed → [golang/033-custom-types.md](golang/033-custom-types.md) |
| `golang/034-handler-interface.md` |  [golang/034-handler-interface.md](golang/034-handler-interface.md) |
| `golang/035-constructor.md` |  [golang/035-constructor.md](golang/035-constructor.md) |
| `golang/036-batch-idempotency.md` |  [golang/036-batch-idempotency.md](golang/036-batch-idempotency.md) |
| `golang/037-use anonymous-struct.md` | renamed → [golang/037-anonymous-struct.md](golang/037-anonymous-struct.md) |
| `golang/038-use-strict-layering.md` |  [golang/038-use-strict-layering.md](golang/038-use-strict-layering.md) |
| `golang/039-httpreplay.md` |  [golang/039-httpreplay.md](golang/039-httpreplay.md) |
| `golang/040-mapper-layer.md` |  [golang/040-mapper-layer.md](golang/040-mapper-layer.md) |
| `golang/041-simulate.md` |  [golang/041-simulate.md](golang/041-simulate.md) |
| `golang/042-cache-patterns.md` |  [golang/042-cache-patterns.md](golang/042-cache-patterns.md) |
| `golang/043-variable-unit.md` |  [golang/043-variable-unit.md](golang/043-variable-unit.md) |
| `golang/044-local-vs-remote-state.md` |  [golang/044-local-vs-remote-state.md](golang/044-local-vs-remote-state.md) |
| `golang/045-batching.md` |  [golang/045-batching.md](golang/045-batching.md) |
| `golang/046-distributed-store.md` |  [golang/046-distributed-store.md](golang/046-distributed-store.md) |
| `golang/047-long-running-task-healthcheck.md` |  [golang/047-long-running-task-healthcheck.md](golang/047-long-running-task-healthcheck.md) |
| `golang/047-rate-limit.md` | renamed → [golang/095-rate-limit.md](golang/095-rate-limit.md) |
| `golang/048-logging-errors.md` |  [golang/048-logging-errors.md](golang/048-logging-errors.md) |
| `golang/049-semaphore-bulkhead.md` |  [golang/049-semaphore-bulkhead.md](golang/049-semaphore-bulkhead.md) |
| `golang/050-singleflight.md` |  [golang/050-singleflight.md](golang/050-singleflight.md) |
| `golang/051-dry-run.md` |  [golang/051-dry-run.md](golang/051-dry-run.md) |
| `golang/052-testing-private.md` |  [golang/052-testing-private.md](golang/052-testing-private.md) |
| `golang/053-load-balancer.md` |  [golang/053-load-balancer.md](golang/053-load-balancer.md) |
| `golang/054-llm.md` |  [golang/054-llm.md](golang/054-llm.md) |
| `golang/055-factories-vs-fixtures.md` |  [golang/055-factories-vs-fixtures.md](golang/055-factories-vs-fixtures.md) |
| `golang/056-mapper.md` | merged into [golang/040-mapper-layer.md](golang/040-mapper-layer.md) |
| `golang/057-struct-tag-parsing.md` |  [golang/057-struct-tag-parsing.md](golang/057-struct-tag-parsing.md) |
| `golang/058-multi-dump.md` |  [golang/058-multi-dump.md](golang/058-multi-dump.md) |
| `golang/059-flow.md` |  [golang/059-flow.md](golang/059-flow.md) |
| `golang/060-context.md` |  [golang/060-context.md](golang/060-context.md) |
| `golang/061-fallback-pattern.md` |  [golang/061-fallback-pattern.md](golang/061-fallback-pattern.md) |
| `golang/062-zero-downtime.md` |  [golang/062-zero-downtime.md](golang/062-zero-downtime.md) |
| `golang/063-functional-option.md` |  [golang/063-functional-option.md](golang/063-functional-option.md) |
| `golang/063-package.md` | renamed → [golang/096-package.md](golang/096-package.md) |
| `golang/064-wrapping-errors.md` |  [golang/064-wrapping-errors.md](golang/064-wrapping-errors.md) |
| `golang/065-distributed-vs-local-state.md` | merged into [golang/044-local-vs-remote-state.md](golang/044-local-vs-remote-state.md) |
| `golang/066-validation-errors.md` |  [golang/066-validation-errors.md](golang/066-validation-errors.md) |
| `golang/067-test-main.md` |  [golang/067-test-main.md](golang/067-test-main.md) |
| `golang/068-pipeline.md` |  [golang/068-pipeline.md](golang/068-pipeline.md) |
| `golang/069-dataloader-external-cache.md` |  [golang/069-dataloader-external-cache.md](golang/069-dataloader-external-cache.md) |
| `golang/070-background.md` |  [golang/070-background.md](golang/070-background.md) |
| `golang/071-errors-passing-data.md` |  [golang/071-errors-passing-data.md](golang/071-errors-passing-data.md) |
| `golang/072-dependency-injection.md` |  [golang/072-dependency-injection.md](golang/072-dependency-injection.md) |
| `golang/073-generic-handler.md` |  [golang/073-generic-handler.md](golang/073-generic-handler.md) |
| `golang/074-generic-registry.md` |  [golang/074-generic-registry.md](golang/074-generic-registry.md) |
| `golang/075-monad.md` |  [golang/075-monad.md](golang/075-monad.md) |
| `golang/076-public-fields.md` |  [golang/076-public-fields.md](golang/076-public-fields.md) |
| `golang/077-clean-handler.md` |  [golang/077-clean-handler.md](golang/077-clean-handler.md) |
| `golang/078-error-tags.md` |  [golang/078-error-tags.md](golang/078-error-tags.md) |
| `golang/079-jwt-middleware.md` |  [golang/079-jwt-middleware.md](golang/079-jwt-middleware.md) |
| `golang/080-error-namespace.md` |  [golang/080-error-namespace.md](golang/080-error-namespace.md) |
| `golang/081-semaphore.md` | merged into [golang/049-semaphore-bulkhead.md](golang/049-semaphore-bulkhead.md) |
| `golang/083-api-server.md` |  [golang/083-api-server.md](golang/083-api-server.md) |
| `golang/084-public-fields.md` | merged into [golang/076-public-fields.md](golang/076-public-fields.md) |
| `golang/085-container.md` |  [golang/085-container.md](golang/085-container.md) |
| `golang/086-remove-constructor.md` |  [golang/086-remove-constructor.md](golang/086-remove-constructor.md) |
| `golang/087-singleflight.md` | merged into [golang/050-singleflight.md](golang/050-singleflight.md) |
| `golang/088-working-with-forms.md` |  [golang/088-working-with-forms.md](golang/088-working-with-forms.md) |
| `golang/089-grouping.md` |  [golang/089-grouping.md](golang/089-grouping.md) |
| `golang/090-with-options.md` |  [golang/090-with-options.md](golang/090-with-options.md) |
| `golang/091-flock.md` |  [golang/091-flock.md](golang/091-flock.md) |
| `golang/092-dynamic-usecase.md` |  [golang/092-dynamic-usecase.md](golang/092-dynamic-usecase.md) |
| `golang/093-test-suite.md` |  [golang/093-test-suite.md](golang/093-test-suite.md) |
| `golang/094-forms.md` | merged into [golang/088-working-with-forms.md](golang/088-working-with-forms.md) |
| `growth/001-defining-value.md` |  [growth/001-defining-value.md](growth/001-defining-value.md) |
| `growth/002-the-funnel.md` |  [growth/002-the-funnel.md](growth/002-the-funnel.md) |
| `growth/003-segment-users.md` |  [growth/003-segment-users.md](growth/003-segment-users.md) |
| `growth/004-design-framework.md` |  [growth/004-design-framework.md](growth/004-design-framework.md) |
| `growth/005-growth.md` |  [growth/005-growth.md](growth/005-growth.md) |
| `growth/006-strategy.md` |  [growth/006-strategy.md](growth/006-strategy.md) |
| `growth/007-optimization.md` |  [growth/007-optimization.md](growth/007-optimization.md) |
| `growth/008-adoption-rate.md` |  [growth/008-adoption-rate.md](growth/008-adoption-rate.md) |
| `growth/009-ab-testing-framework.md` |  [growth/009-ab-testing-framework.md](growth/009-ab-testing-framework.md) |
| `growth/010-metrics-measurement.md` |  [growth/010-metrics-measurement.md](growth/010-metrics-measurement.md) |
| `growth/011-product-experimentation.md` |  [growth/011-product-experimentation.md](growth/011-product-experimentation.md) |
| `infra/001-logging.md` |  [infra/001-logging.md](infra/001-logging.md) |
| `infra/002-alerts.md` |  [infra/002-alerts.md](infra/002-alerts.md) |
| `infra/003-policy.md` |  [infra/003-policy.md](infra/003-policy.md) |
| `infra/004-configurationless-instrumentation.md` |  [infra/004-configurationless-instrumentation.md](infra/004-configurationless-instrumentation.md) |
| `infra/005-error-tags.md` |  [infra/005-error-tags.md](infra/005-error-tags.md) |
| `infra/006-chaos-monkey.md` |  [infra/006-chaos-monkey.md](infra/006-chaos-monkey.md) |
| `infra/007-cheap-hosting.md` |  [infra/007-cheap-hosting.md](infra/007-cheap-hosting.md) |
| `node/001-use-brand.md` |  [node/001-use-brand.md](node/001-use-brand.md) |
| `node/002-use-custom-errors.md` |  [node/002-use-custom-errors.md](node/002-use-custom-errors.md) |
| `node/003-use-eslint.md` |  [node/003-use-eslint.md](node/003-use-eslint.md) |
| `node/004-use-sort-imports.md` |  [node/004-use-sort-imports.md](node/004-use-sort-imports.md) |
| `node/005-use-zod.md` |  [node/005-use-zod.md](node/005-use-zod.md) |
| `node/006-use-migration.md` |  [node/006-use-migration.md](node/006-use-migration.md) |
| `node/007-node-path.md` |  [node/007-node-path.md](node/007-node-path.md) |
| `node/008-string-union-types.md` |  [node/008-string-union-types.md](node/008-string-union-types.md) |
| `node/009-use-short-text-and-long-text.md` |  [node/009-use-short-text-and-long-text.md](node/009-use-short-text-and-long-text.md) |
| `prompt/001-basics.md` |  [prompt/001-basics.md](prompt/001-basics.md) |
| `prompt/002-agentic.md` |  [prompt/002-agentic.md](prompt/002-agentic.md) |
| `prompt/003-specific-date.md` |  [prompt/003-specific-date.md](prompt/003-specific-date.md) |
| `prompt/004-resume-parsing.md` |  [prompt/004-resume-parsing.md](prompt/004-resume-parsing.md) |
| `prompt/005-code-review.md` |  [prompt/005-code-review.md](prompt/005-code-review.md) |
| `python/001-repository.md` |  [python/001-repository.md](python/001-repository.md) |
| `system-design/001-latency.md` |  [system-design/001-latency.md](system-design/001-latency.md) |
| `team/001-codelab.md` |  [team/001-codelab.md](team/001-codelab.md) |
| `team/002-spotify-model.md` |  [team/002-spotify-model.md](team/002-spotify-model.md) |
| `team/003-on-call.md` |  [team/003-on-call.md](team/003-on-call.md) |
| `team/004-dev-metrics.md` |  [team/004-dev-metrics.md](team/004-dev-metrics.md) |
| `team/005-git-pull-request.md` |  [team/005-git-pull-request.md](team/005-git-pull-request.md) |
| `team/006-simulation.md` |  [team/006-simulation.md](team/006-simulation.md) |
| `team/007-documentation.md` |  [team/007-documentation.md](team/007-documentation.md) |
| `team/008-onboarding.md` |  [team/008-onboarding.md](team/008-onboarding.md) |
| `team/009-noisy-alerts.md` |  [team/009-noisy-alerts.md](team/009-noisy-alerts.md) |
| `team/010-self-onboarding.md` |  [team/010-self-onboarding.md](team/010-self-onboarding.md) |
| `team/011-burnout.md` |  [team/011-burnout.md](team/011-burnout.md) |
| `test/001-use-test-snapshot.md` |  [test/001-use-test-snapshot.md](test/001-use-test-snapshot.md) |
| `test/002-test-usecase.md` |  [test/002-test-usecase.md](test/002-test-usecase.md) |
| `test/003-test-repository.md` |  [test/003-test-repository.md](test/003-test-repository.md) |
| `test/004-testing-api.md` |  [test/004-testing-api.md](test/004-testing-api.md) |
| `test/005-test-log.md` |  [test/005-test-log.md](test/005-test-log.md) |
| `test/006-test-redis.md` |  [test/006-test-redis.md](test/006-test-redis.md) |
| `test/007-test-inline.md` | merged into [test/008-test-steps.md](test/008-test-steps.md) |
| `test/008-test-steps.md` |  [test/008-test-steps.md](test/008-test-steps.md) |
| `test/009-covermode-count.md` |  [test/009-covermode-count.md](test/009-covermode-count.md) |
| `test/010-test-payload.md` |  [test/010-test-payload.md](test/010-test-payload.md) |
| `test/011-test-branching.md` | merged into [test/008-test-steps.md](test/008-test-steps.md) |
| `test/012-test-json.md` |  [test/012-test-json.md](test/012-test-json.md) |
| `test/013-improve-perfirmance.md` | renamed → [test/013-improve-performance.md](test/013-improve-performance.md) |
| `test/014-snapshot-design.md` | merged into [test/001-use-test-snapshot.md](test/001-use-test-snapshot.md) |
| `062-running-python.md` | renamed → [python/002-running-python.md](python/002-running-python.md) |

</details>
