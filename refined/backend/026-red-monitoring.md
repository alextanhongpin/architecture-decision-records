# ADR backend-026: RED Monitoring

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-012](012-use-metrics.md) (metrics platform), [ADR backend-013](013-logging.md) (logging), [ADR backend-019](019-request-rate.md) (request rate, weighted budget), [ADR backend-032](032-nested-router.md) (routing, route patterns), [ADR backend-005](005-use-healthcheck.md) (health checks)

## Context

Without a standard set of service metrics every team instruments differently, dashboards cannot
be reused, and alerts fire on causes (CPU, memory) rather than on what users feel. The RED method —
**R**ate, **E**rrors, **D**uration — gives a small, user-centric set of signals that applies to every
request-driven component: HTTP handlers, outbound clients, database repositories, caches and job
workers.

The original ADR depended on `gorilla/mux` for route templates (we route with the standard library,
ADR backend-032), kept a separate `http_request_errors_total` counter that duplicated the status
label, modeled cache hit ratio as a gauge flipped between 0 and 1 on every request, classified
errors by matching strings, labeled business metrics by date (unbounded cardinality), and used
`interface{}`.

## Decision

Every service exposes RED metrics in Prometheus format at `/metrics`, for each layer below, with the
fixed names and labels in this table. Errors are derived from the outcome label, not counted in a
separate metric.

| Layer | Counter (rate + errors) | Histogram (duration) | Labels |
|---|---|---|---|
| HTTP server | `http_requests_total` | `http_request_duration_seconds` | `method`, `route`, `status_code` |
| HTTP client | `http_client_requests_total` | `http_client_request_duration_seconds` | `peer`, `method`, `status_code` |
| Database | `db_queries_total` | `db_query_duration_seconds` | `repository`, `operation`, `outcome` |
| Cache | `cache_requests_total` | `cache_request_duration_seconds` | `cache`, `operation`, `result` (`hit`/`miss`/`error`) |
| Jobs | `jobs_processed_total` | `jobs_duration_seconds` | `queue`, `job_type`, `outcome` (database-024) |

Rules:

1. **Labels are bounded.** `route` is the registered pattern (`GET /users/{id}`, from
   `r.Pattern`), never the raw path; unmatched requests use `route="unmatched"`. User IDs, request
   IDs, emails and dates are never labels. `service`, `env` and `instance` come from the scrape
   configuration, not from code.
2. **Errors** are `status_code=~"5.."` for server SLOs; `4xx` are tracked separately as client
   errors and do not page. Database/cache/job `outcome` values come from typed error classification
   (`errors.Is(err, context.DeadlineExceeded)`, driver error codes), not string matching.
3. **Duration** uses histograms (never summaries) so quantiles aggregate across instances. HTTP
   uses buckets aligned with our SLOs: `.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10`.
4. **Ratios are computed in PromQL** (`rate(hit)/rate(total)`), never stored as gauges.
5. **Health and metrics endpoints** (`/livez`, `/readyz`, `/metrics`) are excluded from the HTTP
   metrics.
6. **Business metrics** (signups, orders, revenue) are counters with low-cardinality labels
   (`plan`, `currency`); daily active users and similar are computed in the analytics pipeline,
   not as Prometheus gauges keyed by date.
7. Each service ships a dashboard from the shared template (rate, error ratio, p50/p95/p99 per
   route, plus dependency panels) and the alert rules below.

### HTTP middleware

