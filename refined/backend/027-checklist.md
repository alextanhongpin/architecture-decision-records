# ADR backend-027: Backend Service Checklist

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Index of the ADRs it points to; see each linked ADR for details.

## Context

New services and major changes repeatedly miss the same things: no readiness probe, migrations run
on application start, logs without request IDs, `latest` image tags, unvalidated configuration.
A checklist helps reviewers and authors catch these early.

The original checklist was a long tutorial with its own code samples, and those samples
contradicted our decisions: Gin handlers with ad-hoc `{"error": ...}` bodies, `logrus`/`zap` with
log rotation, Viper with YAML files as the primary configuration source, migrations executed by
the application on boot, an `alpine:latest` runtime image with a `/health` `HEALTHCHECK`, and
string-keyed JWT claims. A checklist that drifts from the ADRs is worse than none.

## Decision

We keep a short checklist whose items **link to the owning ADR instead of restating it**, and we
use it at three moments: service creation, pre-production review, and the first week in production.
Items that do not apply are marked "N/A" with a reason in the PR or launch document. The checklist
contains no code; examples live in the linked ADRs.

### 1. Service creation

- [ ] Repository layout and package layering follow [backend-011](011-structure.md) and
      [golang-038](../golang/038-use-strict-layering.md).
- [ ] Configuration is a typed struct loaded from environment variables, validated at startup,
      fail fast ([backend-010](010-config.md)); external sources per [backend-036](036-external-config.md).
- [ ] Secrets come from the secret manager, never from the repository or logs.
- [ ] HTTP routing uses the standard library router helper ([backend-032](032-nested-router.md)).
- [ ] Server read/write/idle timeouts and outbound deadlines are set ([golang-007](../golang/007-timeouts.md)).
- [ ] Graceful shutdown drains in-flight requests and workers ([golang-005](../golang/005-graceful-shutdown.md)).

### 2. API

- [ ] JSON fields are `camelCase` ([backend-001](001-use-camel-case-for-rest-response.md)).
- [ ] Every response uses the envelope and error codes of [backend-025](025-json-response.md).
- [ ] Input is normalized and validated ([backend-021](021-validator.md)); business rules live in
      the right layer ([backend-020](020-business-logic.md)).
- [ ] List endpoints use cursor pagination and allow-listed filters ([backend-028](028-url-query.md)).
- [ ] Unsafe operations that clients may retry accept `Idempotency-Key` ([database-011](../database/011-idempotency.md)).
- [ ] Rate limits return `429` with `Retry-After` ([backend-004](004-use-rate-limiting.md)).
- [ ] Authentication and token handling follow [backend-034](034-auth-token.md).
- [ ] An OpenAPI specification is published and versioned with the code.

### 3. Data

- [ ] Migrations are plain SQL, forward-only, run as a separate pipeline step before deploy (golang-migrate in a
      Kubernetes Job), never on application start ([database-006](../database/006-migration.md)).
- [ ] Connection pool limits and statement timeouts are configured.
- [ ] Redis keys follow [backend-035](035-redis-naming.md) and have TTLs; caching follows
      [backend-018](018-cache.md).
- [ ] Background work uses the Postgres job queue with transactional enqueue
      ([database-024](../database/024-postgres-job-queue.md), [backend-029](029-background-job.md)).

### 4. Reliability

- [ ] Outbound calls have timeouts, bounded retries with jitter and a retry budget
      ([backend-022](022-thundering-herd.md), [backend-023](023-metastability.md)).
- [ ] Remote dependencies are wrapped in a circuit breaker ([backend-008](008-use-circuit-breaker.md)).
- [ ] Concurrency limits / load shedding are configured for public endpoints ([backend-022](022-thundering-herd.md)).

### 5. Observability

- [ ] `X-Request-ID` is accepted/generated and propagated; `traceparent` is forwarded
      ([backend-002](002-correlation-id.md)).
- [ ] Logs are structured JSON via `log/slog` to stdout, with standard keys and no secrets/PII
      ([backend-013](013-logging.md)). No log files or rotation inside containers.
- [ ] RED metrics and the standard dashboard/alerts are in place ([backend-026](026-red-monitoring.md)).
- [ ] `/livez` and `/readyz` are implemented ([backend-005](005-use-healthcheck.md)).

### 6. Build and deploy

- [ ] Multi-stage Docker build, distroless (or scratch) runtime image, exec-form `ENTRYPOINT`,
      immutable version tags, never `latest` (docker ADRs).
- [ ] Kubernetes probes point to `/livez` and `/readyz`; no Dockerfile `HEALTHCHECK` relying on
      shell tools absent from distroless images.
- [ ] CI runs lint, unit tests (table-driven) and integration tests against a real database
      (dockertest/testcontainers, [database-004](../database/004-dockertest.md)).
- [ ] Dependency and image vulnerability scanning; secret scanning on every PR.
- [ ] Rollback procedure is documented and tested.

### 7. Pre-production review

- [ ] Load test at expected peak ×2 with results recorded.
- [ ] Runbook covers top failure modes, dashboards and alert routing to the on-call rotation.
- [ ] Backups and restore of owned data stores have been tested.
- [ ] Security review done for new external surfaces (auth, webhooks, file uploads).

### 8. First week in production

- [ ] Error ratio, latency and saturation reviewed daily against SLOs.
- [ ] Alert noise reviewed; flapping alerts fixed or removed.
- [ ] Follow-up tickets created for anything marked "N/A" that should not have been.

### Maintenance of the checklist

When an ADR changes, its owner updates the corresponding checklist line in the same PR. The
checklist is reviewed quarterly by the backend guild.

## Consequences

### Positive

- One page to review a service against all decisions, without duplicated, drifting examples.
- New team members discover the relevant ADRs through it.

### Negative / Trade-offs

- Readers must follow links for details.
- The checklist only helps if it is used in PR templates and launch reviews; we include it in both.

## Alternatives Considered

- **Tutorial-style checklist with embedded code** (original) — went stale and contradicted the ADRs.
  Rejected.
- **No checklist, rely on ADRs alone** — too many documents to remember during a review. Rejected.
- **Automated linting only** — complements the checklist for mechanical items (image tags,
  probes), cannot cover design items.
