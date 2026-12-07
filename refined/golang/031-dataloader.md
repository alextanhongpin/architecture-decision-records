# ADR golang-031: DataLoader for Batching and De-duplicating Loads

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-069](069-dataloader-external-cache.md) (shared external cache), [ADR golang-045](045-batching.md), [ADR golang-050](050-singleflight.md), [ADR golang-007](007-timeouts.md)

## Context

Resolvers and handlers that load related data one item at a time cause the N+1 problem: listing 50
posts triggers 50 `SELECT ... WHERE id = $1` calls for authors. This is common in GraphQL resolvers
and in REST handlers that compose responses concurrently. A DataLoader collects individual
`Load(key)` calls made within a short window, issues one batch query, and caches results for the
rest of the request.

The original ADR's implementation had issues: it started a ticker goroutine per loader that could
outlive the request, executed the batch while holding the batch mutex, mapped results back to keys
only by position (fragile when the store omits missing rows), and `LoadMany` spawned a goroutine
per key. Its later notes (lazy start, idle timeout, manual flush, plain-cache fallback, pointer
sharing) are kept as rules below.

## Decision

We use one generic `dataloader` package. A loader is created **per request** (or per job) and
batches calls to a `BatchFunc` that returns a **map keyed by K**; results are cached for the
loader's lifetime. Cross-request sharing with Redis is covered by
[ADR golang-069](069-dataloader-external-cache.md).

Rules:

- **Scope:** per request; never share a request loader across users (data leakage and unbounded
  growth). Store loaders in the request context or a request-scoped struct.
- **BatchFunc contract:** `func(ctx, keys []K) (map[K]V, error)`. Keys absent from the map resolve to
  `ErrNotFound` for that key; a returned error fails every key in the batch. The batch query uses
  `WHERE id = ANY($1)`.
- **Dispatch:** a batch is dispatched when it reaches `MaxBatch` (default 100) or after `Wait`
  (default 2ms) from the first queued key, whichever comes first. Callers that know all keys up front
  call `LoadMany` (a single batch) or `Flush` to dispatch immediately.
- **Lazy start, no idle goroutines:** the timer starts with the first queued key and no goroutine
  exists while the queue is empty, so an unused loader costs nothing and nothing outlives the
  request.
- **Execution outside locks:** the queue is swapped under the mutex; the batch runs without holding
  it.
- **Context:** the batch runs with a context detached from any single caller's cancellation
  (`context.WithoutCancel`) but bounded by a timeout ([ADR golang-007](007-timeouts.md)), so one
  cancelled caller does not fail others; each `Load` still returns early on its own `ctx.Done()`.
- **Cache semantics:** successful values and `ErrNotFound` are cached for the loader's lifetime;
  other errors are not cached. `Prime(k, v)` and `Clear(k)` exist for writes within the request.
- **Shared values:** cached pointer values are shared among callers; callers that mutate must
  clone first (or the loader stores values, not pointers).
- **Metrics:** batch size histogram and cache hit ratio via hooks
  ([ADR golang-030](030-events-library.md)).
- For de-duplicating identical concurrent calls without batching, use `singleflight`
  ([ADR golang-050](050-singleflight.md)).

### Implementation (essential)

```go
package dataloader

var ErrNotFound = errors.New("dataloader: not found")

type BatchFunc[K comparable, V any] func(ctx context.Context, keys []K) (map[K]V, error)

type result[V any] struct {
	val V
	err error
}

type Loader[K comparable, V any] struct {
	Fetch    BatchFunc[K, V]
	MaxBatch int           // default 100
	Wait     time.Duration // default 2ms
	Timeout  time.Duration // default 5s

	mu      sync.Mutex
	cache   map[K]*call[V]
	pending []K
	timer   *time.Timer
}

type call[V any] struct {
	done chan struct{}
	res  result[V]
}

func (l *Loader[K, V]) Load(ctx context.Context, k K) (V, error) {
	l.mu.Lock()
	if l.cache == nil {
		l.cache = make(map[K]*call[V])
	}
	c, ok := l.cache[k]
	if !ok {
		c = &call[V]{done: make(chan struct{})}
		l.cache[k] = c
		l.pending = append(l.pending, k)
		switch {
		case len(l.pending) >= cmp.Or(l.MaxBatch, 100):
			l.dispatchLocked()
		case l.timer == nil:
			l.timer = time.AfterFunc(cmp.Or(l.Wait, 2*time.Millisecond), l.Flush)
		}
	}
	l.mu.Unlock()

	select {
	case <-c.done:
		return c.res.val, c.res.err
	case <-ctx.Done():
		var zero V
		return zero, ctx.Err()
	}
}

// Flush dispatches queued keys immediately.
func (l *Loader[K, V]) Flush() {
	l.mu.Lock()
	l.dispatchLocked()
	l.mu.Unlock()
}

func (l *Loader[K, V]) dispatchLocked() {
	if l.timer != nil {
		l.timer.Stop()
		l.timer = nil
	}
	if len(l.pending) == 0 {
		return
	}
	keys := l.pending
	l.pending = nil
	calls := make([]*call[V], len(keys))
	for i, k := range keys {
		calls[i] = l.cache[k]
	}
	go l.run(keys, calls) // runs without holding l.mu
}

func (l *Loader[K, V]) run(keys []K, calls []*call[V]) {
	ctx, cancel := context.WithTimeout(context.Background(), cmp.Or(l.Timeout, 5*time.Second))
	defer cancel()
	vals, err := l.Fetch(ctx, keys)

	l.mu.Lock()
	defer l.mu.Unlock()
	for i, k := range keys {
		c := calls[i]
		v, ok := vals[k]
		switch {
		case err != nil:
			c.res.err = err
			delete(l.cache, k) // do not cache transient errors
		case !ok:
			c.res.err = fmt.Errorf("%w: %v", ErrNotFound, k)
		default:
			c.res.val = v
		}
		close(c.done)
	}
}
```

The production package uses the request context's values (for tracing) via
`context.WithoutCancel(firstCallerCtx)` instead of `context.Background()`.

### Usage

```go
func (r *PostResolver) Author(ctx context.Context, p *Post) (*User, error) {
	return loaders.From(ctx).Users.Load(ctx, p.AuthorID)
}

// per-request setup in middleware
users := &dataloader.Loader[string, *User]{
	Fetch: func(ctx context.Context, ids []string) (map[string]*User, error) {
		return repo.GetByIDs(ctx, ids) // SELECT ... WHERE id = ANY($1)
	},
}
```

### Testing

Tests assert that N concurrent `Load` calls produce one `Fetch` with de-duplicated keys, that missing
keys return `ErrNotFound`, that a batch error fails all callers without being cached, that a
cancelled caller does not affect others, and that no goroutines remain afterwards (`goleak`).

## Consequences

### Positive
- Eliminates N+1 queries transparently; resolvers stay simple.
- Per-request scope avoids stale data and cross-user leakage.
- No background goroutines when idle.

### Negative / Trade-offs
- Adds a few milliseconds of batching delay to the first load.
- Per-request caches do not help across requests (see ADR golang-069).
- Shared pointer values require care.

## Alternatives Considered
- **Hand-written `IN` queries per handler** — efficient but duplicated and hard with concurrent
  resolvers.
- **Third-party `graph-gophers/dataloader`** — acceptable; our package keeps the map-based contract
  and context rules above.

## References
- [graphql/dataloader](https://github.com/graphql/dataloader)
