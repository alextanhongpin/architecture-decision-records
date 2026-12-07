# ADR architecture-021: Naming Services with Ticker Symbols

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-035](../backend/035-redis-naming.md), [ADR backend-013](../backend/013-logging.md)

## Context

Applications and services need names that appear in many places: repositories, container images,
deployments, log fields (`service`), metric labels, Redis key prefixes, database schemas, alerts.
Descriptive names (`user-notification-preferences-service`) are long, get abbreviated
inconsistently, and become wrong when scope changes. Ad-hoc names collide and give no hint which
team or domain they belong to.

## Decision

We name every app/service with a **ticker symbol**: a short, unique code in the style of a stock
ticker, chosen when the service is created.

### Rules

1. **Format:** 3–5 letters, `A–Z` only, pronounceable where possible and loosely evocative of the
   domain (e.g. `PAYX` for payments, `NTFY` for notifications, `AUTH` for authentication).
2. **Unique and permanent.** A ticker is registered in the service catalog (table below lives in the
   platform repository README) with owner team and a one-line purpose. It is never reused, even
   after the service is retired, and does not change when the scope changes.
3. **Machine identifiers use the lowercase form** of the ticker: repository (`payx`), image
   (`registry/payx:1.4.2`), Kubernetes namespace/deployment, the `service` log key, the `service`
   segment of Redis keys (`prod:payx:invoice:42`, [ADR backend-035](../backend/035-redis-naming.md)),
   and metric `service` labels.
4. **Human-facing text** (dashboards, docs, incident channels) uses the uppercase ticker plus the
   descriptive name the first time: "PAYX (Payments)".
5. **Components of one service** append a suffix to the ticker: `payx-api`, `payx-worker`.

Example catalog entries:

| Ticker | Name | Owner | Purpose |
|---|---|---|---|
| `AUTH` | Authentication | Identity team | Login, sessions, tokens |
| `PAYX` | Payments | Payments team | Charges, refunds, invoices |

## Consequences

### Positive

- Short, consistent identifiers everywhere; easy to grep across logs, metrics and keys.
- Names survive scope changes; no renames across infrastructure.
- A catalog of tickers doubles as a service inventory.

### Negative / Trade-offs

- Tickers are opaque to newcomers until learned; the catalog must be maintained.
- Choosing a good unused ticker takes a moment of bikeshedding.

## Alternatives Considered

- **Descriptive kebab-case names** — readable but long, inconsistent abbreviations, break on scope
  change.
- **Code names (themes like planets)** — memorable but convey nothing about the domain.
