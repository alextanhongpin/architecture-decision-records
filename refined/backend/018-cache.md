# ADR backend-018: Application Caching Strategy

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-035](035-redis-naming.md) (Redis key naming), [ADR backend-022](022-thundering-herd.md) (stampedes), [ADR backend-012](012-use-metrics.md); golang-042 (cache patterns), golang-050 (singleflight) and golang-031 (dataloader) align with this ADR

## Context

Caching cuts latency and database load, but naive caches cause stampedes when hot keys expire,
serve stale or inconsistent data after writes, grow without bound, and become a hidden hard
dependency.

The original ADR used the obsolete `go-redis/v8` import, a hand-rolled in-flight map instead of
`singleflight`, `json.Unmarshal` into `interface{}` (losing types), the `KEYS` command for
invalidation (blocks Redis), an unbounded `sync.Map` as L1, hit/miss metrics that counted every
successful load as a hit, write-behind that loses writes on crash, and `ioutil` + YAML config with
a Redis password. This revision keeps the patterns and sets clear defaults.

## Decision

**Cache-aside with TTL, stampede protection and delete-on-write invalidation** is the default.
Redis (`github.com/redis/go-redis/v9`) is the shared cache; a bounded in-process L1 is optional
for very hot, small, read-mostly data. The cache is always an optimization: if it fails, we read
from the source of truth.

### Rules

**Patterns**

| Pattern | When |
|---|---|
| Cache-aside (lazy loading) — default | Read-heavy data tolerant of seconds-to-minutes staleness |
| Delete-on-write invalidation — default | After every write to the source, delete the key (after commit) |
| Refresh-ahead | Hot keys whose recomputation is expensive: refresh in the background when remaining TTL < 20 % |
| Write-through | Only when the cached value *is* the write payload and read-after-write freshness matters; DB first, then cache |
| Write-behind | Not allowed for source-of-truth data. Only for derived, loss-tolerant data (counters, analytics) backed by a durable queue |
| Multi-level (L1 + Redis) | Hot read-mostly data; L1 TTL short (≤ 30 s), size-bounded LRU |
| Warming | Before traffic shifts (deploy, failover) for known hot keys, with bounded concurrency |

**Keys, TTLs and values**

- Keys follow [ADR backend-035](035-redis-naming.md):
  `<env>:<service>:<entity>:<id>[:<attr>]`, and include a schema version when the value shape
  changes (`prod:catalog:product:v2:123`).
- Every key has a TTL. TTLs get **±10 % jitter** to avoid synchronized expiry.
- **Negative caching:** "not found" is cached with a short TTL (e.g. 30 s) to absorb lookups of
  missing IDs.
- Values are typed: generic `Cache[T]` with JSON encoding by default (MessagePack/protobuf where
  size or CPU matters).
- Personal or sensitive data is cached only with the same access controls as the source, and
  never in shared L1 across tenants without the tenant in the key.

**Stampede protection** ([ADR backend-022](022-thundering-herd.md))

- Concurrent misses for the same key within an instance are collapsed with
  `golang.org/x/sync/singleflight` (golang-050).
- For very hot keys across instances: refresh-ahead or probabilistic early expiration; a short
  Redis lock (`SET NX PX`) MAY be used for expensive recomputation.

**Invalidation**

- Writes delete affected keys **after the transaction commits** (or via an outbox/CDC consumer for
  cross-service caches). Deleting is preferred over updating to avoid racing writers.
- Group invalidation uses versioned namespaces (bump `catalog:version`, keys embed it) or
  explicit tag sets maintained alongside keys. `KEYS` is forbidden; `SCAN` only in offline tools.

**Failure handling**

- Cache errors are logged at `WARN` (sampled) and counted; the request proceeds against the
  source. Redis calls have short timeouts (≤ 50–100 ms) and a circuit breaker
  ([ADR backend-008](008-use-circuit-breaker.md)) so a sick Redis does not add latency to every
  request.
- Serving stale data when the source is down is an explicit, per-use-case decision (stale-on-error
  with a max staleness), not a default.

**Batching**

- Multi-key reads use `MGET` for hits and load misses in one batched source query; request-scoped
  batching uses the dataloader pattern (golang-031).

**Observability**

- `cache_requests_total{cache, result}` with `result` ∈ `hit`, `miss`, `error`;
  `cache_load_duration_seconds{cache}`. Hit ratio per cache is on the service dashboard; L1 size
  and evictions are exported.

### Cache-aside with singleflight

