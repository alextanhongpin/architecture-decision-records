# ADR database-012: Redis Usage Conventions

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-035](../backend/035-redis-naming.md) (owner of key naming), [ADR golang-009](../golang/009-use-distributed-lock.md), [ADR database-011](../database/011-idempotency.md), [ADR backend-004](../backend/004-use-rate-limiting.md), [ADR database-015](../database/015-debug-redis-memory.md)

## Context

We use Redis for caching, sessions, rate limiting, short-lived tokens, idempotency records and
distributed locks. Without conventions, keys collide across services and environments, keys without
a TTL grow memory without bound, and lock and counter code is reimplemented unsafely.

The original version of this ADR conflicted with the canonical naming owned by
[ADR backend-035](../backend/035-redis-naming.md). Its keys had no service segment
(`session:user:123`). Its hashes and counters had no TTL. Its lock was released with a plain `DEL`,
which can delete another holder's lock. Its cleanup jobs scanned key patterns.

## Decision

All Redis access goes through a thin per-service client wrapper. The wrapper builds keys in the
canonical format and requires a TTL on every write. Domain code uses small typed repositories, not
raw commands.

### Key naming (canonical, [ADR backend-035](../backend/035-redis-naming.md))

```
<env>:<service>:<entity>:<id>[:<attr>]
```

- Lowercase, colon-separated. Segments contain no colons or spaces; ids that may contain them are
  hashed or URL-encoded.
- `<env>`: `dev`, `staging`, `prod`. `<service>`: the owning service name.
- `<entity>` is a domain entity (`user`, `product`) or a reserved purpose namespace: `session`,
  `lock`, `ratelimit`, `idempotency`, `token`.

| Purpose | Example key | TTL |
|---|---|---|
| Entity cache | `prod:catalog:product:42` | 5–30 min |
| Entity attribute | `prod:catalog:product:42:stock` | 1 min |
| Session | `prod:auth:session:9f8c1e...` | Session lifetime (sliding) |
| Rate limit | `prod:api:ratelimit:user-123` | Window length ([ADR backend-004](../backend/004-use-rate-limiting.md)) |
| One-time token | `prod:auth:token:password-reset:abc123` | Token lifetime |
| Idempotency | `prod:payments:idempotency:<scope-hash>` | 24h ([ADR database-011](../database/011-idempotency.md)) |
| Lock | `prod:billing:lock:invoice-run-7` | Operation timeout ([ADR golang-009](../golang/009-use-distributed-lock.md)) |

### Rules

- Every key **MUST** have a TTL, set atomically with the write (`SET ... EX`, `SET NX PX`, or a
  `MULTI`/Lua script that runs `HSET` + `EXPIRE` or `INCR` + `EXPIRE`). Keys without a TTL are
  allowed only when documented in the owning service's README, with a reason.
- Services **MUST NOT** read or write keys under another service's `<service>` segment. Shared data
  goes through that service's API.
- Use `github.com/redis/go-redis/v9`. Every call takes a context with a deadline
  ([ADR golang-007](../golang/007-use-timeout.md)). Configure the client from typed config
  ([ADR backend-010](../backend/010-config.md)).
- Redis is a cache or a coordination store, never the system of record. Code must tolerate key loss
  (eviction, failover).
- Values are JSON-encoded DTOs with `camelCase` fields, or plain strings and integers. Do not store
  values larger than ~100 KB. Split them, or use object storage instead.
- Locks are implemented once, in [ADR golang-009](../golang/009-use-distributed-lock.md): a random
  owner token, `SET NX PX` to acquire, compare-and-delete in Lua to release, and fencing tokens
  ([ADR backend-024](../backend/024-fencing.md)) for protected writes.
- Never use `KEYS` in application code, and never "clean up" by pattern. TTLs handle expiry. Use
  `SCAN` only in operational tooling ([ADR database-015](../database/015-debug-redis-memory.md)).
- Production instances use `maxmemory` with `allkeys-lru` for cache-only instances and
  `volatile-lru`/`noeviction` for instances holding locks, sessions or idempotency data. Do not mix
  those roles on one instance when it can be avoided.
