# ADR backend-015: Runtime Settings Service (Global Configuration Service)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-010](010-config.md) (service configuration, canonical), [ADR backend-016](016-versioned-config.md), [ADR backend-036](036-external-config.md), [ADR backend-018](018-cache.md)

## Context

Product and operations teams need to change some values without a deployment: feature flags and
percentage rollouts, business thresholds (max transfer amount, promo banners), lists of
supported countries, references to marketing assets. Building a bespoke admin API for each of
these leads to sprawl, inconsistent validation and no audit trail.

The name "global configuration" invites a dangerous reading: a process-wide mutable config object
that any code can read and that changes underneath it. That contradicts
[ADR backend-010](010-config.md), which requires service configuration to be typed, immutable and
loaded at startup. The original ADR also mixed infrastructure values with business settings,
returned `false` with an error for unknown flags, had a placeholder rule evaluator that always
returned `true`, and used `snake_case` JSON in its API. This revision scopes the service to
**runtime settings** and defines how services consume them safely.

## Decision

We run one central **runtime settings service** that stores versioned, schema-validated,
audited key/value settings per environment, plus feature flags and asset references. Services
consume it through an **injected, read-only client** that serves values from an immutable local
snapshot. It is not a source of service configuration.

### Scope

| Belongs here (runtime settings) | Does not belong here |
|---|---|
| Feature flags, rollout percentages, targeting rules | DB hosts, URLs, ports, pool sizes, timeouts → env config ([ADR backend-010](010-config.md)) |
| Business thresholds and limits editable by operators | Secrets of any kind → secret manager |
| Lists/enums used by business rules (supported countries) | Values needed to boot the service |
| References (URLs) to assets in object storage | Binary assets themselves |

### Rules

**Service side**

- Each setting has `key`, `environment`, typed `value` (JSON), a **JSON Schema** that every
  write is validated against, `version` (incremented on each change), `updatedBy`, `note`
  (change reason, required) and optional `expiresAt` for temporary flags.
- Every change is appended to an immutable history table; rollback = writing a previous version
  as a new version.
- Writes require RBAC per key namespace; production changes of high-risk namespaces require a
  second approver.
- Changes are published as `settings.changed` events (via outbox) so clients refresh promptly.
- The HTTP API follows our conventions: `camelCase` fields
  ([ADR backend-001](001-use-camel-case-for-rest-response.md)) and the standard envelope
  ([ADR backend-025](025-json-response.md)).
- Assets (images, documents) are uploaded to object storage through presigned URLs
  ([ADR backend-017](017-presign-put-vs-post.md)); the settings service stores only the
  resulting URL and metadata as a setting of type `asset`.

**Client side (no global mutable config)**

- Services receive a `settings.Client` via constructor injection. There is no package-level
  settings variable and no code path that mutates the service's static `Config` struct.
- The client keeps an **immutable snapshot** (`atomic.Pointer[snapshot]`) refreshed by
  subscription to change events plus periodic polling (default 30 s). Reads never perform network
  I/O on the request path.
- Each read site provides a **typed accessor with a safe default** compiled into the code
  (`MaxTransferAmount(ctx) Money`). If the service is unreachable at startup or later, the last
  known snapshot (or the defaults) is used and a metric/alert fires; the service still starts.
- Within a single request, read a setting once and pass the value along, so one request does
  not observe two versions.
- Feature flag evaluation is deterministic: explicit allow lists, then targeting rules, then
  percentage rollout by stable hash of `(flagKey, userId)`. Unknown flags evaluate to `false`
  without error and are logged once.
- Temporary flags have an owner and an expiry; expired flags are reported for removal from code.

### Data model

```sql
CREATE TABLE settings (
    key          TEXT        NOT NULL,
    environment  TEXT        NOT NULL,
    type         TEXT        NOT NULL,      -- string|number|boolean|json|feature_flag|asset
    value        JSONB       NOT NULL,
    schema       JSONB       NOT NULL,
    version      BIGINT      NOT NULL,
    updated_by   TEXT        NOT NULL,
    note         TEXT        NOT NULL,
    expires_at   TIMESTAMPTZ,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (key, environment)
);

CREATE TABLE settings_history (
    key          TEXT        NOT NULL,
    environment  TEXT        NOT NULL,
    version      BIGINT      NOT NULL,
    value        JSONB       NOT NULL,
    updated_by   TEXT        NOT NULL,
    note         TEXT        NOT NULL,
    action       TEXT        NOT NULL,      -- created|updated|deleted
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (key, environment, version)
);
```

Writes update `settings` with optimistic locking (`WHERE version = $expected`) and insert the
history row in the same transaction.

### Client

```go
package settings

type snapshot struct {
    version int64
    values  map[string]json.RawMessage
}

type Client struct {
    current atomic.Pointer[snapshot]
    fetch   func(ctx context.Context, since int64) (*snapshot, error)
    logger  *slog.Logger
}

// Run refreshes the snapshot until ctx is cancelled. Called once from main.
func (c *Client) Run(ctx context.Context, interval time.Duration, changed <-chan struct{}) {
    t := time.NewTicker(interval)
    defer t.Stop()
    for {
        if s, err := c.fetch(ctx, c.version()); err != nil {
            c.logger.WarnContext(ctx, "settings refresh failed; using last snapshot", slog.Any("error", err))
        } else if s != nil {
            c.current.Store(s)
        }
        select {
        case <-ctx.Done():
            return
        case <-t.C:
        case <-changed:
        }
    }
}

func (c *Client) version() int64 {
    if s := c.current.Load(); s != nil {
        return s.version
    }
    return 0
}

// Get decodes key into T or returns def when missing/invalid.
func Get[T any](c *Client, key string, def T) T {
    s := c.current.Load()
    if s == nil {
        return def
    }
    raw, ok := s.values[key]
    if !ok {
        return def
    }
    var v T
    if err := json.Unmarshal(raw, &v); err != nil {
        return def
    }
    return v
}
```

Typed accessors live with the feature that uses them:

```go
func (p *TransferPolicy) MaxAmount() int64 {
    return settings.Get(p.settings, "transfers.max_amount_cents", int64(1_000_000))
}
```

## Consequences

### Positive

- Operators change business behavior safely without deployments, with validation, approval and
  a full audit trail.
- Services stay bootable and fast: no network call on the request path, defaults when the
  service is down.
- Clear boundary with static configuration keeps [ADR backend-010](010-config.md) intact.

### Negative / Trade-offs

- Another service to operate; it must be highly available for writes, but reads tolerate outages.
- Settings propagate eventually (seconds), not instantly.
- Defaults are duplicated in code and in the service; tests must cover the default path.

## Alternatives Considered

- **Global mutable config object refreshed in place**: rejected; data races, untestable, and
  values change mid-request.
- **Per-feature admin APIs**: sprawl and inconsistent validation.
- **Hosted feature-flag/config products (AWS AppConfig, LaunchDarkly)**: viable; the client
  contract above applies regardless of backend, so we can switch later.
- **Git-only settings** ([ADR backend-016](016-versioned-config.md)): good for static config
  but too slow for operational toggles.

## References

- [AWS AppConfig](https://docs.aws.amazon.com/appconfig/)
- [JSON Schema](https://json-schema.org/)
- [Martin Fowler: Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
