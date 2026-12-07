# ADR golang-005: Graceful Shutdown

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-007](007-timeouts.md), [ADR backend-005](../backend/005-use-healthcheck.md), [ADR golang-062](062-zero-downtime.md)

## Context

Services are stopped constantly: deployments, autoscaling, node drains. If the process exits on
`SIGTERM` immediately, in-flight requests fail, jobs are abandoned half-done and connections are
dropped without cleanup. Kubernetes sends `SIGTERM`, keeps routing traffic for a short time while
endpoints propagate, and sends `SIGKILL` after `terminationGracePeriodSeconds`.

The original ADR described a priority-ordered hook framework but executed all hooks concurrently
(so priorities had no effect), used a single `/health` endpoint for both probes, closed a worker
channel that producers could still send to (panic) and workers kept reading from (nil jobs), and
deployed `image: myapp:latest`. This version fixes those issues.

## Decision

On `SIGTERM`/`SIGINT` a service stops in a fixed, sequential order within a total time budget
smaller than the orchestrator's grace period:

1. **Fail readiness** (`/readyz` returns `503`) while `/livez` keeps returning `200`, then wait a
   short propagation delay so load balancers stop sending new traffic.
2. **Stop accepting work and drain**: `http.Server.Shutdown(ctx)`, `grpc.Server.GracefulStop()`,
   stop consumers/pollers from fetching new jobs, and let in-flight work finish.
3. **Flush and close dependencies** in reverse order of creation: outbox/telemetry flush,
   message producers, caches, then database pools.
4. Exit `0` on clean shutdown, non-zero if the budget was exceeded or a step failed.

Rules:

- Signal handling MUST use `signal.NotifyContext(ctx, syscall.SIGTERM, os.Interrupt)`; the
  resulting root context is passed to all long-running components.
- Shutdown steps MUST run sequentially in the order above; concurrency is allowed only within a
  step (e.g. draining several servers at once).
- The total shutdown budget (default 25s) MUST be less than `terminationGracePeriodSeconds`
  (default 30s). Each step gets a context derived from the overall budget.
- Background workers MUST stop fetching when the root context is cancelled and finish (or
  safely abandon, relying on job leases/visibility timeouts) the current job. Jobs MUST be
  idempotent because a job interrupted by `SIGKILL` will be retried.
- Channels are closed only by their sole sender, after all producers have stopped.
- Probes follow [ADR backend-005](../backend/005-use-healthcheck.md): `/livez` for liveness, `/readyz`
  for readiness. Liveness MUST NOT depend on dependencies.
- Images use immutable version tags, never `latest`.
- If a forced stop is needed after the budget, call `srv.Close()` and log the abandoned work.

### Wiring in `main`

```go
func main() {
	if err := run(); err != nil {
		slog.Error("service stopped with error", "error", err)
		os.Exit(1)
	}
}

func run() error {
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
	defer stop()

	cfg := mustLoadConfig()
	db, err := openDB(ctx, cfg) // ping with 5s timeout
	if err != nil {
		return err
	}
	defer db.Close() // step 3, runs last

	var ready atomic.Bool
	mux := http.NewServeMux()
	mux.HandleFunc("GET /livez", func(w http.ResponseWriter, _ *http.Request) { w.WriteHeader(http.StatusOK) })
	mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, r *http.Request) {
		if !ready.Load() || db.PingContext(r.Context()) != nil {
			w.WriteHeader(http.StatusServiceUnavailable)
			return
		}
		w.WriteHeader(http.StatusOK)
	})
	mux.Handle("/", api.Routes(db))

	srv := NewServer(cfg.Addr, mux, cfg.Server) // timeouts per ADR golang-007
	workers := worker.NewPool(db, cfg.Workers)

	g, gctx := errgroup.WithContext(ctx)
	g.Go(func() error {
		if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
			return err
		}
		return nil
	})
	g.Go(func() error { return workers.Run(gctx) }) // returns when gctx is cancelled and jobs finish
	ready.Store(true)

	g.Go(func() error {
		<-gctx.Done() // signal received or a component failed
		return shutdown(&ready, srv, cfg.Shutdown)
	})
	return g.Wait()
}

func shutdown(ready *atomic.Bool, srv *http.Server, cfg ShutdownConfig) error {
	slog.Info("shutdown started")
	ctx, cancel := context.WithTimeout(context.Background(), cfg.Budget) // e.g. 25s
	defer cancel()

	// 1. fail readiness and let endpoints propagate
	ready.Store(false)
	select {
	case <-time.After(cfg.PropagationDelay): // e.g. 5s
	case <-ctx.Done():
	}

	// 2. drain HTTP; workers drain via the cancelled context in parallel
	if err := srv.Shutdown(ctx); err != nil {
		_ = srv.Close()
		return fmt.Errorf("http drain: %w", err)
	}
	slog.Info("http server drained")
	return nil
	// 3. deferred closes in run() release DB and other dependencies after g.Wait()
}
```

### Worker loop

```go
func (p *Pool) Run(ctx context.Context) error {
	var wg sync.WaitGroup
	for range p.size {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for {
				if ctx.Err() != nil {
					return // stop fetching new jobs
				}
				// Use a detached, bounded context so a job in progress can finish.
				jobCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), p.jobTimeout)
				err := p.processNext(jobCtx) // claims one job with FOR UPDATE SKIP LOCKED
				cancel()
				if errors.Is(err, ErrNoJob) {
					select {
					case <-ctx.Done():
					case <-time.After(p.pollInterval):
					}
				}
			}
		}()
	}
	wg.Wait()
	return nil
}
```

### Kubernetes

```yaml
spec:
  terminationGracePeriodSeconds: 30   # > shutdown budget (25s)
  containers:
    - name: app
      image: registry.example.com/app:1.14.2   # immutable tag
      livenessProbe:
        httpGet: { path: /livez, port: 8080 }
        periodSeconds: 10
        failureThreshold: 3
      readinessProbe:
        httpGet: { path: /readyz, port: 8080 }
        periodSeconds: 5
        failureThreshold: 1
```

A `preStop` sleep is not needed when the application implements the readiness propagation delay
itself (and distroless images have no `/bin/sleep`).

### Testing

Start the server on `httptest`/`:0`, issue a slow request, cancel the root context, and assert
that the slow request completes with `200`, new connections are refused, `/readyz` returned `503`
during the delay, and `run` returns within the budget.

## Consequences

### Positive
- Deployments and scale-downs do not drop in-flight requests or corrupt jobs.
- A fixed order makes shutdown predictable and debuggable.
- Uses standard library primitives (`signal.NotifyContext`, `Server.Shutdown`, `errgroup`) instead
  of a custom hook framework.

### Negative / Trade-offs
- Pods take up to the full budget to terminate, slowing rollouts slightly.
- Work longer than the budget is still cut off; such jobs need leases and idempotency.
- Budget values must be kept consistent across code config and manifests.

## Alternatives Considered
- **Priority-based hook registry** — flexible but hides ordering; the original implementation ran
  hooks concurrently, defeating priorities. Rejected in favour of explicit sequential code in `run`.
- **`preStop` sleep only** — works but requires a shell in the image and duplicates logic.

## References
- [http.Server.Shutdown](https://pkg.go.dev/net/http#Server.Shutdown)
- [signal.NotifyContext](https://pkg.go.dev/os/signal#NotifyContext)
- [Kubernetes pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