- `/readyz` checks Redis only when the service cannot function without it
  ([ADR backend-005](../backend/005-use-healthcheck.md)).

### Key builder and repository

```go
package redisx

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"strings"
	"time"

	"github.com/redis/go-redis/v9"
)

var ErrCacheMiss = errors.New("cache miss")

type Keys struct{ env, service string }

func NewKeys(env, service string) Keys {
	return Keys{env: strings.ToLower(env), service: strings.ToLower(service)}
}

// Key returns <env>:<service>:<entity>:<id>[:<attr>].
func (k Keys) Key(entity, id string, attr ...string) string {
	parts := append([]string{k.env, k.service, entity, id}, attr...)
	return strings.Join(parts, ":")
}

// JSONStore stores typed values; a TTL is mandatory.
type JSONStore[T any] struct {
	rdb    redis.UniversalClient
	keys   Keys
	entity string
	ttl    time.Duration
}

func NewJSONStore[T any](rdb redis.UniversalClient, keys Keys, entity string, ttl time.Duration) (*JSONStore[T], error) {
	if ttl <= 0 {
		return nil, fmt.Errorf("redis store %q: ttl must be positive", entity)
	}
	return &JSONStore[T]{rdb: rdb, keys: keys, entity: entity, ttl: ttl}, nil
}

func (s *JSONStore[T]) Set(ctx context.Context, id string, v T) error {
	b, err := json.Marshal(v)
	if err != nil {
		return fmt.Errorf("encode %s %s: %w", s.entity, id, err)
	}
	if err := s.rdb.Set(ctx, s.keys.Key(s.entity, id), b, s.ttl).Err(); err != nil {
		return fmt.Errorf("set %s %s: %w", s.entity, id, err)
	}
	return nil
}

func (s *JSONStore[T]) Get(ctx context.Context, id string) (T, error) {
	var v T
	b, err := s.rdb.Get(ctx, s.keys.Key(s.entity, id)).Bytes()
	if errors.Is(err, redis.Nil) {
		return v, ErrCacheMiss
	}
	if err != nil {
		return v, fmt.Errorf("get %s %s: %w", s.entity, id, err)
	}
	if err := json.Unmarshal(b, &v); err != nil {
		return v, fmt.Errorf("decode %s %s: %w", s.entity, id, err)
	}
	return v, nil
}

// incrWithTTL increments a counter and sets its TTL on first creation, atomically.
var incrWithTTL = redis.NewScript(`
local v = redis.call("INCR", KEYS[1])
if v == 1 then redis.call("PEXPIRE", KEYS[1], ARGV[1]) end
return v`)

func (s *JSONStore[T]) Incr(ctx context.Context, id, attr string) (int64, error) {
	return incrWithTTL.Run(ctx, s.rdb, []string{s.keys.Key(s.entity, id, attr)}, s.ttl.Milliseconds()).Int64()
}
```

Usage:

```go
keys := redisx.NewKeys(cfg.Env, "catalog")
products, err := redisx.NewJSONStore[ProductDTO](rdb, keys, "product", 15*time.Minute)
// key: prod:catalog:product:42
```

### Observability

- Export command latency and error counters per command, and the cache hit ratio per entity.
- Alert on memory above 80% of `maxmemory`, on evictions for non-cache instances, and on keys
  without a TTL (sampled with `SCAN` + `TTL` in tooling).

## Consequences

### Positive

- No collisions across environments and services. Keys show who owns them and what they are for.
- Bounded memory: every key expires.
- Locks, counters and caches are implemented once and correctly.

### Negative / Trade-offs

- Long keys use slightly more memory. This is acceptable for clarity.
- The wrapper hides some Redis features. Advanced use (streams, sorted sets) needs explicit methods
  that follow the same rules.
- JSON encoding costs some CPU compared to binary formats.

## Alternatives Considered

- **Data-type segment in keys** (`...:hash:user:1`). Rejected: the type is discoverable with
  `TYPE`, and the extra segment breaks the canonical format.
- **Separate Redis logical DBs per service**. Rejected: these are not supported in Redis Cluster
  and give weak isolation. Use key prefixes, and separate instances when isolation matters.
