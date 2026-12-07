# ADR backend-005: Health Checks with /livez and /readyz

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-008](008-use-circuit-breaker.md), [ADR backend-012](012-use-metrics.md); golang-005 (graceful shutdown) and golang-047 (long-running task health check) align with this ADR

## Context

Orchestrators (Kubernetes), load balancers and deploy pipelines need to know two different
things about an instance:

1. **Is the process alive?** If not, restart it.
2. **Can it serve traffic right now?** If not, stop routing requests to it, but do not restart it.

Conflating the two is the most common health-check failure mode: a liveness probe that pings the
database restarts every pod during a database blip and turns a partial outage into a full one.

The original ADR used `/healthz` for liveness (with `/healthz` also as startup probe),
added `/health` and `/health/diagnostic`, pointed the load balancer at `/health`, included
external third-party APIs and memory/goroutine thresholds in the checks, and deployed
`image: my-app:latest`. This revision fixes the endpoint names and the check semantics.

## Decision

Every HTTP service exposes exactly two probe endpoints:

| Endpoint | Question | Checks | Failure action |
|---|---|---|---|
| `GET /livez` | Is the process alive and not wedged? | In-process only; no I/O to dependencies | Restart container |
| `GET /readyz` | Can this instance serve traffic now? | Startup complete, not draining, critical owned dependencies reachable | Remove from load balancing |

Rules:

- **`/livez`** MUST NOT call databases, caches or other services. It returns `200` when the HTTP
  server can respond and internal watchdogs (e.g. background workers' heartbeats, see
  golang-047) are fresh. Resource thresholds (memory, goroutines) are alerts, not liveness
  failures.
- **`/readyz`** returns `200` only when:
  - initialization has finished (config loaded, migrations already applied by the pipeline,
    caches warmed if required);
  - the instance is not shutting down (on `SIGTERM` it flips to `503` first, then drains —
    golang-005);
  - **critical dependencies the service owns** respond (its primary database, its required
    cache). Each check has its own short timeout (≤ 1 s) and the whole handler finishes within
    2 s.
- Third-party APIs and other internal services MUST NOT be part of `/readyz`. Their failures are
  handled by timeouts, circuit breakers and fallbacks
  ([ADR backend-008](008-use-circuit-breaker.md)); otherwise one external outage removes every
  instance from rotation.
- Dependency checks SHOULD be cached for a few seconds (or run in the background) so that probe
  traffic cannot overload the database.
- Response: `200` or `503`, `Content-Type: application/json`, `Cache-Control: no-store`. The body
  lists check names and `ok`/`fail` only. Error details, versions and hostnames are not exposed;
  build info is exported as the `build_info` metric ([ADR backend-012](012-use-metrics.md)).
- Probe endpoints are served without authentication but are not routed through the public
  ingress (internal port or ingress rule excludes them). No `/health` or
  `/health/diagnostic` endpoints; diagnostics belong in metrics, logs and traces.
- Kubernetes uses a **startup probe** on `/livez` (or `/readyz` for slow-booting services) with a
  generous `failureThreshold`, so slow starts do not trigger liveness restarts.
- Load balancer / target-group health checks use `/readyz`.
- Probe requests are excluded from access logs and request metrics to avoid noise.

### Implementation sketch (Go)

```go
package health

type Check struct {
    Name    string
    Timeout time.Duration
    Fn      func(ctx context.Context) error
}

type Handler struct {
    ready    atomic.Bool // set true after startup, false on SIGTERM
    checks   []Check     // critical owned dependencies only
    logger   *slog.Logger
}

func (h *Handler) SetReady(v bool) { h.ready.Store(v) }

func (h *Handler) Livez(w http.ResponseWriter, _ *http.Request) {
    writeJSON(w, http.StatusOK, map[string]string{"status": "ok"})
}

func (h *Handler) Readyz(w http.ResponseWriter, r *http.Request) {
    if !h.ready.Load() {
        writeJSON(w, http.StatusServiceUnavailable, map[string]string{"status": "not_ready"})
        return
    }

    results := make(map[string]string, len(h.checks))
    status := http.StatusOK
    for _, c := range h.checks {
        ctx, cancel := context.WithTimeout(r.Context(), c.Timeout)
        err := c.Fn(ctx)
        cancel()
        if err != nil {
            status = http.StatusServiceUnavailable
            results[c.Name] = "fail"
            h.logger.WarnContext(r.Context(), "readiness check failed",
                slog.String("check", c.Name), slog.Any("error", err))
            continue
        }
        results[c.Name] = "ok"
    }
    writeJSON(w, status, map[string]any{"status": http.StatusText(status), "checks": results})
}

func writeJSON(w http.ResponseWriter, code int, v any) {
    w.Header().Set("Content-Type", "application/json")
    w.Header().Set("Cache-Control", "no-store")
    w.WriteHeader(code)
    _ = json.NewEncoder(w).Encode(v)
}
```

Wiring:

```go
h := &health.Handler{
    logger: logger,
    checks: []health.Check{
        {Name: "postgres", Timeout: time.Second, Fn: db.PingContext},
        {Name: "redis", Timeout: 500 * time.Millisecond, Fn: func(ctx context.Context) error {
            return rdb.Ping(ctx).Err()
        }},
    },
}
mux.HandleFunc("GET /livez", h.Livez)
mux.HandleFunc("GET /readyz", h.Readyz)

// after initialization succeeds:
h.SetReady(true)
// on SIGTERM, before srv.Shutdown(ctx):
h.SetReady(false)
```

### Kubernetes probes

```yaml
containers:
  - name: user-api
    image: registry.example.com/user-api:1.4.2   # immutable tag, never :latest
    ports:
      - containerPort: 8080
    startupProbe:
      httpGet: { path: /livez, port: 8080 }
      periodSeconds: 5
      failureThreshold: 30        # up to 150 s to start
    livenessProbe:
      httpGet: { path: /livez, port: 8080 }
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 3
    readinessProbe:
      httpGet: { path: /readyz, port: 8080 }
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 2
```

### Alerting

Probe results are visible through Kubernetes (`kube_pod_container_status_ready`, restarts).
Alert on sustained unready replicas and on restart rate, not on individual probe failures.

## Consequences

### Positive

- Restarts happen only for genuinely stuck processes; dependency blips only shift traffic.
- External outages cannot cascade into removing all instances from rotation.
- Same two endpoints across all services simplify manifests, dashboards and runbooks.
- Graceful shutdown integrates naturally through the readiness flag.

### Negative / Trade-offs

- A process that is "alive" but semantically broken (e.g. a deadlocked worker without a
  heartbeat) is only detected if we add an explicit watchdog.
- Readiness depending on the primary database means a database outage makes the service unready
  everywhere; this is intended (it cannot serve), but it must be understood when reading alerts.
- No rich diagnostic endpoint; engineers use metrics/logs/traces instead.

## Alternatives Considered

- **`/healthz` + `/readyz`**: `/healthz` is deprecated in Kubernetes' own components in favor of
  `/livez`/`/readyz`; we follow the current convention.
- **Single `/health` endpoint for everything**: cannot express "alive but not ready".
- **Deep checks including third parties**: rejected; turns partial outages into total ones.

## References

- [Kubernetes: Configure liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Kubernetes API health endpoints](https://kubernetes.io/docs/reference/using-api/health-checks/)
