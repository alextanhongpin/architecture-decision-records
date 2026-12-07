# ADR backend-004: Rate Limiting

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-008](008-use-circuit-breaker.md) (error-based protection), [ADR backend-009](009-resiliency.md), [ADR backend-035](035-redis-naming.md) (Redis keys), [ADR backend-025](025-json-response.md) (error envelope); database-018 and golang-047 (rate limit) align with this ADR

## Context

Without limits, a single client (buggy, greedy or malicious) can exhaust CPU, connections or
third-party quotas and take a service down for everyone. Limits are also a business control: we
cap things like transactions per day, GMV per merchant, bytes transferred or calls to a paid API.

Forces:

- **Uncontrolled vs controlled operations.** Inbound requests arrive whenever clients send them;
  we can only accept or reject. Outbound calls and batch jobs are under our control; we can delay
  them until capacity is available.
- **Window boundary bursts.** A naive fixed window of "5/second" allows 10 requests in a few
  milliseconds around a boundary.
- **Distribution.** Services run many replicas; a per-process limit multiplies by replica count.
- **Disclosure.** Telling clients their remaining quota helps well-behaved clients but also helps
  attackers tune brute-force attempts.

The original ADR listed five algorithms as equally "the decision", contained several playground
implementations (one token bucket truncated elapsed time to whole seconds and never refilled for
sub-second traffic), recommended both "return only `Retry-After`" and full `X-RateLimit-*`
headers, and both used an error-rate limiter and said error limiting belongs to the circuit
breaker. This revision resolves those points.

## Decision

We rate-limit every public endpoint and every call to a quota-bound dependency. **GCRA (a token
bucket expressed as a "theoretical arrival time") is the default algorithm**; distributed limits
are enforced atomically in Redis; rejected requests get `429 Too Many Requests` with
`Retry-After` and `RateLimit-*` headers.

### Rules

**Algorithm selection**

| Use case | Algorithm | Notes |
|---|---|---|
| Request rate limiting (default) | GCRA / token bucket | Smooth rate + explicit burst, O(1) state (one timestamp per key) |
| Calendar quotas (per day / month, e.g. "1,000 transfers per day") | Fixed window counter | Window aligned to the business period; boundary bursts are acceptable there |
| Rolling quotas that must not burst at boundaries | Sliding window counter (weighted previous + current window) | Two counters per key |
| Low-volume, exact audit-style limits | Sliding window log | Memory grows with limit; avoid for high traffic |

- Limits are configured with **rate** (`limit` per `period`) and **burst** (capacity) as separate
  parameters; capacity does not have to equal the per-period rate. A **minimum interval**
  between operations MAY be configured instead of burst for strictly paced work.
- Limits can be weighted: `AllowN(key, n)` consumes `n` units (bytes, GMV cents, items in a batch).

**Mode**

- Inbound / uncontrolled traffic MUST use *no-wait* mode: decide immediately, reject when over
  the limit. This is the default.
- Outbound / controlled work (API clients, batch jobs, crawlers) SHOULD use *wait* mode:
  block until a token is available, bounded by the caller's `ctx` deadline
  (`golang.org/x/time/rate` `Limiter.Wait(ctx)`).

**Scope and keys**

- Key by the most specific authenticated identity: API key / client ID, then user ID, then client
  IP as the fallback for anonymous traffic.
- Client IP is taken from `X-Forwarded-For` only when set by our own trusted proxies; otherwise
  `RemoteAddr`.
- Tiers (free / basic / premium) are expressed as different limit configs selected per key, not
  as separate code paths.
- Redis keys follow [ADR backend-035](035-redis-naming.md):
  `<env>:<service>:ratelimit:<limiter>:<id>` and always carry a TTL.

**Where state lives**

- Single-instance or per-process protection (e.g. outbound client throttling): in-memory, using
  `golang.org/x/time/rate` or the GCRA below, with periodic eviction of idle keys.
- Limits that must hold across replicas: Redis, evaluated atomically in one Lua script using
  Redis server time (no client clock skew).
- If Redis is unavailable: **fail open** for general API limits (fall back to a conservative
  per-instance limiter and alert), **fail closed** for security limits (login, OTP, password
  reset).

