# ADR golang-095: Rate Limiting in Go

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Implements [ADR backend-004](../backend/004-use-rate-limiting.md) for Go services; related [ADR golang-051](051-dry-run.md), [ADR golang-061](061-fallback-pattern.md), [ADR backend-035](../backend/035-redis-naming.md), [ADR golang-018](018-errors-management.md). (Originally numbered golang-047, duplicate of `047-long-running-task-healthcheck`.)

## Context

Rate limiting protects our services from abuse and keeps resource usage fair. The original
draft explored several algorithms (fixed window, "fixed rate window", leaky bucket, token
bucket, GCRA) without settling on one, and concluded that a fixed window is enough to protect
an endpoint. That conflicts with [ADR backend-004](../backend/004-use-rate-limiting.md), which
makes token bucket / GCRA in Redis the default for distributed limits.

Forces we observed while comparing algorithms:

- **Fixed window** (`INCR` + `EXPIRE`) is cheap and gives useful values (limit, remaining,
  reset), but has no smoothing: a client can spend twice the limit across a window boundary.
  When windows are aligned to the wall clock (`floor(now/period)`), every key also expires at
  the same instant.
- **Smoothing** means spacing requests evenly: 5 req/s should allow one request every 200 ms,
  with an optional burst on top.
- **Leaky bucket** executes work at a fixed interval. For our own scheduled work a cron or a
  ticker does this already.
- **Token bucket / GCRA** give smoothing *and* burst, and GCRA needs only a single value per key
  (the theoretical arrival time, TAT), so there is no aligned expiry problem: each key's window
  starts at its own first request.
- There are two kinds of operations: **uncontrolled** (inbound requests, which we must
  *reject* when over the limit) and **controlled** (outbound calls and batch jobs, which we
  *delay* until allowed).

## Decision

Inbound, distributed limits use **GCRA in Redis**, run as one atomic Lua script per check.
A rejected request gets `429 Too Many Requests` with `Retry-After` and `RateLimit-*` headers.
Outbound or controlled work uses an in-process token bucket (`golang.org/x/time/rate`) that
**waits**. Fixed windows are only for coarse quotas.

Rules:

- Inbound API limits across replicas MUST use GCRA (or token bucket) state in Redis. In-memory
  limiters MUST NOT protect a horizontally scaled endpoint, because each replica would apply
  its own limit.
- The limiter key MUST follow the Redis naming convention
  `<env>:<service>:ratelimit:<policy>:<subject>` (subject = user ID, API key or client IP).
  The key MUST have a TTL, which the script sets to the time until the bucket is full again.
- The script MUST use Redis server time (`TIME`), not the app clock, so skew between replicas
  does not matter.
- On rejection we MUST respond `429` with the standard error envelope and code `RATE_LIMITED`.
  We MUST set `Retry-After` (seconds), `RateLimit-Limit`, `RateLimit-Remaining` and
  `RateLimit-Reset` (seconds until fully replenished). Allowed responses SHOULD carry the
  `RateLimit-*` headers too.
- If Redis is unavailable, general endpoints SHOULD **fall back to an in-process token bucket**
  (`golang.org/x/time/rate`, per subject, limit divided by the expected replica count). The
  fallback is wired with the fallback pattern of [ADR golang-061](061-fallback-pattern.md), and
  the degradation is logged at `warn` with `error`. Abuse-sensitive endpoints (login, OTP,
  password reset) MUST fail closed. Each policy states which one it uses (`FailClosed`).
- Next to `Allow` (check **and** consume), the limiter MUST offer a side-effect-free `Peek` (the `Check` of ADR golang-051)
  that returns the same `Result` without consuming budget. It is used for dry-runs
  ([ADR golang-051](051-dry-run.md)) and for showing remaining quota.
- Fixed-window counters MAY be used for coarse quotas (per day or per month), where boundary
  bursts do not matter.
- Controlled operations (outbound API clients, workers) SHOULD use `rate.Limiter.Wait(ctx)`,
  which respects the context deadline, instead of rejecting.
- Policies are configured as `limit` per `period` plus `burst` (bucket capacity, usually equal
  to `limit`), and live in typed config. `RateLimit-Limit` reports the bucket capacity.

### GCRA script

```lua
-- KEYS[1]: limiter key
-- ARGV[1]: emission interval in ms (period / limit)
-- ARGV[2]: burst tolerance in ms (interval * burst)
-- ARGV[3]: "1" = peek (do not consume)
-- returns {allowed, remaining, retry_after_ms, reset_after_ms}
local t        = redis.call('TIME')
local now      = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)
local interval = tonumber(ARGV[1])
local tolerance = tonumber(ARGV[2])

local tat = tonumber(redis.call('GET', KEYS[1])) or now
if tat < now then tat = now end

local new_tat  = tat + interval
local allow_at = new_tat - tolerance
if allow_at > now then
  return {0, 0, allow_at - now, tat - now}
end

if ARGV[3] ~= '1' then
  redis.call('SET', KEYS[1], new_tat, 'PX', new_tat - now)
end
local remaining = math.floor((now + tolerance - new_tat) / interval)
return {1, remaining, 0, new_tat - now}
```

