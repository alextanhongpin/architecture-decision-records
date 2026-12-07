# ADR backend-035: Redis Key Naming

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Owner of the "Redis key naming" canonical decision. [ADR database-012](../database/012-redis-convention.md) aligns. Related: [ADR backend-004](004-use-rate-limiting.md), [ADR golang-009](../golang/009-distributed-lock.md), [ADR backend-018](018-cache.md), [ADR backend-024](024-fencing.md), [ADR backend-034](034-auth-token.md), [ADR database-011](../database/011-idempotency.md)

## Context

Several services and environments share Redis clusters for caching, sessions, rate limiting,
locks and idempotency records. Without one convention keys collide between services, nobody can
tell who owns a key or whether it is safe to delete, memory grows because keys are written without
TTLs, and debugging requires reading code.

The original ADR proposed `[env]:[app]:[datatype]:[entity]:[id]:[attribute]`. The data-type segment
(`str`, `hash`, `zset`…) duplicates what `TYPE key` already tells us, makes keys longer, and forces
a rename when we change the data structure; it also disagreed with database-012 and the other ADRs
that build keys. Its sample code did not compile (`Hash` called with three arguments, `%d` with a
float), used `KEYS` in production paths, released locks without an ownership check and used the
pre-context go-redis API.

## Decision

Every Redis key follows

```
<env>:<service>:<entity>:<id>[:<attr>]
```

colon-separated, lowercase, built through one key builder per service, and every key has a TTL
unless an exception is documented next to the builder method.

| Segment | Meaning | Examples |
|---|---|---|
| `env` | Deployment environment | `prod`, `staging`, `dev`, `test` |
| `service` | Owning service (who may write and delete it) | `orders`, `auth`, `catalog` |
| `entity` | The thing the value describes (singular noun), or a reserved purpose namespace | `user`, `order`; reserved: `session`, `lock`, `ratelimit`, `idempotency`, `token` |
| `id` | Identifier of that entity; for reserved namespaces, the subject (`<entity>-<id>`) | `123`, `user-123`, `invoice-42`, a hashed value |
| `attr` | Optional facet of the key | `profile`, `cart`, `fence` |

### Rules

1. **Format.** Segments are lowercase ASCII `[a-z0-9_-]`, separated by `:`. Only `id` may contain
   other characters, and it MUST NOT contain `:`; user-supplied or long values (emails, URLs,
   query strings) are hashed (`sha256`, hex, truncated to 32 chars) before use.
2. **No data-type segment.** The key says *what* is stored, not *how*.
3. **Ownership.** Only the service named in the key writes or deletes it. Other services read it
   only through that service's API, never directly.
4. **TTL is mandatory.** Every write sets a TTL (`SET … EX`, or `EXPIRE` in the same pipeline/Lua
   script). Keys without TTL MUST be listed as exceptions in the builder with a reason and an
   owner. Defaults:

   | Purpose | Key shape | TTL |
   |---|---|---|
   | Cached entity | `prod:catalog:product:123` | minutes, with jitter (ADR backend-018, backend-022) |
   | Session | `prod:auth:session:<sessionId>` | session lifetime (ADR backend-034) |
   | Rate-limit state | `prod:api:ratelimit:user-123` | window / bucket refill time (ADR backend-004) |
   | One-time token | `prod:auth:token:password-reset:<tokenHash>` | token lifetime |
   | Idempotency record | `prod:payments:idempotency:<keyHash>` | 24 h (ADR database-011) |
   | Lock | `prod:billing:lock:invoice-42` | operation timeout (ADR golang-009, backend-024) |
   | Fencing counter | `prod:billing:lock:invoice-42:fence` | longer than any lock holder, e.g. 7 days |

   The reserved purpose namespaces `session`, `lock`, `ratelimit`, `idempotency` and `token` are
   shared with [ADR database-012](../database/012-redis-convention.md); domain entities never use
   these names.

5. **Redis Cluster.** Keys that must be used together in one multi-key command or Lua script MAY
   wrap the `id` segment in a hash tag so they land in the same slot:
   `prod:billing:lock:{invoice-42}` and `prod:billing:lock:{invoice-42}:fence`.
6. **Pub/Sub channels and streams** use the same scheme, with the event as `attr`:
   `prod:orders:order:events`.
7. **No `KEYS` in application code.** Use `SCAN` with a `MATCH` pattern and `COUNT` for tooling,
   and explicit index sets or short TTLs for invalidation (ADR backend-018).