**HTTP response**

- Over-limit requests MUST receive `429` with `Retry-After` (seconds) and the standard error
  envelope ([ADR backend-025](025-json-response.md)) with code `RATE_LIMIT_EXCEEDED`.
- Responses from limited endpoints MUST include `RateLimit-Limit`, `RateLimit-Remaining` and
  `RateLimit-Reset` (IETF draft field names, no `X-` prefix). Exception: anti-abuse limiters
  (authentication, OTP, enumeration protection) send only `Retry-After`, so attackers cannot read
  the policy.
- Outbound clients MUST honor `Retry-After` from upstream `429`/`503` responses.

**Error limiting is not rate limiting**

- Stopping calls because a dependency is *failing* is the circuit breaker's job
  ([ADR backend-008](008-use-circuit-breaker.md)). Rate limiters count attempts, not errors.
- For batch jobs that need an *error budget* ("abort after ~10 failures out of 1,000"), an
  event-based error limiter is allowed: it increments only on failure, optionally decays over time
  (self-healing) or decrements on success (forgiving), and checks without incrementing.

**Rollout and operations**

- New limits ship in **shadow mode** first (evaluate and log/metric, never reject), then are
  enforced gradually by hash-based percentage of keys.
- Metrics: `ratelimit_decisions_total{limiter, decision}` (allowed / rejected / error). Never
  use the client key as a label (unbounded cardinality); log a sample of rejected keys instead.
- Start with conservative (generous) limits derived from observed traffic and tighten with data.

### In-process GCRA

```go
package ratelimit

// GCRA allows `burst` requests at once and then one request every `interval`.
type GCRA struct {
    mu       sync.Mutex
    interval time.Duration // period / limit
    burst    time.Duration // interval * burst
    tat      map[string]time.Time
    now      func() time.Time
}

func NewGCRA(limit int, period time.Duration, burst int) *GCRA {
    interval := period / time.Duration(limit)
    return &GCRA{
        interval: interval,
        burst:    interval * time.Duration(burst),
        tat:      make(map[string]time.Time),
        now:      time.Now,
    }
}

// AllowN reports whether n units are allowed and, if not, how long to wait.
func (g *GCRA) AllowN(key string, n int) (allowed bool, retryAfter time.Duration) {
    g.mu.Lock()
    defer g.mu.Unlock()

    now := g.now()
    tat := g.tat[key]
    if tat.Before(now) {
        tat = now
    }
    newTAT := tat.Add(g.interval * time.Duration(n))
    allowAt := newTAT.Add(-g.burst)
    if allowAt.After(now) {
        return false, allowAt.Sub(now)
    }
    g.tat[key] = newTAT
    return true, 0
}
```

A background ticker deletes keys whose `tat` is in the past (they are equivalent to a full
bucket), bounding memory.

### Distributed GCRA in Redis

```go
var gcraScript = redis.NewScript(`
local key      = KEYS[1]
local interval = tonumber(ARGV[1]) -- microseconds per unit
local burst    = tonumber(ARGV[2]) -- interval * burst, microseconds
local cost     = tonumber(ARGV[3])
local t        = redis.call('TIME')
local now      = tonumber(t[1]) * 1000000 + tonumber(t[2])

local tat = tonumber(redis.call('GET', key)) or now
if tat < now then tat = now end
local new_tat  = tat + interval * cost
local allow_at = new_tat - burst

if allow_at > now then
  return {0, 0, allow_at - now}                     -- rejected, remaining, retry-after us
end
redis.call('SET', key, new_tat, 'PX', math.ceil((new_tat - now) / 1000))
local remaining = math.floor((now + burst - new_tat) / interval)
return {1, remaining, 0}
`)

type Decision struct {
    Allowed    bool
    Remaining  int64
    RetryAfter time.Duration
}

func (l *RedisGCRA) AllowN(ctx context.Context, id string, n int) (Decision, error) {
    key := fmt.Sprintf("%s:%s:ratelimit:%s:%s", l.env, l.service, l.name, id)
    res, err := gcraScript.Run(ctx, l.rdb, []string{key},
        l.interval.Microseconds(), l.burst.Microseconds(), n).Int64Slice()
    if err != nil {
        return Decision{}, fmt.Errorf("ratelimit %s: %w", l.name, err)
    }
    return Decision{
        Allowed:    res[0] == 1,
        Remaining:  res[1],
        RetryAfter: time.Duration(res[2]) * time.Microsecond,
    }, nil
}
```

