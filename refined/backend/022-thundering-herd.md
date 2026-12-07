# ADR backend-022: Thundering Herd Mitigation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-018](018-cache.md) (caching), [ADR golang-042](../golang/042-cache-patterns.md) (cache stampede, TTL jitter), [ADR golang-050](../golang/050-singleflight.md) (singleflight), [ADR backend-004](004-use-rate-limiting.md) (rate limiting), [ADR backend-008](008-use-circuit-breaker.md) (circuit breaker), [ADR backend-019](019-request-rate.md) (weighted request budget), [ADR backend-023](023-metastability.md) (retry budgets), [ADR golang-027](../golang/027-retry-mechanism.md) (retries)

## Context

A thundering herd happens when many clients hit the same resource at the same moment:

1. **Cache expiry** — a hot key expires and every request recomputes it (stampede); many keys
   written with the same TTL expire together (avalanche).
2. **Recovery** — a service or database comes back and every waiting client reconnects and retries
   at once.
3. **Synchronized clients** — cron jobs at `:00`, mobile apps waking on a push, retries with
   identical backoff.

The spike overloads the resource, most requests fail, failures trigger retries, and the system can
stay down long after the original cause is gone (see backend-023).

The original ADR collected many techniques but re-implemented library code (a custom singleflight
and circuit breaker), returned `interface{}`, leaked HTTP response bodies when retrying, retried
`429` without honoring `Retry-After`, ran an unbounded goroutine per queued request, and read
load-shedder fields from many goroutines without synchronization.

## Decision

We defend in layers. Each layer has one owner ADR; this ADR states which layers are mandatory and
how they fit together.

### 1. Coalesce identical work (mandatory for cache rebuilds)

- In-process, concurrent misses for the same key are deduplicated with
  `golang.org/x/sync/singleflight` (ADR golang-050). We do not maintain our own implementation.
- Across instances, rebuilding very hot keys MAY take a short Redis lock (`SET NX PX`, key
  `<env>:<service>:lock:<entity>-<id>`, ADR backend-035); losers serve stale data or wait briefly.
- Singleflight calls use the caller's context via `DoChan` so a waiting request can still time out.

```go
var group singleflight.Group

func (c *ProductCache) Get(ctx context.Context, id string) (Product, error) {
	if p, err := c.cache.Get(ctx, c.keys.Key("product", id)); err == nil {
		return p, nil
	}
	ch := group.DoChan(id, func() (any, error) {
		// Detached from the first caller's cancellation, bounded by its own timeout.
		ctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 2*time.Second)
		defer cancel()
		p, err := c.repo.Get(ctx, id)
		if err != nil {
			return Product{}, err
		}
		c.cache.Set(ctx, c.keys.Key("product", id), p, jitter(10*time.Minute, 0.1))
		return p, nil
	})
	select {
	case res := <-ch:
		if res.Err != nil {
			return Product{}, res.Err
		}
		return res.Val.(Product), nil
	case <-ctx.Done():
		return Product{}, ctx.Err()
	}
}
```

### 2. Desynchronize expiry and schedules (mandatory)

- Every TTL has random jitter (±10% by default), see golang-042.
- Hot keys MAY be refreshed ahead of expiry (refresh-ahead / probabilistic early expiration),
  see backend-018.
- Scheduled jobs use a random offset instead of `:00`; clients poll with jitter.

```go
func jitter(d time.Duration, frac float64) time.Duration {
	delta := (rand.Float64()*2 - 1) * frac * float64(d) // math/rand/v2
	return d + time.Duration(delta)
}
```

### 3. Retry politely (mandatory for every client we write)

- Exponential backoff with **full jitter**, capped, with a maximum number of attempts
  (ADR golang-027), and bounded by a retry budget (ADR backend-023).
- Retry only idempotent requests, and only on network errors, `408`, `502`, `503`, `504`.
  `429` and `503` with `Retry-After` wait at least that long. Other `4xx` and `500` are not retried.
- Close the previous response body before retrying; requests with bodies use `GetBody`.
- Outbound calls are wrapped in the circuit breaker of backend-008, so a recovering dependency
  receives trickle traffic (half-open) instead of the full backlog.

```go
func backoff(attempt int, base, max time.Duration) time.Duration {
	d := min(base<<attempt, max)
	return time.Duration(rand.Int64N(int64(d))) // full jitter
}

func retryAfter(resp *http.Response) (time.Duration, bool) {
	if resp == nil {
		return 0, false
	}
	if s, err := strconv.Atoi(resp.Header.Get("Retry-After")); err == nil {
		return time.Duration(s) * time.Second, true
	}
	return 0, false
}
```

### 4. Shed load at the server (mandatory for public services)

- Each service has a **concurrency limit** (in-flight requests) per instance. Requests above it
  are rejected immediately with `503 SERVICE_UNAVAILABLE` and `Retry-After` rather than queued
  without bound. A small bounded queue with a short timeout MAY absorb micro-bursts.
- Requests carry a priority (for example health checks and paid/critical traffic high, batch and
  prefetch low). Under pressure, low priority is shed first.
- The shedding signal is in-flight count plus the weighted error ratio / latency of backend-019.
- Per-client limits remain in backend-004 (`429`).

```go
type Shedder struct {
	inFlight atomic.Int64
	limit    int64
}

func (s *Shedder) Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		limit := s.limit
		if priority(r) == low {
			limit = s.limit * 8 / 10 // keep 20% headroom for important traffic
		}
		if s.inFlight.Add(1) > limit {
			s.inFlight.Add(-1)
			w.Header().Set("Retry-After", "1")
			response.Fail(w, r, http.StatusServiceUnavailable, "SERVICE_UNAVAILABLE",
				"Server is overloaded, retry later", nil)
			return
		}
		defer s.inFlight.Add(-1)
		next.ServeHTTP(w, r)
	})
}
```

### 5. Ramp up after recovery (recommended)

- After an outage, re-admit traffic gradually: increase the admitted percentage of users in steps
  (stable hashing of the user ID so the same users stay in), optionally paid users first.
- Connection pools open connections gradually (`SetMaxOpenConns`, warm-up) instead of all at once.
- Readiness (`/readyz`, ADR backend-005) only turns green after caches are warm enough.

```go
func admitted(userID string, percent uint32) bool {
	h := fnv.New32a()
	h.Write([]byte(userID))
	return h.Sum32()%100 < percent
}
```

### Monitoring

- `cache_requests_total{result="miss"}` rate for hot keys, singleflight shared-call ratio.
- Shed requests: `http_requests_total{status_code="503"}` and a `load_shed_total{priority}` counter.
- Retry volume from clients (`http_client_retries_total`) relative to requests.
- Alert when shedding persists for more than a few minutes; that is a capacity problem, not a spike.

## Consequences

### Positive

- Spikes are absorbed or rejected cheaply instead of cascading.
- Recovering dependencies are not knocked over again by retries.
- Well-known libraries replace hand-written concurrency primitives.

### Negative / Trade-offs

- Some users see `503` or stale data during spikes.
- Concurrency limits and priorities need tuning per service.
- Ramp-up and priority logic add operational knobs that must be documented in runbooks.

## Alternatives Considered

- **Only autoscaling** — too slow for second-scale spikes and expensive. Complementary, not a fix.
- **Unbounded queues** — hide overload until memory or latency explodes. Rejected.
- **Custom singleflight / circuit breaker** (original) — duplicated maintained libraries. Rejected.

## References

- [AWS Builders' Library — Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [AWS Architecture Blog — Exponential backoff and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