### Go limiter and middleware

```go
package ratelimit

import (
	"context"
	_ "embed"
	"fmt"
	"log/slog"
	"net/http"
	"strconv"
	"time"

	"github.com/redis/go-redis/v9"
)

//go:embed gcra.lua
var gcraSource string

var gcra = redis.NewScript(gcraSource)

type Policy struct {
	Name     string
	Limit    int           // requests per Period
	Period   time.Duration
	Burst      int           // bucket capacity (max requests at once); usually == Limit
	FailClosed bool          // true for abuse-sensitive endpoints
}

type Result struct {
	Allowed    bool
	Limit      int
	Remaining  int
	RetryAfter time.Duration
	ResetAfter time.Duration
}

type Limiter struct {
	Redis  redis.Scripter
	Prefix string // "<env>:<service>"
}

// Allow checks and consumes one request.
func (l *Limiter) Allow(ctx context.Context, p Policy, subject string) (Result, error) {
	return l.run(ctx, p, subject, false)
}

// Peek reports what Allow would return without consuming budget (dry-run, quota display).
func (l *Limiter) Peek(ctx context.Context, p Policy, subject string) (Result, error) {
	return l.run(ctx, p, subject, true)
}

func (l *Limiter) run(ctx context.Context, p Policy, subject string, peek bool) (Result, error) {
	peekArg := "0"
	if peek {
		peekArg = "1"
	}
	interval := p.Period / time.Duration(p.Limit)
	key := fmt.Sprintf("%s:ratelimit:%s:%s", l.Prefix, p.Name, subject)

	res, err := gcra.Run(ctx, l.Redis, []string{key},
		interval.Milliseconds(), (interval * time.Duration(p.Burst)).Milliseconds(), peekArg,
	).Int64Slice()
	if err != nil {
		return Result{}, fmt.Errorf("ratelimit %s: %w", p.Name, err)
	}
	return Result{
		Allowed:    res[0] == 1,
		Limit:      p.Burst,
		Remaining:  int(res[1]),
		RetryAfter: time.Duration(res[2]) * time.Millisecond,
		ResetAfter: time.Duration(res[3]) * time.Millisecond,
	}, nil
}

// Local is the in-process fallback used while Redis is unavailable (ADR golang-061).
type Local interface {
	Allow(p Policy, subject string) Result
}

func Middleware(l *Limiter, local Local, p Policy, subject func(*http.Request) string, next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		key := subject(r)
		res, err := l.Allow(r.Context(), p, key)
		if err != nil {
			slog.WarnContext(r.Context(), "rate limiter degraded", "policy", p.Name, "error", err)
			if p.FailClosed {
				res = Result{Limit: p.Burst, RetryAfter: time.Second}
			} else {
				res = local.Allow(p, key)
			}
		}

		h := w.Header()
		h.Set("RateLimit-Limit", strconv.Itoa(res.Limit))
		h.Set("RateLimit-Remaining", strconv.Itoa(res.Remaining))
		h.Set("RateLimit-Reset", strconv.Itoa(ceilSeconds(res.ResetAfter)))
		if !res.Allowed {
			h.Set("Retry-After", strconv.Itoa(ceilSeconds(res.RetryAfter)))
			writeError(w, r, http.StatusTooManyRequests, "RATE_LIMITED", "too many requests")
			return
		}
		next.ServeHTTP(w, r)
	})
}

func ceilSeconds(d time.Duration) int {
	return int((d + time.Second - 1) / time.Second)
}
```

`writeError` is the shared transport helper that writes the standard error envelope.

### Controlled (outbound) operations

```go
lim := rate.NewLimiter(rate.Every(200*time.Millisecond), 5) // 5 req/s, burst 5

for _, item := range items {
	if err := lim.Wait(ctx); err != nil { // returns when ctx is done
		return fmt.Errorf("waiting for rate limiter: %w", err)
	}
	if err := client.Send(ctx, item); err != nil {
		return err
	}
}
```

## Consequences

### Positive
- One algorithm for distributed limits, consistent with backend-004, with both smoothing and
  burst.
- One small Redis key per subject, and no expiry spikes from aligned windows.
- Clients get standard headers that tell them when to retry.

### Negative / Trade-offs
- Every limited request costs a Redis round-trip. Redis is now on the request path, so we need
  an explicit fallback/fail-closed policy. While degraded, local limits are approximate.
- GCRA is less intuitive than a counter, and the script needs tests (run against a real Redis
  in integration tests).
- Fixed-window quotas and GCRA limits use different semantics. Each policy must say which one
  it uses.

## Alternatives Considered
- **Fixed window for endpoint protection** (the original draft's decision): rejected because a
  client can send twice the limit across a window boundary and keys expire together.
- **Sliding log** (sorted set of timestamps): exact, but memory per key grows with the limit.
- **Leaky bucket for scheduled work**: a cron job or ticker does the same with less code.
- **In-process limiters only**: incorrect once there is more than one replica.

## References
- [IETF draft: RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- [GCRA](https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm)
- [`golang.org/x/time/rate`](https://pkg.go.dev/golang.org/x/time/rate)