(`redis` is `github.com/redis/go-redis/v9`.)

### HTTP middleware

```go
func Middleware(l *RedisGCRA, keyFn func(*http.Request) string, limit int, logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            d, err := l.AllowN(r.Context(), keyFn(r), 1)
            if err != nil {
                // Fail open for general API limits; the fallback limiter is omitted here.
                logger.WarnContext(r.Context(), "rate limiter unavailable", slog.Any("error", err))
                next.ServeHTTP(w, r)
                return
            }
            w.Header().Set("RateLimit-Limit", strconv.Itoa(limit))
            w.Header().Set("RateLimit-Remaining", strconv.FormatInt(max(d.Remaining, 0), 10))
            if !d.Allowed {
                secs := int(math.Ceil(d.RetryAfter.Seconds()))
                w.Header().Set("Retry-After", strconv.Itoa(secs))
                w.Header().Set("RateLimit-Reset", strconv.Itoa(secs))
                httpx.WriteError(w, r, http.StatusTooManyRequests,
                    "RATE_LIMIT_EXCEEDED", "Too many requests, retry later")
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

`httpx.WriteError` writes the standard envelope including `meta.requestId`
([ADR backend-002](002-correlation-id.md)).

### Error-budget limiter for batch jobs (fail fast with decay)

```go
// ErrorBudget stops a job when the decayed failure score reaches limit.
// Not safe for concurrent use; wrap in a mutex if shared.
type ErrorBudget struct {
    limit  float64
    score  float64
    period time.Duration // time for the score to decay fully
    last   time.Time
    now    func() time.Time
}

func (b *ErrorBudget) decay() {
    now := b.now()
    if !b.last.IsZero() {
        elapsed := min(now.Sub(b.last), b.period)
        b.score *= 1 - float64(elapsed)/float64(b.period)
    }
    b.last = now
}

func (b *ErrorBudget) Allow() bool { b.decay(); return b.score < b.limit }
func (b *ErrorBudget) Fail()       { b.decay(); b.score = min(b.score+1, b.limit+1) }
func (b *ErrorBudget) OK()         { b.decay(); b.score = max(b.score-0.5, 0) }
```

## Consequences

### Positive

- Protects availability and third-party quotas; one client cannot starve others.
- One default algorithm (GCRA) with O(1) state and explicit burst keeps reasoning simple.
- Standard headers let well-behaved clients back off precisely.
- Shadow mode and percentage rollout avoid surprise outages when introducing limits.

### Negative / Trade-offs

- Every limited request costs a Redis round trip for distributed limits.
- Fail-open means limits are not enforced during a Redis outage; fail-closed means a Redis outage
  blocks logins. We accept this split deliberately.
- Shared IPs (NAT, mobile carriers) can cause false positives for anonymous limits.
- Limits need tuning and periodic review as traffic changes.

## Alternatives Considered

- **Fixed window everywhere**: simplest, but allows 2x bursts at boundaries for request limits.
- **Sliding window log everywhere**: exact but memory grows with the limit.
- **Gateway-only limiting**: we do use gateway limits for coarse IP protection, but business
  limits (per merchant, per GMV) need application context.
- **Leaky bucket queueing for inbound traffic**: adds latency and memory under overload; we prefer
  fast rejection.

## References

- [RFC 6585 §4: 429 Too Many Requests](https://datatracker.ietf.org/doc/html/rfc6585#section-4)
- [IETF draft: RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- [GCRA explained (Brandur)](https://brandur.org/rate-limiting)
- [`golang.org/x/time/rate`](https://pkg.go.dev/golang.org/x/time/rate)
- [ID-based rate limiting (SlashID)](https://www.slashid.dev/blog/id-based-rate-limiting/)
