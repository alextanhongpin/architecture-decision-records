# Refined ADR Conventions

This folder contains the reviewed, de-duplicated and approved versions of the ADRs in this
repository. The originals are left untouched for history; **the files under `refined/` are the
source of truth.**

## 1. Layout and naming

- `refined/<category>/NNN-kebab-case-slug.md`
- Categories mirror the original folders: `architecture, backend, database, docker, finops,
  frameworks, golang, growth, infra, node, prompt, python, system-design, team, test`.
  (`062-running-python.md` at the repo root moves to `refined/python/`.)
- `NNN` keeps the **original number** so ADRs stay traceable. Exceptions:
  - Duplicate numbers in a category: the second file gets the next free number
    (see the index for the exact mapping).
  - ADRs merged into another are **not** copied; the index records "merged into …".
- Slugs: lowercase kebab-case, no spaces, no `use-` prefix noise is required but typos must be
  fixed (e.g. `vacumm` → `vacuum`, `corelation` → `correlation`, `perfirmance` → `performance`).

## 2. Template (mandatory, in this order)

```markdown
# ADR <category>-NNN: <Title in Title Case>

- **Status:** Accepted
- **Date:** 2026-12-06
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
- Title line format exactly `# ADR <category>-NNN: Title` (e.g. `# ADR golang-018: Error Management`).
- Status is a bullet, plain text, no backticks/bold-only variants. All refined ADRs are
  **Accepted**, unless deliberately recorded as `Superseded by ADR <category>-NNN` (only use
  this if keeping the file adds value; normally merge instead).
- Every ADR must have Context, Decision and Consequences. No template placeholders, no
  `TODO`, no "[Proposed | Accepted …]" leftovers.
- Stubs / drafts (a few lines of notes) MUST be expanded into a complete, coherent ADR that
  faithfully develops the author's notes. Do not invent unrelated scope.
- Bloated ADRs: keep the decision, rationale and the *essential* code; drop repeated
  boilerplate, generic textbook filler, and huge "complete implementation" dumps that add
  nothing beyond the key snippet. Prefer < ~400 lines; never drop a distinct decision.
- Code must compile in spirit: consistent names within a file, correct imports, Go uses
  `any` (not `interface{}`) and `log/slog` for logging, `errors.Is/As` and `%w` wrapping.
- Cross-references use relative links: `[ADR database-011](../database/011-idempotency.md)`.
  Only link to files that exist in `refined/` (check the index mapping).
- Write in neutral team voice ("we"), US English, sentence-case prose.

## 3. Canonical cross-cutting decisions

The owner ADR is authoritative on details; this table is the summary every other ADR must
be consistent with.

Where several ADRs touch the same topic, they MUST agree with these. If an original ADR
contradicts them, change it to agree and mention the resolution in your report.

| Topic | Canonical decision | Owner ADR |
|---|---|---|
| JSON field casing in REST responses | `camelCase` | backend-001 |
| Correlation / request ID | Header `X-Request-ID` (accept incoming, generate UUID if absent), propagate via `context.Context`, log as `request_id`; W3C `traceparent` for tracing | backend-002 |
| Logging | Structured JSON; Go uses `log/slog`; log keys are `snake_case`; standard keys: `ts, level, msg, service, env, request_id, trace_id, error`; never log secrets/PII; log an error once, at the boundary that handles it | backend-013 (Go specifics golang-048) |
| Errors (Go) | `apperr` package: typed/sentinel errors + `%w` wrapping + `errors.Is/As`; map to HTTP at the transport layer only; error codes `SCREAMING_SNAKE_CASE` | golang-018 (golang-001 merged into it) |
| API response body | Envelope `{"data": ..., "error": {"code","message","details"}, "meta": {"requestId", ...}, "pagination": {"nextCursor", "hasNextPage", ...}}` with `camelCase` fields; `data` is null on error, `error` is omitted/null on success; cursor pagination is the default | backend-025 |
| Redis key naming | `<env>:<service>:<entity>:<id>[:<attr>]`, colon-separated, lowercase, every key has a TTL unless documented | backend-035 (database-012 aligns) |
| Database migrations | Plain SQL, versioned, forward-only in production, one logical change per file, timestamped `YYYYMMDDHHMMSS_description.up.sql`, run as a separate pipeline step before deploy (not on app start for anything beyond trivial small DBs), expand/contract for breaking changes, online schema-change tools for large tables | database-006 (002/003 align) |
| Idempotency | `Idempotency-Key` header, stored with request hash + response, 24h retention, same key + different payload → `422` | database-011 (golang-020/036 align) |
| Rate limiting | GCRA (atomic Lua, Redis server time) in Redis for distributed limits; respond `429` with `Retry-After` and `RateLimit-*` headers | backend-004 (database-018, golang-095 align) |
| Background jobs / queues | Postgres-backed queue with `FOR UPDATE SKIP LOCKED` as default; transactional outbox for events | database-024 (database-025, database-023, golang-022 align) |
| Timeouts | Every outbound call has a context deadline; server read/write timeouts set | golang-007 |
| Config | 12-factor env vars parsed into a typed struct at startup, validated, fail fast; no global mutable config | backend-010 (015/016/036 align) |
| Health checks | `/livez` (process alive) and `/readyz` (dependencies ready) | backend-005 |
| Docker images | Multi-stage build, distroless (or scratch for static Go binaries), exec-form `CMD/ENTRYPOINT`, immutable version tags (never deploy `latest`) | docker-* |
| Error code catalog | `VALIDATION_ERROR` 400 (`details.validationErrors: map[string][]string`), `NOT_FOUND` 404, `VERSION_CONFLICT` 409, `IDEMPOTENCY_KEY_MISMATCH` 422, `RATE_LIMITED` 429, `INTERNAL_ERROR` 500; optional error namespace is a separate log field `error_namespace`, never part of the code; error code log key is `code` | golang-018, backend-025 |
| Distributed locks | One Redis lock (owner token, Lua compare-and-delete, `PX`); fencing token enforced at the resource for anything a stale holder could damage; Postgres advisory locks are transaction-scoped | golang-009, backend-024, database-008 |
| Webhooks | Durable delivery jobs; Standard Webhooks headers `Webhook-Id`, `Webhook-Timestamp`, `Webhook-Signature` (HMAC-SHA256 over `id.timestamp.body`, ±5 min) | backend-033, architecture-006 |
| Recurring jobs | Claim a `cron_runs(job_name, slot)` row and enqueue in the same transaction; no Redis leader lock | architecture-010 |
| Metrics | RED with labels `method, route, status_code`; `route` is the router pattern | backend-026, backend-012 |
| Experiments | Frequentist: α 0.05 two-sided, power 0.80, pre-registered MDE/sample size, no peeking, SRM check; integer % weights over 10,000 buckets | growth-009, architecture-012 |
| Product metrics | Single definitions (activation 7d, lifecycle active ≤7d / at-risk 8–30d / dormant 31–90d / churned >90d, adoption = adopters ÷ eligible active users) | growth-010 |
| Testing | Table-driven tests; dockertest/testcontainers for real DB integration tests; snapshot testing for large payloads | test-*, database-004 |

## 4. Status vocabulary

`Accepted` · `Superseded by ADR <category>-NNN`. (Originals used `draft`, `production`,
`pending`, `proposed`, bold/backtick variants — all normalized.)
