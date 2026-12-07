# ADR backend-019: Request Rate Monitoring and Weighted Request Budgets

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Renamed from `019-request-ate.md` (typo). Related: [ADR backend-026](026-red-monitoring.md) (RED metrics, owner of HTTP metric names), [ADR backend-004](004-use-rate-limiting.md) (client rate limits), [ADR backend-008](008-use-circuit-breaker.md) (circuit breaker), [ADR backend-022](022-thundering-herd.md) (load shedding), [ADR backend-023](023-metastability.md) (retry budgets)

## Context

Request rate is the "R" of RED. It tells us how much work a service receives, and sudden changes
(spikes, or a drop to zero) are often the first sign of an incident. A plain request count,
however, treats every outcome the same: a successful cache hit and a request that timed out after
holding a connection for 30 seconds both count as one. For health decisions we need a signal that
weighs requests by the cost they impose on the system.

The original ADR mixed several concerns: it defined its own `http_requests_total` metric
(colliding with the RED middleware of backend-026), re-implemented a circuit breaker and an
adaptive rate limiter (owned by backend-008 and backend-004), had a deadlock (`tripCircuit` took a
mutex already held by its caller), set response headers after the body had been written, exposed
internal rates to clients through `X-Request-Rate` headers, and logged with `fmt.Printf`.

## Decision

1. **Request rate is measured from the RED counter of backend-026**
   (`http_requests_total{service,method,route,status_code}`), as
   `sum(rate(http_requests_total[1m]))` per service and route. Services MUST NOT keep their own
   in-process rate counters for dashboards or alerts.
2. **Weighted request budget.** In addition, each service tracks a *budget consumption* signal:
   every finished request costs budget units according to its outcome, so expensive failures count
   more than cheap successes. The budget is exported as a counter and used as an input to
   alerting and to load-shedding / adaptive concurrency (backend-022), not as a client-facing rate
   limit.
3. **Separation of concerns.**
   - Per-client limits stay in backend-004 (GCRA/token bucket in Redis, `429` + `Retry-After`).
   - Circuit breaking on outbound calls stays in backend-008. A breaker MAY use the weighted error
     ratio as its trip condition, but uses the backend-008 implementation.
   - Retry limits stay in backend-023 (retry budgets).
4. **No internal metrics in response headers.** Rates, error ratios and budget utilization are
   observability data, not API; they are never returned to clients.

### Default cost table

Costs are relative and tuned per service; this is the starting point:

| Outcome | Classification | Cost |
|---|---|---|
| 2xx/3xx | `ok` | 1 |
| 400, 422 | `validation` | 2 |
| 429 | `rate_limited` | 3 |
| 408, 504, context deadline | `timeout` | 5 |
| 502, 503 (dependency) | `dependency` | 7 |
| other 5xx | `internal` | 10 |

Outcomes are classified from the status code (or from `errors.Is(err, context.DeadlineExceeded)`
for non-HTTP work), never by matching error strings.

### Implementation

```go
package requestbudget

import (
	"net/http"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var budgetConsumed = promauto.NewCounterVec(prometheus.CounterOpts{
	Name: "request_budget_consumed_total",
	Help: "Weighted request cost by outcome class.",
}, []string{"route", "outcome"})

type Outcome struct {
	Class string
	Cost  float64
}

func Classify(status int) Outcome {
	switch {
	case status < 400:
		return Outcome{"ok", 1}
	case status == http.StatusTooManyRequests:
		return Outcome{"rate_limited", 3}
	case status == http.StatusRequestTimeout || status == http.StatusGatewayTimeout:
		return Outcome{"timeout", 5}
	case status == http.StatusBadGateway || status == http.StatusServiceUnavailable:
		return Outcome{"dependency", 7}
	case status >= 500:
		return Outcome{"internal", 10}
	default: // other 4xx
		return Outcome{"validation", 2}
	}
}

// Record is called by the RED middleware of backend-026 after the handler returns,
// with the route pattern (r.Pattern) and the captured status code.
func Record(route string, status int) {
	o := Classify(status)
	budgetConsumed.WithLabelValues(route, o.Class).Add(o.Cost)
}
```

For in-process decisions (load shedding, adaptive concurrency) a service keeps a sliding window of
the same costs. The window is lock-protected and never calls back into a component that takes the
same lock:

```go
type Window struct {
	mu      sync.Mutex
	buckets []bucket // ring of 1s buckets
	pos     int
	last    time.Time
}

type bucket struct{ total, errorCost float64 }

func (w *Window) Add(o Outcome, now time.Time) {
	w.mu.Lock()
	defer w.mu.Unlock()
	w.advance(now)
	b := &w.buckets[w.pos]
	b.total += o.Cost
	if o.Class != "ok" {
		b.errorCost += o.Cost
	}
}

// WeightedErrorRatio returns error cost / total cost over the window (0..1).
func (w *Window) WeightedErrorRatio(now time.Time) float64 {
	w.mu.Lock()
	defer w.mu.Unlock()
	w.advance(now)
	var total, errs float64
	for _, b := range w.buckets {
		total += b.total
		errs += b.errorCost
	}
	if total == 0 {
		return 0
	}
	return errs / total
}

func (w *Window) advance(now time.Time) {
	steps := int(now.Sub(w.last) / time.Second)
	if steps > len(w.buckets) {
		steps = len(w.buckets)
	}
	for i := 0; i < steps; i++ {
		w.pos = (w.pos + 1) % len(w.buckets)
		w.buckets[w.pos] = bucket{}
	}
	if steps > 0 {
		w.last = now
	}
}
```

### Alerting

```yaml
groups:
  - name: request-rate
    rules:
      - alert: RequestRateDrop
        # traffic fell to less than 30% of the same time last week
        expr: sum by (service) (rate(http_requests_total[10m]))
              < 0.3 * sum by (service) (rate(http_requests_total[10m] offset 1w))
        for: 10m
        labels: { severity: warning }
      - alert: RequestRateSpike
        expr: sum by (service) (rate(http_requests_total[5m]))
              > 3 * sum by (service) (rate(http_requests_total[1h] offset 1d))
        for: 5m
        labels: { severity: warning }
      - alert: HighWeightedErrorRatio
        expr: sum by (service) (rate(request_budget_consumed_total{outcome!="ok"}[5m]))
              / sum by (service) (rate(request_budget_consumed_total[5m])) > 0.3
        for: 5m
        labels: { severity: critical }
```

Week-over-week comparison avoids static thresholds that break with daily traffic patterns.

## Consequences

### Positive

- One source of truth for request rate (the RED counter); dashboards and alerts agree.
- The weighted budget highlights expensive failure modes (timeouts, dependency errors) earlier
  than a raw error rate.
- Rate limiting, circuit breaking and retries keep a single implementation each.

### Negative / Trade-offs

- Cost weights are a judgment call and must be reviewed after incidents.
- One extra counter series per route and outcome class.
- The in-process window reflects one instance only; fleet-wide decisions use Prometheus.

## Alternatives Considered

- **Raw request and error counts only** — simpler, but a flood of cheap 404s and a handful of
  30-second timeouts look identical. Kept as the primary RED signal, complemented by the budget.
- **Budget-driven circuit breaker and adaptive limiter in this ADR** (original) — duplicated
  backend-004/008 with divergent behavior and concurrency bugs. Rejected.
- **Static thresholds for traffic anomalies** — noisy with daily seasonality. Replaced by
  relative (offset) comparisons.

## References

- [The RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- [Google SRE Book — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
