# ADR infra-001: Log Shipping, Indexing and Retention

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-013](../backend/013-logging.md) (application logging, owner), [ADR infra-005](005-error-tags.md), [ADR team-003](../team/003-on-call.md)

## Context

We run many services across several environments. [ADR backend-013](../backend/013-logging.md)
defines *what* a service logs: structured JSON, `snake_case` keys, the standard keys
`ts, level, msg, service, env, request_id, trace_id, error`, no secrets or PII, and an error
logged once at the boundary that handles it.

This ADR covers the platform side: how logs from multiple services are collected, namespaced,
tagged, indexed and retained so they can be searched and correlated across services at a
predictable cost.

## Decision

Services write one JSON object per line to **stdout/stderr**; the platform collects, enriches,
indexes and retains the logs centrally. Services never ship logs themselves or write log files.

Collection and shipping:

- A node-level collector (DaemonSet: OpenTelemetry Collector, Fluent Bit or Vector) tails
  container output and ships to the central log store (Elasticsearch/OpenSearch or Loki).
- The collector parses JSON, keeps the application's keys unchanged and adds platform
  metadata under a `k8s` / `host` prefix (cluster, namespace, pod, node, container image tag).
- Lines that are not valid JSON are kept with `level=unknown` and the raw line in `msg`, and are
  counted so the owning team can fix them.
- Shipping is buffered with backpressure; the collector drops `debug` before anything else when
  buffers are full.

Namespaces and tags:

- **`service`** (required): the logical service name, identical to the metrics/tracing service
  name and the owning squad's service catalog entry.
- **`env`** (required): `development`, `staging` or `production`.
- Kubernetes namespaces map to a squad or product area; the collector adds `k8s.namespace` and
  the owning `team` from namespace labels, so every log line can be routed to an owner.
- `tags` (lowercase `snake_case` keywords, e.g. `register`, `payment_capture`) are used for
  filtering by use case or process step; error codes go in `code` in `SCREAMING_SNAKE_CASE`
  (see [ADR infra-005](005-error-tags.md)).

Indexing:

- Index (as keyword fields) only bounded, frequently filtered fields: `ts`, `level`, `service`,
  `env`, `request_id`, `trace_id`, `code`, `tags`, `step`, `team`, `k8s.namespace`, and the
  access-log fields `method`, `route`, `status_code` where present.
- `msg` is full-text indexed; all other fields are stored but not indexed by default, to
  control mapping explosion and cost. Teams request additional indexed fields via PR to the
  index template.
- High-cardinality values (user IDs, entity IDs) are searchable through stored fields but not
  used as Loki labels / aggregation keys.
- Indices are partitioned per environment and day: `logs-<env>-YYYY.MM.DD`.

Correlation:

- `request_id` (from `X-Request-ID`) and `trace_id` (from W3C `traceparent`) are always indexed,
  so one query returns a request's logs across all services; dashboards link from traces to
  logs by `trace_id`.

Retention:

| Environment / level | Hot (searchable) | Archive (object storage) |
|---|---|---|
| `production` info and above | 14 days | 90 days, longer if compliance requires |
| `production` debug | 3 days (debug is off by default) | none |
| `staging`, `development` | 7 days | none |
| Audit logs | separate index/stream, per compliance policy | 1 year minimum |

- Retention is enforced by index lifecycle policies, not by hand.
- The collector applies a final scrubbing pass for known secret patterns (tokens, card numbers)
  as defense in depth; services remain responsible for not logging secrets or PII.

## Consequences

### Positive

- One query language and one place to search all services, filterable by `service`, `env`,
  team, request and trace.
- Predictable storage cost through bounded indexing and lifecycle policies.
- Services stay simple: they only write JSON to stdout.

### Negative / Trade-offs

- The collector and log store are critical platform components to operate and scale.
- Non-indexed fields are slower to query; teams must request indexing explicitly.
- Short hot retention means older investigations require restoring from archive.

## Alternatives Considered

- **Services shipping logs directly to the store:** couples every service to the logging
  backend and loses logs on crashes.
- **Index everything:** convenient but expensive and prone to mapping explosions.