```go
package metrics

import (
	"net/http"
	"strconv"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	httpRequests = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "http_requests_total",
		Help: "HTTP requests by route and status code.",
	}, []string{"method", "route", "status_code"})

	httpDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
		Name:    "http_request_duration_seconds",
		Help:    "HTTP request duration.",
		Buckets: []float64{.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10},
	}, []string{"method", "route", "status_code"})
)

type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (r *statusRecorder) WriteHeader(code int) {
	r.status = code
	r.ResponseWriter.WriteHeader(code)
}

func (r *statusRecorder) Unwrap() http.ResponseWriter { return r.ResponseWriter }

// Middleware wraps the root *http.ServeMux; r.Pattern is set after routing (Go 1.23+).
func Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
		next.ServeHTTP(rec, r)

		route := r.Pattern
		switch {
		case route == "":
			route = "unmatched"
		case route == "GET /livez" || route == "GET /readyz" || route == "GET /metrics":
			return
		}
		code := strconv.Itoa(rec.status)
		httpRequests.WithLabelValues(r.Method, route, code).Inc()
		httpDuration.WithLabelValues(r.Method, route, code).Observe(time.Since(start).Seconds())
	})
}
```

`http.ServeMux` sets `r.Pattern` on the request value it receives, so this middleware MUST be
the innermost wrapper around the root mux (any middleware between them that calls
`r.WithContext` would hand the mux a copy and hide the pattern).

### Repository and cache instrumentation

```go
func ObserveQuery(repo, op string, start time.Time, err error) {
	outcome := "ok"
	switch {
	case err == nil:
	case errors.Is(err, sql.ErrNoRows):
		outcome = "not_found"
	case errors.Is(err, context.DeadlineExceeded):
		outcome = "timeout"
	default:
		outcome = "error"
	}
	dbQueries.WithLabelValues(repo, op, outcome).Inc()
	dbDuration.WithLabelValues(repo, op, outcome).Observe(time.Since(start).Seconds())
}

// Usage inside a repository method:
//   start := time.Now()
//   err := r.db.QueryRowContext(ctx, q, id).Scan(&u.ID, &u.Email)
//   metrics.ObserveQuery("users", "get_by_id", start, err)
```

### Queries

```promql
# Rate per route
sum by (route) (rate(http_requests_total[5m]))

# Server error ratio per route
sum by (route) (rate(http_requests_total{status_code=~"5.."}[5m]))
  / sum by (route) (rate(http_requests_total[5m]))

# p95 latency per route
histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket[5m])))

# Cache hit ratio
sum by (cache) (rate(cache_requests_total{result="hit"}[5m]))
  / sum by (cache) (rate(cache_requests_total{result=~"hit|miss"}[5m]))
```

### Alerts

```yaml
groups:
  - name: red
    rules:
      - alert: HighErrorRatio
        expr: sum by (service) (rate(http_requests_total{status_code=~"5.."}[5m]))
              / sum by (service) (rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels: { severity: critical }
      - alert: HighLatencyP95
        expr: histogram_quantile(0.95,
                sum by (service, le) (rate(http_request_duration_seconds_bucket[5m]))) > 1
        for: 10m
        labels: { severity: warning }
      - alert: SlowDatabaseQueries
        expr: histogram_quantile(0.95,
                sum by (service, repository, le) (rate(db_query_duration_seconds_bucket[5m]))) > 0.5
        for: 10m
        labels: { severity: warning }
```

Traffic anomalies (spikes and drops) are alerted on in backend-019. Long-term SLOs use
multi-window burn-rate alerts built on the same counters.

## Consequences

### Positive

- One vocabulary for every service; dashboards and alerts are templates, not bespoke work.
- Alerts reflect user-visible symptoms.
- Bounded cardinality keeps Prometheus cost predictable.

### Negative / Trade-offs

- Instrumentation code in every layer (mitigated by shared middleware and helpers).
- Histograms with many routes are the largest series contributors; buckets are fixed and few.
- RED does not cover saturation; resource metrics (USE) come from the platform exporters.

## Alternatives Considered

- **Separate error counters** — redundant with the status/outcome label and easy to get out of sync.
  Rejected.
- **Summaries for latency** — cannot be aggregated across instances. Rejected.
- **Raw paths as labels** — unbounded cardinality. Rejected.
- **Vendor APM only** — useful for traces, but we keep RED in Prometheus for portable alerting.

## References

- [The RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- [Prometheus — Metric and label naming](https://prometheus.io/docs/practices/naming/)
- [Prometheus — Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
