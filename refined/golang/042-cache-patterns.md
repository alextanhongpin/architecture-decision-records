# ADR golang-042: Cache Patterns and Anti-Patterns

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-050](050-singleflight.md), [ADR golang-044](044-local-vs-remote-state.md), [ADR golang-031](031-dataloader.md), [ADR golang-029](029-ttl.md), [ADR backend-035](../backend/035-redis-naming.md), [ADR backend-018](../backend/018-cache.md), [ADR backend-022](../backend/022-thundering-herd.md)

## Context

Caching cuts latency and database load but brings its own failure modes:

- **Cache penetration** – requests for keys that do not exist anywhere (often malicious) always miss
  and always hit the database.
- **Cache stampede** (thundering herd) – many concurrent requests miss the same hot key and all
  rebuild it at once.
- **Cache avalanche** – many keys expire at the same moment (e.g. all written with the same TTL at
  deploy time), and the database absorbs the whole load.
- **Unbounded growth** – keys without TTL or in-process maps without eviction.
- **Staleness** – cached data diverges from the source of truth after writes.

Earlier versions of this ADR also carried a large framework built on the deprecated
`github.com/go-redis/redis/v8`, cleared caches with `KEYS`, and swallowed errors with `fmt.Printf`.

## Decision

We use **cache-aside (read-through on miss)** as the default pattern, behind a small typed interface,
backed by Redis via `github.com/redis/go-redis/v9`, with the protections below applied by default.

Rules:

1. **Interface.** Application code depends on a small typed interface, not on Redis:

   ```go
   package cache

   var ErrNotFound = errors.New("cache: not found")

   type Cache[T any] interface {
       Get(ctx context.Context, key string) (T, error) // ErrNotFound on miss
       Set(ctx context.Context, key string, v T, ttl time.Duration) error
       Delete(ctx context.Context, keys ...string) error
   }
   ```

   One sentinel (`ErrNotFound`) represents a miss; `redis.Nil` never leaks out of the adapter.
2. **Keys.** Keys MUST follow `<env>:<service>:<entity>:<id>[:<attr>]`
   ([ADR backend-035](../backend/035-redis-naming.md)), e.g. `prod:user-svc:user:42:profile`, and
   be built by one helper per entity.
3. **TTL.** Every key MUST have a TTL. TTLs MUST include random jitter (e.g. ±10%) to prevent
   avalanches.
4. **Stampede.** Rebuilding a missed key MUST be deduplicated with singleflight
   ([ADR golang-050](050-singleflight.md)): in-process with `golang.org/x/sync/singleflight`,
   and with the distributed variant for very hot keys shared by many instances.
5. **Penetration.** Misses at the source MUST be cached as negative entries with a short TTL (e.g.
   30–60s). For large ID spaces under attack, a Bloom filter populated from the *source of truth*
   (all existing IDs) MAY reject unknown keys before touching cache or database.
6. **Writes.** On update/delete, write to the database first, then **delete** the cache key (do not
   update it in place). Never cache inside an open transaction.
7. **Failure.** A cache error MUST NOT fail the request: fall back to the source, and log the error
   once with `slog` at warn level ([ADR golang-061](061-fallback-pattern.md)). Cache writes on the
   read path use a short timeout derived from the request context
   (`context.WithoutCancel` + timeout) instead of untracked `go func()`.
8. **Bulk operations.** Use `MGET` or pipelines for batches; use `SCAN` (never `KEYS`) for maintenance
   jobs; prefer versioned key prefixes over mass deletion to invalidate a whole namespace.
9. **Multi-level.** An in-process L1 cache (bounded, with eviction and a TTL much shorter than L2) in
   front of Redis (L2) MAY be used for very hot, read-mostly data, accepting per-instance staleness
   up to the L1 TTL ([ADR golang-044](044-local-vs-remote-state.md)). L1 expiry follows
   [ADR golang-029](029-ttl.md).
10. **Warming.** Proactive warming MAY be used for known-hot keys after deploys, loading in batches
    ([ADR golang-031](031-dataloader.md)) and respecting the same TTL and jitter rules.
11. **Observability.** Expose hit, miss, negative-hit and error counters per cache.

### Read path

```go
type Loader[T any] struct {
    Cache    Cache[T]
    Group    singleflight.Group
    TTL      time.Duration
    NegTTL   time.Duration
    Logger   *slog.Logger
}

var errNegative = errors.New("cache: negative entry")

func (l *Loader[T]) Get(ctx context.Context, key string, load func(context.Context) (T, error)) (T, error) {
    v, err := l.Cache.Get(ctx, key)
    switch {
    case err == nil:
        return v, nil
    case !errors.Is(err, ErrNotFound):
        l.Logger.WarnContext(ctx, "cache get failed", "key", key, "error", err)
    }

    res, err, _ := l.Group.Do(key, func() (any, error) {
        // Detach from the first caller's cancellation; keep a bound on the work.
        ctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 5*time.Second)
        defer cancel()

        v, err := load(ctx)
        if errors.Is(err, ErrSourceNotFound) {
            _ = l.Cache.Set(ctx, key+":neg", v, jitter(l.NegTTL))
            return v, err
        }
        if err != nil {
            return v, err
        }
        if err := l.Cache.Set(ctx, key, v, jitter(l.TTL)); err != nil {
            l.Logger.WarnContext(ctx, "cache set failed", "key", key, "error", err)
        }
        return v, nil
    })
    if err != nil {
        var zero T
        return zero, err
    }
    return res.(T), nil
}

func jitter(d time.Duration) time.Duration {
    delta := int64(d) / 10
    return d + time.Duration(rand.Int64N(2*delta+1)-delta) // math/rand/v2
}
```

(For brevity the negative-entry lookup before `Group.Do` is omitted; it checks `key+":neg"` and
returns `ErrSourceNotFound` on hit.)

## Consequences

### Positive

- Lower latency and database load with stampede, avalanche and penetration protection by default.
- Cache outages degrade performance, not availability.
- Consistent key names make Redis debugging and memory analysis straightforward.

### Negative / Trade-offs

- Stale reads are possible between a write and the key deletion, and for up to the L1 TTL.
- Negative caching delays visibility of newly created entities by up to the negative TTL.
- More moving parts: singleflight, jitter, negative entries and metrics need testing (use
  `miniredis` or a real Redis via testcontainers).

## Alternatives Considered

- **Write-through / write-behind caching:** more consistent reads but couples every write path to
  the cache; reserved for specific cases.
- **Updating cache entries on write instead of deleting:** rejected; concurrent writers can leave the
  older value in cache.
- **Generic framework with many cache types (typed, protected, multi-level, warmer):** rejected as the
  default; compose the small interface instead.

## References

- [Cache-Aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [`golang.org/x/sync/singleflight`](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [go-redis v9](https://github.com/redis/go-redis)
