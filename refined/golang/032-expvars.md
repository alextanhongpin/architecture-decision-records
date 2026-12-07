# ADR golang-032: expvar for Debug Introspection

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-012](../backend/012-use-metrics.md) (metrics standard), [ADR golang-030](030-events-library.md), [ADR backend-005](../backend/005-use-healthcheck.md)

## Context

Go's standard library `expvar` package publishes variables (counters, maps, functions) as JSON at
`/debug/vars`, with `memstats` and `cmdline` included by default. It needs no dependencies and is
handy for inspecting a running process.

The original ADR proposed `expvar` as the *primary* metrics mechanism for application, business and
health metrics. That conflicts with [ADR backend-012](../backend/012-use-metrics.md), which
standardizes on Prometheus-style metrics with labels, histograms, aggregation across instances and
alerting — none of which `expvar` provides. The example also mounted `/debug/vars` on the public API
mux (exposing command-line arguments, which can contain secrets), assigned a global
`metrics.Metrics` variable in `main`, and built health checks on expvar instead of `/livez`/`/readyz`.

## Decision

`expvar` is used only for **debug introspection** of a single process, served on an internal admin
listener. Production metrics, dashboards and alerts use the metrics standard of
[ADR backend-012](../backend/012-use-metrics.md); health uses `/livez` and `/readyz`
([ADR backend-005](../backend/005-use-healthcheck.md)).

Rules:

- `/debug/vars` (and `net/http/pprof`) MUST be served on a separate admin listener bound to
  localhost or the pod network (e.g. `:6060`), never on the public API port or through the ingress.
- Do not import `expvar` or `net/http/pprof` in library packages; their `init` registers handlers on
  `http.DefaultServeMux`. Applications mount `expvar.Handler()` explicitly on the admin mux and never
  serve `http.DefaultServeMux` publicly.
- Unpublish or avoid sensitive defaults: do not expose `cmdline` if flags may contain secrets (pass
  secrets via environment per [ADR backend-010](../backend/010-config.md)).
- Suitable expvar content: build info (version, commit), config summary without secrets, feature
  flag state, sizes of in-memory caches/queues, last successful run time of background jobs —
  values useful when debugging one instance.
- Anything that must be aggregated, graphed or alerted on is a Prometheus/OTel metric, not an expvar.
- Published variables are created once at startup in the composition root and passed to components
  (no global mutable metrics structs reassigned in `main`).

### Example

```go
func newAdminServer(addr string, build BuildInfo, cache *ttlcache.Cache[string, []byte]) *http.Server {
	expvar.Publish("build", expvar.Func(func() any { return build }))
	expvar.Publish("cache_entries", expvar.Func(func() any { return cache.Len() }))

	mux := http.NewServeMux()
	mux.Handle("GET /debug/vars", expvar.Handler())
	mux.HandleFunc("GET /debug/pprof/", pprof.Index)
	mux.Handle("GET /metrics", promhttp.Handler()) // scraped by Prometheus

	return &http.Server{Addr: addr, Handler: mux, ReadHeaderTimeout: 5 * time.Second}
}
```

```go
// main/run
admin := newAdminServer("127.0.0.1:6060", build, cache) // or the pod IP, not exposed via ingress
```

Inspect with `kubectl port-forward pod/<pod> 6060` and `curl localhost:6060/debug/vars`.

## Consequences

### Positive
- Zero-dependency, instant visibility into a running instance for debugging.
- No accidental exposure of process internals on public endpoints.
- Clear split: expvar for introspection, Prometheus/OTel for monitoring.

### Negative / Trade-offs
- Two mechanisms to know; developers must choose correctly.
- expvar values are per instance, reset on restart, and not aggregated.

## Alternatives Considered
- **expvar as the primary metrics system** (original) — no labels, histograms, aggregation or
  alerting; conflicts with backend-012. Rejected.
- **No expvar at all** — loses a cheap debugging tool; pprof and expvar share the admin port anyway.

## References
- [expvar package](https://pkg.go.dev/expvar)
- [net/http/pprof](https://pkg.go.dev/net/http/pprof)
