# ADR golang-007: Timeouts

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Owner of the "Timeouts" canonical decision. Related: [ADR golang-005](005-graceful-shutdown.md), [ADR golang-027](027-retry-mechanism.md), [ADR golang-060](060-context.md)

## Context

Go's `http.Server`, `http.Client` (including `http.DefaultClient`) and `database/sql` do not
enforce timeouts by default. Without them:

- slow or malicious clients (slowloris) hold connections and file descriptors forever;
- calls to a slow dependency block goroutines indefinitely and cascade failures upstream;
- shutdown cannot complete because in-flight work never ends.

The original ADR also contained patterns we no longer accept: a custom timeout middleware that
wrote to the `ResponseWriter` from two goroutines (a data race), responding `408` for server-side
timeouts (408 means the *client* was too slow to send its request), a retrying HTTP client that
retried non-idempotent requests and leaked response bodies, and helpers that leaked goroutines
after the deadline fired.

## Decision

Every outbound call carries a `context.Context` deadline, and every server sets read/write
timeouts. Timeouts are layered: transport-level limits are a safety net; the context deadline is
the primary control and is propagated end to end.

### Rules

1. **Context everywhere.** All I/O functions take `ctx context.Context` as their first parameter
   and use context-aware APIs (`http.NewRequestWithContext`, `QueryContext`, `ExecContext`,
   `BeginTx`, gRPC calls with ctx). Code MUST NOT use `context.Background()` inside request
   paths.
2. **Outbound calls MUST have a deadline.** If the incoming context has no deadline (e.g.
   background jobs), the caller sets one with `context.WithTimeout`. Each dependency client
   defines a default per-call timeout and applies `min(remaining budget, default)`.
3. **HTTP servers MUST set** `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout` and
   `IdleTimeout`, plus a per-request handler deadline. `WriteTimeout` MUST be greater than the
   handler deadline so the timeout response can still be written.
4. **Handler deadline** is applied with `http.TimeoutHandler` (responds `503`) or a middleware that
   only sets `context.WithTimeout` on the request; handlers must honour `ctx.Done()`. Never write to
   the `ResponseWriter` from a second goroutine.
5. **HTTP clients MUST NOT** be `http.DefaultClient` or `&http.Client{}`; they set dial, TLS
   handshake and response-header timeouts on the transport and a `Client.Timeout` as an upper bound.
6. **Databases:** every query uses a context; additionally set a server-side
   `statement_timeout` (Postgres) / `max_execution_time` (MySQL) as a backstop, and pool limits
   (`SetConnMaxLifetime`, `SetConnMaxIdleTime`).
7. **Timeout errors** are detected with `errors.Is(err, context.DeadlineExceeded)` and mapped at the
   transport layer: our own handler deadline → `503`/`504` with error code `TIMEOUT`; client
   disconnected (`context.Canceled`) → log at debug, no response needed.
8. **Retries** are out of scope here and follow [ADR golang-027](027-retry-mechanism.md); a retry
   loop MUST stay within the caller's overall deadline.
9. Long-running loops check `ctx.Err()` between units of work; `time.Sleep` in request paths is
   replaced by `select` on `ctx.Done()` and a timer.

### Default values

Defaults live in the typed config ([ADR backend-010](../backend/010-config.md)) and may be tuned
per service.

| Layer | Setting | Default |
|---|---|---|
| HTTP server | `ReadHeaderTimeout` | 5s |
| | `ReadTimeout` | 15s |
| | handler deadline | 10s |
| | `WriteTimeout` | 15s (must exceed handler deadline) |
| | `IdleTimeout` | 60s |
| HTTP client | dial / TLS handshake | 5s / 5s |
| | `ResponseHeaderTimeout` | 10s |
| | `Client.Timeout` (upper bound) | 30s |
| | per-call context deadline | 2–10s depending on dependency SLO |
| Database | ping on startup | 5s |
| | per-query context deadline | 5s (OLTP) |
| | server `statement_timeout` | 30s |
| Shutdown | total drain budget | see [ADR golang-005](005-graceful-shutdown.md) |

### HTTP server

```go
func NewServer(addr string, h http.Handler, cfg ServerConfig) *http.Server {
	// Handler deadline: TimeoutHandler cancels r.Context() and writes 503 safely.
	h = http.TimeoutHandler(h, cfg.HandlerTimeout,
		`{"data":null,"error":{"code":"TIMEOUT","message":"request timed out"}}`)

	return &http.Server{
		Addr:              addr,
		Handler:           h,
		ReadHeaderTimeout: cfg.ReadHeaderTimeout,
		ReadTimeout:       cfg.ReadTimeout,
		WriteTimeout:      cfg.WriteTimeout, // > HandlerTimeout
		IdleTimeout:       cfg.IdleTimeout,
		MaxHeaderBytes:    1 << 20,
	}
}
```

