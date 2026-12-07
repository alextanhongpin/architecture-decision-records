# ADR golang-069: DataLoader With an External Cache

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-031](031-dataloader.md) (DataLoader, owner), [ADR golang-042](042-cache-patterns.md), [ADR golang-070](070-background.md), [ADR golang-068](068-pipeline.md), [ADR backend-035](../backend/035-redis-naming.md)

## Context

[ADR golang-031](031-dataloader.md) batches and de-duplicates loads *within a request* using an
in-memory, per-request cache. Many hot lookups (users, products, configs) are requested by
many requests at once, and their results stay valid much longer than one request. We want to
de-duplicate and batch those loads **across** concurrent requests and serve them from a shared
Redis cache, so the database sees one `WHERE id IN (...)` for the keys that are actually
missing.

The original ADR was a one-line stub. The design below develops it, using the approaches
sketched in the background processing note (ADR golang-070):

1. A single batch function does `MGET` from the cache, then loads the misses from the
   database. This is simple, but when the hit rate is high the database batches are tiny.
2. Two batching stages: cache lookups are batched, misses are forwarded to a separate DB
   batcher that collects keys across many cache batches. This produces larger DB batches.

## Decision

Long-lived, shared lookups go through a **two-stage loader**: a cache batcher (`MGET`) feeds
its misses into a DB batcher (`IN (...)` query), which writes results and negative entries
back to Redis. Callers use the same `Load(ctx, key)` API as the per-request DataLoader.

Rules:

- **Two stages.** Stage 1 batches keys (e.g. up to 1000 or 16 ms), issues one `MGET`, resolves
  hits and forwards misses. Stage 2 batches misses (smaller, e.g. 100 or 16 ms), runs one
  bulk query, resolves waiters and writes results to the cache. When the hit rate is
  low, or there are few callers, the single-function variant is acceptable.
- **De-duplication.** Concurrent `Load` calls for the same key share one in-flight result
  (a waiter list per key, or `singleflight`). A key appears at most once per batch.
- **Negative caching.** Keys not found in the database are cached as a "not found" marker with
  a shorter TTL (e.g. half the positive TTL). This prevents cache penetration. A hit on the
  marker resolves to the domain `ErrNotFound`.
- **Keys and TTL.** Cache keys follow `<env>:<service>:<entity>:<id>`, and every entry has a
  TTL. `MSET` cannot set TTLs, so writes use a pipeline of `SET key value EX ttl`.
- **Failure handling.** If Redis fails, stage 1 forwards all keys to stage 2 (degraded, but
  correct). If the database fails, all waiters in that batch receive the error. Errors are not
  cached.
- **Context.** `Load` honors the caller's context while waiting. Batches run with their own
  deadline (ADR golang-007), so one cancelled caller doesn't fail the others.
- **Consistency.** Writers delete or overwrite the cache key after committing. The cache is
  read-through only, and stale reads are bounded by the TTL. Data that must be strongly
  consistent MUST NOT use this loader.
- **Lifecycle.** The loader is a long-lived singleton built in the container. It is stopped
  during graceful shutdown, and pending batches are flushed.

Batch-function sketch (stage wiring uses the `Batch`/`Map` stages from ADR golang-068):

```go
var notFound = []byte("\x00nf") // negative-cache marker

func (l *Loader[V]) cacheBatch(ctx context.Context, keys []string) {
	vals, err := l.Redis.MGet(ctx, l.cacheKeys(keys)...).Result()
	if err != nil {
		slog.WarnContext(ctx, "loader cache unavailable", "entity", l.Entity, "error", err)
		l.misses <- keys
		return
	}
	var misses []string
	for i, k := range keys {
		switch raw := vals[i].(type) {
		case nil:
			misses = append(misses, k)
		case string:
			if raw == string(notFound) {
				l.resolve(k, *new(V), ErrNotFound)
				continue
			}
			var v V
			if err := json.Unmarshal([]byte(raw), &v); err != nil {
				misses = append(misses, k) // treat corrupt entries as misses
				continue
			}
			l.resolve(k, v, nil)
		}
	}
	if len(misses) > 0 {
		l.misses <- misses
	}
}

func (l *Loader[V]) dbBatch(ctx context.Context, keys []string) {
	found, err := l.Fetch(ctx, keys) // map[string]V via WHERE id = ANY($1)
	if err != nil {
		for _, k := range keys {
			l.resolve(k, *new(V), err)
		}
		return
	}
	pipe := l.Redis.Pipeline()
	for _, k := range keys {
		if v, ok := found[k]; ok {
			b, _ := json.Marshal(v)
			pipe.Set(ctx, l.cacheKey(k), b, l.TTL)
			l.resolve(k, v, nil)
		} else {
			pipe.Set(ctx, l.cacheKey(k), notFound, l.TTL/2)
			l.resolve(k, *new(V), ErrNotFound)
		}
	}
	if _, err := pipe.Exec(ctx); err != nil {
		slog.WarnContext(ctx, "loader cache write failed", "entity", l.Entity, "error", err)
	}
}
```

## Consequences

### Positive
- Database load for hot keys drops to one bulk query per batch window across all requests.
- Negative caching protects the database from repeated lookups of missing keys.
- Callers keep the familiar `Load` API.

### Negative / Trade-offs
- Each load waits up to one batch window (milliseconds) for its batch to fill.
- Reads are stale for up to the TTL. Invalidation discipline is required on writes.
- The loader is more complex than a per-request DataLoader. Use it only for measured hot paths.

## Alternatives Considered
- **Per-request DataLoader only** (ADR golang-031): it doesn't share work across requests.
- **Cache-aside per key** (`GET`, then query on miss): N round-trips and no batching.
- **Single-stage cache + DB batch function:** simpler, and acceptable when the hit rate is low.