```go
package cache

var ErrNotFound = errors.New("not found")

type Cache[T any] struct {
    rdb     *redis.Client
    prefix  string        // "<env>:<service>:<entity>:v<N>"
    ttl     time.Duration
    negTTL  time.Duration
    group   singleflight.Group
    metrics *Metrics
}

type entry[T any] struct {
    Value T    `json:"v"`
    Found bool `json:"f"`
}

func (c *Cache[T]) key(id string) string { return c.prefix + ":" + id }

func (c *Cache[T]) jitter(d time.Duration) time.Duration {
    return d + time.Duration(rand.Int64N(int64(d)/5)) - d/10 // ±10 %
}

// Get returns the cached value or loads it, collapsing concurrent misses.
func (c *Cache[T]) Get(ctx context.Context, id string, load func(context.Context) (T, error)) (T, error) {
    var zero T
    k := c.key(id)

    raw, err := c.rdb.Get(ctx, k).Bytes()
    switch {
    case err == nil:
        var e entry[T]
        if jsonErr := json.Unmarshal(raw, &e); jsonErr == nil {
            c.metrics.hit(c.prefix)
            if !e.Found {
                return zero, ErrNotFound
            }
            return e.Value, nil
        }
    case errors.Is(err, redis.Nil):
        c.metrics.miss(c.prefix)
    default:
        c.metrics.err(c.prefix) // degrade to source
    }

    v, err, _ := c.group.Do(k, func() (any, error) {
        val, err := load(ctx)
        found := err == nil
        if err != nil && !errors.Is(err, ErrNotFound) {
            return zero, err // do not cache unexpected errors
        }
        ttl := c.ttl
        if !found {
            ttl = c.negTTL
        }
        if b, mErr := json.Marshal(entry[T]{Value: val, Found: found}); mErr == nil {
            _ = c.rdb.Set(ctx, k, b, c.jitter(ttl)).Err() // best effort
        }
        if !found {
            return zero, ErrNotFound
        }
        return val, nil
    })
    if err != nil {
        return zero, err
    }
    return v.(T), nil
}

// Invalidate is called after the source transaction commits.
func (c *Cache[T]) Invalidate(ctx context.Context, ids ...string) error {
    keys := make([]string, len(ids))
    for i, id := range ids {
        keys[i] = c.key(id)
    }
    return c.rdb.Del(ctx, keys...).Err()
}
```

Note: the shared `load` runs with the first caller's `ctx`; for loads that should survive one
caller's cancellation, use `context.WithoutCancel(ctx)` plus a timeout inside `load`.

### Usage

```go
products := cache.New[Product](rdb, "prod:catalog:product:v2", 10*time.Minute, 30*time.Second, m)

p, err := products.Get(ctx, id, func(ctx context.Context) (Product, error) {
    return repo.FindProduct(ctx, id) // returns cache.ErrNotFound (wrapped) when missing
})

// write path
if err := repo.UpdateProduct(ctx, p); err != nil { return err }
if err := products.Invalidate(ctx, p.ID); err != nil {
    logger.WarnContext(ctx, "cache invalidation failed", slog.String("product_id", p.ID), slog.Any("error", err))
}
```

### Bounded L1

For an in-process tier use a size-bounded LRU with TTL (e.g. `github.com/hashicorp/golang-lru/v2/expirable`)
in front of `Cache[T]`; never an unbounded `map`/`sync.Map`. L1 entries are not invalidated
across instances, so L1 TTL is the staleness bound.

### Configuration

Redis address, pool size and default TTLs are part of the service's typed config
([ADR backend-010](010-config.md)); the Redis password is a secret injected from the secret
manager.

## Consequences

### Positive

- Lower latency and database load with predictable staleness bounds.
- Stampedes and synchronized expiry are mitigated by default.
- Cache outages degrade performance, not correctness or availability.
- Accurate hit/miss metrics make cache value measurable.

### Negative / Trade-offs

- Stale reads up to the TTL (or L1 TTL) are possible; not suitable for strongly consistent reads.
- Invalidation must be wired into every write path; missing one causes stale data until expiry.
- Extra infrastructure (Redis) and per-cache tuning.

## Alternatives Considered

- **No cache, scale the database**: simpler consistency, higher cost and latency.
- **Write-behind for writes**: rejected for source-of-truth data due to data loss on crash.
- **Update-on-write instead of delete-on-write**: racing writers can leave older values cached.
- **Hand-rolled in-flight maps**: replaced by `singleflight`.

## References

- [Marc Brooker: Caches, modes and unstable systems](https://brooker.co.za/blog/2021/08/27/caches.html)
- [AWS: Database caching strategies using Redis](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)
- [`golang.org/x/sync/singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [go-redis v9](https://github.com/redis/go-redis)