For streaming endpoints that cannot use `http.TimeoutHandler`, use
`http.NewResponseController(w).SetWriteDeadline(...)` per request instead of disabling
`WriteTimeout` globally.

### HTTP client

```go
func NewHTTPClient(cfg ClientConfig) *http.Client {
	return &http.Client{
		Timeout: cfg.Timeout, // upper bound for the whole exchange
		Transport: &http.Transport{
			Proxy:                 http.ProxyFromEnvironment,
			DialContext:           (&net.Dialer{Timeout: cfg.DialTimeout, KeepAlive: 30 * time.Second}).DialContext,
			TLSHandshakeTimeout:   cfg.TLSHandshakeTimeout,
			ResponseHeaderTimeout: cfg.ResponseHeaderTimeout,
			IdleConnTimeout:       90 * time.Second,
			MaxIdleConnsPerHost:   cfg.MaxIdleConnsPerHost,
		},
	}
}

func (c *PaymentClient) Charge(ctx context.Context, req ChargeRequest) (*ChargeResult, error) {
	ctx, cancel := context.WithTimeout(ctx, c.callTimeout) // never exceeds caller's deadline
	defer cancel()

	httpReq, err := http.NewRequestWithContext(ctx, http.MethodPost, c.baseURL+"/charges", encode(req))
	if err != nil {
		return nil, fmt.Errorf("payment: build request: %w", err)
	}
	resp, err := c.http.Do(httpReq)
	if err != nil {
		return nil, fmt.Errorf("payment: charge: %w", err) // errors.Is(err, context.DeadlineExceeded) works
	}
	defer resp.Body.Close()
	return decodeCharge(resp)
}
```

### Database

```go
func (r *UserRepo) Get(ctx context.Context, id string) (*User, error) {
	ctx, cancel := context.WithTimeout(ctx, r.queryTimeout)
	defer cancel()

	var u User
	err := r.db.QueryRowContext(ctx, `SELECT id, email FROM users WHERE id = $1`, id).Scan(&u.ID, &u.Email)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, ErrUserNotFound
	}
	if err != nil {
		return nil, fmt.Errorf("get user %s: %w", id, err)
	}
	return &u, nil
}
```

DSN backstop for Postgres: `...?options=-c%20statement_timeout%3D30000`.

### Fan-out within a budget

Use `errgroup.WithContext` so the first failure or the deadline cancels the siblings, and every
goroutine exits (no leaks):

```go
func (s *Service) Dashboard(ctx context.Context, id string) (*Dashboard, error) {
	ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
	defer cancel()

	var d Dashboard
	g, ctx := errgroup.WithContext(ctx)
	g.Go(func() (err error) { d.Profile, err = s.profiles.Get(ctx, id); return })
	g.Go(func() (err error) { d.Orders, err = s.orders.Recent(ctx, id); return })
	if err := g.Wait(); err != nil {
		return nil, fmt.Errorf("dashboard %s: %w", id, err)
	}
	return &d, nil
}
```

### Testing

Use `httptest.Server` with handlers that block on `r.Context().Done()` and assert
`errors.Is(err, context.DeadlineExceeded)` with short deadlines (milliseconds). Prefer
`testing/synctest` (Go 1.25+) for deterministic timer-based tests instead of real sleeps.

## Consequences

### Positive
- Bounded resource usage per request; slow clients and dependencies cannot exhaust the process.
- Failures surface quickly and predictably, enabling retries, fallbacks and clean shutdown.
- A single propagated deadline gives each request an end-to-end time budget.

### Negative / Trade-offs
- Values need tuning per dependency and must be revisited when SLOs change.
- Too-aggressive timeouts cause false failures; operations interrupted mid-way must be idempotent
  or transactional.
- Every I/O signature carries a context parameter.

## Alternatives Considered
- **Only `http.Client.Timeout`** — a single coarse limit that ignores the caller's remaining budget
  and does not cover databases. Kept only as an upper bound.
- **Custom goroutine-based timeout middleware** — racy on `ResponseWriter`; replaced by
  `http.TimeoutHandler`/context deadlines.
- **Cascading/decaying timeout helpers** — harder to reason about than propagating one deadline.

## References
- [The complete guide to Go net/http timeouts (Cloudflare)](https://blog.cloudflare.com/the-complete-guide-to-golang-net-http-timeouts/)
- [context package](https://pkg.go.dev/context)
- [errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)
