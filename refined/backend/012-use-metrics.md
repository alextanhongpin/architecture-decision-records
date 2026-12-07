# ADR backend-012: Application Metrics

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-026](026-red-monitoring.md) (RED monitoring), [ADR backend-013](013-logging.md) (logging), [ADR backend-005](005-use-healthcheck.md) (health checks), [ADR backend-008](008-use-circuit-breaker.md)

## Context

Without metrics we learn about latency regressions, error spikes and saturation from users.
Logs explain individual failures but are too expensive and slow for alerting on rates and
percentiles. We also need to compare releases (stable vs canary) after each deploy.

The original ADR put a `version` label on every request metric (multiplying series on each
deploy), normalized paths with regexes (missed slugs and created unbounded label values), had a
syntactically broken success-rate query, triggered alerts from application code, logged a
`correlation_id`, and probed `/health`. This revision fixes those points.

## Decision

Every service exposes **Prometheus metrics** on `/metrics` (internal port), instrumented with
`github.com/prometheus/client_golang`. Request metrics follow the **RED** method
([ADR backend-026](026-red-monitoring.md)); resources follow **USE**; business KPIs get explicit
counters.

### Rules

- **Naming:** Prometheus conventions — `snake_case`, base units (`_seconds`, `_bytes`), counters
  end in `_total`.
- **Identity labels** (`service`, `env`, `pod`, `version`) are attached by the scrape config /
  target labels, not by each metric in code.
- **Release info:** one `build_info{version, commit, deployment_type}` gauge set to `1`; compare
  releases by joining on it (`* on(pod) group_left(version) build_info`). No `version` label on
  request metrics.
- **HTTP RED metrics** (middleware, all endpoints):
  - `http_requests_total{method, route, status_code}`
  - `http_request_duration_seconds{method, route}` histogram (explicit buckets aligned with SLOs)
  - optional `http_response_size_bytes{method, route}`
- **Route label** is the router's pattern (`/users/{userId}`, from `r.Pattern` in Go 1.23+
  `ServeMux` or the router's equivalent), never the raw path. Unmatched routes use `route="unmatched"`.
- **Cardinality:** labels must have small, bounded value sets. Never use user IDs, request IDs,
  emails, raw URLs or error messages as labels.
- **Dependencies:** outbound calls record
  `client_requests_total{target, operation, outcome}` and
  `client_request_duration_seconds{target, operation}`; database pools export pool stats
  (`sql.DBStats` collector); circuit breakers export state ([ADR backend-008](008-use-circuit-breaker.md)).
- **Business metrics:** counters such as `orders_created_total{channel}` and
  `payments_total{provider, status}`; monetary amounts as histograms only with bounded labels
  (currency).
- **Probes and `/metrics`** are excluded from request metrics.
- **Alerting** is defined in Prometheus/Alertmanager rules, versioned with the service. Code
  never sends alerts directly.
- **Success rate / SLIs** count `5xx` as failures; `4xx` are client errors and excluded from the
  error ratio, except `429`, which is tracked separately as a capacity signal.
- **Correlation with logs:** metrics detect, logs explain. Exemplars carry `trace_id` where
  supported; log lines carry `request_id` and `trace_id` ([ADR backend-013](013-logging.md)).

### Middleware

```go
var (
    httpRequests = promauto.NewCounterVec(prometheus.CounterOpts{
        Name: "http_requests_total",
        Help: "HTTP requests by route and status.",
    }, []string{"method", "route", "status_code"})

    httpDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
        Name:    "http_request_duration_seconds",
        Help:    "HTTP request latency.",
        Buckets: []float64{.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5},
    }, []string{"method", "route"})
)

func Metrics(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rw := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
        next.ServeHTTP(rw, r)

        route := r.Pattern // set by http.ServeMux after routing (Go 1.23+)
        if route == "" {
            route = "unmatched"
        }
        httpRequests.WithLabelValues(r.Method, route, strconv.Itoa(rw.status)).Inc()
        httpDuration.WithLabelValues(r.Method, route).Observe(time.Since(start).Seconds())
    })
}

type statusRecorder struct {
    http.ResponseWriter
    status int
}

func (s *statusRecorder) WriteHeader(code int) { s.status = code; s.ResponseWriter.WriteHeader(code) }
```

Build info:

```go
var buildInfo = promauto.NewGaugeVec(prometheus.GaugeOpts{
    Name: "build_info", Help: "Build metadata; value is always 1.",
}, []string{"version", "commit", "deployment_type"})

func init() { buildInfo.WithLabelValues(version, commit, deploymentType).Set(1) } // set via -ldflags / env
```

### Core queries and alerts

```promql
# Error ratio (5xx) per service
sum by (service) (rate(http_requests_total{status_code=~"5.."}[5m]))
/
sum by (service) (rate(http_requests_total[5m]))

# p95 latency per route
histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket[5m])))

# Canary vs stable error ratio
sum by (version) (rate(http_requests_total{status_code=~"5.."}[5m]) * on(pod) group_left(version) build_info)
/
sum by (version) (rate(http_requests_total[5m]) * on(pod) group_left(version) build_info)
```

```yaml
groups:
  - name: service-red
    rules:
      - alert: HighErrorRate
        expr: |
          sum by (service) (rate(http_requests_total{status_code=~"5.."}[5m]))
            / sum by (service) (rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels: { severity: critical }
      - alert: HighLatencyP95
        expr: |
          histogram_quantile(0.95, sum by (service, le) (rate(http_request_duration_seconds_bucket[5m]))) > 1
        for: 10m
        labels: { severity: warning }
      - alert: DBPoolSaturated
        expr: go_sql_in_use_connections / go_sql_max_open_connections > 0.9
        for: 5m
        labels: { severity: warning }
```

### Dashboards

Each service has three standard dashboards generated from a shared template: **overview**
(RED per service, by version), **endpoints** (RED per route, top slow routes) and **business**
(KPI counters). Dashboards are stored as code.

## Consequences

### Positive

- Uniform, low-cardinality metrics make dashboards and alerts reusable across services.
- Releases are comparable without inflating series on every deploy.
- Early detection of regressions and saturation, with objective SLIs.

### Negative / Trade-offs

- Instrumentation work in every service and a Prometheus/Grafana stack to run.
- Histograms cost series per bucket; buckets must be chosen deliberately.
- Business metrics need product input to stay meaningful.

## Alternatives Considered

- **Logs-based metrics only**: expensive and delayed for high-volume rates.
- **OpenTelemetry metrics SDK**: compatible goal; we may export via OTel later, keeping the same
  names and labels.
- **Raw path labels with regex normalization**: error-prone and unbounded.

## References

- [Prometheus naming practices](https://prometheus.io/docs/practices/naming/)
- [The RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- [The USE Method](https://www.brendangregg.com/usemethod.html)
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