8. **Environments never share a logical database by accident**: the `env` prefix is mandatory even
   when instances are separate, so dumps and replicas stay unambiguous.

### Key builder (Go, go-redis v9)

```go
package rediskey

import (
	"crypto/sha256"
	"encoding/hex"
	"strings"
)

type Builder struct {
	prefix string // "<env>:<service>"
}

func New(env, service string) Builder {
	return Builder{prefix: strings.ToLower(env) + ":" + strings.ToLower(service)}
}

// Key builds <env>:<service>:<entity>:<id>[:<attr>].
func (b Builder) Key(entity, id string, attr ...string) string {
	parts := append([]string{b.prefix, entity, id}, attr...)
	return strings.Join(parts, ":")
}

// Hash turns arbitrary input (emails, URLs, client keys) into a safe id segment.
func Hash(v string) string {
	sum := sha256.Sum256([]byte(v))
	return hex.EncodeToString(sum[:])[:32]
}

// Domain-specific helpers keep call sites typo-free and document TTLs in one place.
func (b Builder) User(id string) string          { return b.Key("user", id) }             // TTL: 15m
func (b Builder) UserCart(id string) string      { return b.Key("user", id, "cart") }     // TTL: 7d
func (b Builder) Session(id string) string       { return b.Key("session", id) }          // TTL: session lifetime
func (b Builder) RateLimit(subject string) string { return b.Key("ratelimit", subject) } // TTL: window
func (b Builder) Idempotency(k string) string    { return b.Key("idempotency", Hash(k)) } // TTL: 24h

// Lock and Fence share a hash tag so one Lua script can touch both (backend-024).
func (b Builder) Lock(entity, id string) string  { return b.Key("lock", "{"+entity+"-"+id+"}") }          // TTL: op timeout
func (b Builder) Fence(entity, id string) string { return b.Key("lock", "{"+entity+"-"+id+"}", "fence") } // TTL: 7d
```

Usage:

```go
keys := rediskey.New(cfg.Env, "catalog") // from the typed config, ADR backend-010

data, err := json.Marshal(product)
if err != nil {
	return fmt.Errorf("marshal product: %w", err)
}
if err := rdb.Set(ctx, keys.Key("product", product.ID), data, 10*time.Minute).Err(); err != nil {
	return fmt.Errorf("cache product %s: %w", product.ID, err)
}

// Hash fields + TTL atomically.
pipe := rdb.TxPipeline()
pipe.HSet(ctx, keys.UserCart(userID), itemID, qty)
pipe.Expire(ctx, keys.UserCart(userID), 7*24*time.Hour)
if _, err := pipe.Exec(ctx); err != nil {
	return fmt.Errorf("update cart: %w", err)
}
```

Tooling that must enumerate keys uses `SCAN`:

```go
iter := rdb.Scan(ctx, 0, "prod:catalog:product:*", 500).Iterator()
for iter.Next(ctx) {
	// inspect iter.Val()
}
if err := iter.Err(); err != nil {
	return fmt.Errorf("scan: %w", err)
}
```

Locks, rate limiters and idempotency stores are not re-implemented here; they live in their owner
ADRs (backend-024, backend-004, database-011) and only borrow the key shape.

### Migrating existing keys

Old keys are not renamed in place. New code writes the new key and reads new-then-old until the
old keys' TTLs have expired; keys without TTL are migrated with a one-off `SCAN` + `RENAME` job.

## Consequences

### Positive

- Ownership, environment and purpose are readable from the key alone.
- Prefix-based `SCAN`, memory analysis (`redis-cli --bigkeys`, `MEMORY USAGE`) and ACLs per
  service (`~prod:orders:*`) become straightforward.
- Mandatory TTLs bound memory growth.

### Negative / Trade-offs

- Keys are longer than minimal; acceptable compared to value sizes.
- Hashing user-supplied ids makes keys unreadable for those cases; we log the original value
  (non-PII only) next to the hashed key when debugging.
- Switching conventions needs a dual-read migration window.

## Alternatives Considered

- **Data-type segment in the key** (original proposal) — redundant with `TYPE`, longer keys, breaks
  when the structure changes. Rejected.
- **Separate Redis logical databases (`SELECT n`) per service** — not supported by Redis Cluster
  and invisible in key dumps. Rejected.
- **Free-form keys per team** — the status quo that caused collisions. Rejected.
