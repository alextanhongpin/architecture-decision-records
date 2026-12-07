# Backend ADRs

Architecture Decision Records for backend services: API conventions, reliability patterns,
configuration, data access, asynchronous work and observability. All records here are
**Accepted** and are the source of truth; the originals in `/backend` are kept for history only.
Format and cross-cutting rules are defined in [CONVENTIONS.md](../CONVENTIONS.md).

New engineers should start with the service checklist, [ADR backend-027](027-checklist.md), which
links every item to the ADR that owns it.

## Index

| ADR | Title |
|---|---|
| 001 | [Use camelCase for REST Request and Response Fields](001-use-camel-case-for-rest-response.md) |
| 002 | [Generate and Propagate a Correlation (Request) ID](002-correlation-id.md) |
| 003 | [Name Maps Using the keyToValue Convention](003-maps-naming-convention.md) |
| 004 | [Rate Limiting](004-use-rate-limiting.md) |
| 005 | [Health Checks with /livez and /readyz](005-use-healthcheck.md) |
| 006 | [Document Significant Decisions as ADRs](006-document-decision.md) |
| 007 | [Write the System Flow Before Implementing a Use Case](007-system-flow.md) |
| 008 | [Circuit Breakers for Remote Dependencies](008-use-circuit-breaker.md) |
| 009 | [Resiliency Patterns for Outbound Calls](009-resiliency.md) |
| 010 | [Application Configuration](010-config.md) |
| 011 | [Backend Application Structure](011-structure.md) |
| 012 | [Application Metrics](012-use-metrics.md) |
| 013 | [Structured Logging](013-logging.md) |
| 014 | [Automatic Provider Switching](014-autoswitch.md) |
| 015 | [Runtime Settings Service (Global Configuration Service)](015-global-config.md) |
| 016 | [Versioned Configuration Repository](016-versioned-config.md) |
| 017 | [Presigned S3 Uploads — PUT vs POST](017-presign-put-vs-post.md) |
| 018 | [Application Caching Strategy](018-cache.md) |
| 019 | [Request Rate Monitoring and Weighted Request Budgets](019-request-rate.md) |
| 020 | [Business Logic Layering](020-business-logic.md) |
| 021 | [Type-Safe Request Validation](021-validator.md) |
| 022 | [Thundering Herd Mitigation](022-thundering-herd.md) |
| 023 | [Metastability Prevention and Retry Budgets](023-metastability.md) |
| 024 | [Fencing Tokens for Distributed Locks](024-fencing.md) |
| 025 | [JSON Response Envelope](025-json-response.md) |
| 026 | [RED Monitoring](026-red-monitoring.md) |
| 027 | [Backend Service Checklist](027-checklist.md) |
| 028 | [URL Query Parameters for Filtering, Sorting and Pagination](028-url-query.md) |
| 029 | [Background Job Implementation](029-background-job.md) |
| 030 | [Notification System](030-notification-system.md) |
| 031 | [JSON UI for Internal Tools](031-json-ui.md) |
| 032 | [Nested Routing with the Standard Library](032-nested-router.md) |
| 033 | [Webhook Implementation](033-webhook-design.md) |
| 034 | [Authentication Tokens and Sessions](034-auth-token.md) |
| 035 | [Redis Key Naming](035-redis-naming.md) |
| 036 | [External Configuration Sources](036-external-config.md) |

## Reading paths

- **API design:** 001, 002, 025, 021, 028, 032, 034
- **Reliability:** 004, 008, 009, 022, 023, 024
- **Configuration:** 010, 015, 016, 036
- **Data and async work:** 003, 018, 035, 029, 030, 033
- **Observability:** 005, 012, 013, 019, 026
- **Ways of working:** 006, 007, 011, 027

## Canonical decisions owned here

| Topic | Owner |
|---|---|
| JSON field casing | [backend-001](001-use-camel-case-for-rest-response.md) |
| Request ID (`X-Request-ID`) | [backend-002](002-correlation-id.md) |
| Rate limiting | [backend-004](004-use-rate-limiting.md) |
| Health checks (`/livez`, `/readyz`) | [backend-005](005-use-healthcheck.md) |
| Configuration | [backend-010](010-config.md) |
| Logging | [backend-013](013-logging.md) |
| API response envelope | [backend-025](025-json-response.md) |
| Redis key naming | [backend-035](035-redis-naming.md) |

## Adding a new ADR

Use the next free number, follow the template in [CONVENTIONS.md](../CONVENTIONS.md), link related
ADRs with relative paths, and add a row to the index above in the same pull request.
