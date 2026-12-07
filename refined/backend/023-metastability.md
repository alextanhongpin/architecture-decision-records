# ADR backend-023: Metastability Prevention and Retry Budgets

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-022](022-thundering-herd.md) (load shedding, backoff), [ADR backend-008](008-use-circuit-breaker.md) (circuit breaker), [ADR backend-019](019-request-rate.md) (weighted request budget), [ADR golang-027](../golang/027-retry-mechanism.md) (retry mechanics), [ADR golang-007](../golang/007-timeouts.md) (timeouts), [ADR backend-035](035-redis-naming.md)

## Context

A system is *metastable* when a temporary trigger (a deploy, a brief dependency blip, a traffic
spike) pushes it into a degraded state that sustains itself after the trigger is gone. The usual
feedback loops are:

1. **Retry amplification** — failures cause retries at every layer; three layers with three
   attempts each turn one request into 27.
2. **Queues that never drain** — work arrives faster than it is served, latency exceeds client
   timeouts, and the server keeps working on requests nobody is waiting for.
3. **Cold caches** — after a flush or restart the miss rate overloads the database, which slows
   refills.
4. **Resource exhaustion** — connection pools and goroutines pile up behind slow calls.

Recovery normally needs load to drop below the level that triggered the failure, which is why these
states are hard to escape without deliberate design.

The original ADR's code had a syntax error (`func (md *MetastabilityResolved(...)`), mutated the
retry window under a read lock (data race), used Redis `KEYS` for cross-service coordination with
keys outside our naming scheme, and proposed a bespoke "system coordinator" that would itself be
a shared failure point.

## Decision

We break the feedback loops locally, in every service, with four mandatory mechanisms, and we
detect metastability through existing metrics rather than a coordination service.

### Rules

1. **Retry budgets (mandatory for every outbound client).** Retries are allowed only while
   `retries / requests` over a sliding 10-second window stays below a ratio (default **10%**),
   with a small floor (default 10 retries/s) so low-traffic clients can still retry. When the
   budget is exhausted, the original error is returned immediately.
2. **Retry at one layer only.** Only the layer closest to the failing dependency retries; callers
   above it do not add their own retries for the same operation. Edge clients (mobile, browser) use
   backoff with jitter (ADR backend-022).
3. **Deadlines propagate.** Every request carries a context deadline (ADR golang-007); servers check
   `ctx.Err()` before starting expensive work and drop requests whose deadline has already passed,
   so queues drain instead of serving abandoned work.
4. **Bounded queues and concurrency.** Every queue, worker pool and connection pool has a fixed
   size; overload is rejected (`503` + `Retry-After`) rather than buffered (ADR backend-022).
   Queues serving interactive traffic MAY switch to LIFO under overload so fresh requests succeed.
5. **Circuit breakers** on every remote dependency (ADR backend-008) cut retry traffic entirely while
   a dependency is down.
6. **Detection through metrics.** A service is considered in a metastable state when, for more than
   5 minutes after the trigger is gone, *goodput* (successful requests per second) stays low while
   offered load is normal or high, and retry ratio or queue wait time is elevated. This is expressed
   as Prometheus alerts, not as an in-process detector.
7. **Mitigation runbook.** On a metastability alert operators shed load at the edge (lower rate
   limits, disable non-critical clients, feature-flag expensive paths off), then ramp back up
   gradually (ADR backend-022). Automatic actions are limited to the local mechanisms above.

### Retry budget

```go
package retrybudget

import (
	"sync"
	"time"
)

// Budget allows retries while retries/requests stays below Ratio over Window.
type Budget struct {
	Ratio    float64       // e.g. 0.1
	MinPerSec float64      // floor, e.g. 10
	Window   time.Duration // e.g. 10s

	mu       sync.Mutex
	start    time.Time
	requests float64
	retries  float64
}

func (b *Budget) roll(now time.Time) {
	if now.Sub(b.start) >= b.Window {
		// Keep half of the previous window to avoid a cliff at the boundary.
		b.requests, b.retries = b.requests/2, b.retries/2
		b.start = now
	}
}

// OnRequest is called for every first attempt.
func (b *Budget) OnRequest() {
	b.mu.Lock()
	defer b.mu.Unlock()
	b.roll(time.Now())
	b.requests++
}

// TryRetry reports whether a retry may be sent and records it if so.
func (b *Budget) TryRetry() bool {
	b.mu.Lock()
	defer b.mu.Unlock()
	now := time.Now()
	b.roll(now)
	allowed := b.Ratio*b.requests + b.MinPerSec*b.Window.Seconds()
	if b.retries+1 > allowed {
		return false
	}
	b.retries++
	return true
}
```

Use in the retry loop (mechanics from golang-027):

```go
budget.OnRequest()
for attempt := 0; ; attempt++ {
	err := call(ctx)
	if err == nil || !retryable(err) || attempt+1 >= maxAttempts {
		return err
	}
	if !budget.TryRetry() {
		retriesRejected.Inc()
		return fmt.Errorf("retry budget exhausted: %w", err)
	}
	select {
	case <-time.After(backoff(attempt, 100*time.Millisecond, 5*time.Second)):
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

### Dropping expired work

```go
func DeadlineGuard(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if err := r.Context().Err(); err != nil {
			requestsExpired.Inc() // client already gave up; do not spend resources
			return
		}
		next.ServeHTTP(w, r)
	})
}
```

### Alerts

```yaml
groups:
  - name: metastability
    rules:
      - alert: RetryRatioHigh
        expr: sum by (service) (rate(http_client_retries_total[5m]))
              / sum by (service) (rate(http_client_requests_total[5m])) > 0.1
        for: 5m
        labels: { severity: warning }
      - alert: GoodputCollapse
        # offered load normal, but successful throughput below half of last week's
        expr: sum by (service) (rate(http_requests_total{status_code!~"5.."}[5m]))
              < 0.5 * sum by (service) (rate(http_requests_total{status_code!~"5.."}[5m] offset 1w))
          and sum by (service) (rate(http_requests_total[5m]))
              > 0.8 * sum by (service) (rate(http_requests_total[5m] offset 1w))
        for: 5m
        labels: { severity: critical }
        annotations:
          runbook: "Shed load at the edge, then ramp up (ADR backend-022)"
```

## Consequences

### Positive

- Retry amplification is bounded by construction at every client.
- Services recover on their own once the trigger is gone, instead of needing restarts.
- No new shared infrastructure that could fail together with the system it protects.

### Negative / Trade-offs

- Under real outages some requests fail faster than they would with unlimited retries.
- Budgets, queue sizes and alert thresholds need tuning per service.
- Final recovery from fleet-wide metastable states still involves a human following the runbook.

## Alternatives Considered

- **Fixed retry counts only** — still multiply across layers and during outages. Insufficient alone.
- **Central coordinator publishing global health via Redis** (original) — a new single point of
  failure, `KEYS` scans, and slow feedback. Rejected in favor of local mechanisms plus alerts.
- **Unlimited queues with autoscaling** — scaling lags behind the collapse and queued work is
  already stale. Rejected.

## References

- [Metastable Failures in Distributed Systems (HotOS '21)](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf)
- [Metastable Failures in the Wild (OSDI '22)](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang)
- [Marc Brooker — Metastability and distributed systems](https://brooker.co.za/blog/2021/05/24/metastable.html)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
