# ADR golang-004: Logger Management (No Global Mutable Logger)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-013](../backend/013-logging.md), [ADR golang-048](048-logging-errors.md), [ADR backend-002](../backend/002-correlation-id.md), [ADR golang-025](025-circular-buffer-logs.md)

## Context

The original version of this ADR was titled "use global log" but argued for dependency
injection and shipped a hand-written `Logger` interface, field constructors, JSON encoder and
test logger. Since Go 1.21 the standard library's `log/slog` provides all of that: structured
key-value logging, JSON output, levels, `With` for scoped attributes, context-aware methods and a
pluggable `slog.Handler`.

The remaining question is how code obtains a logger. Options:

1. A package-level global (`var log = ...`) mutated from anywhere.
2. Injecting a `*slog.Logger` through constructors.
3. Carrying request-scoped attributes via `context.Context`.

Globals hide dependencies, make tests racy (tests swap shared state) and invite reconfiguration
at runtime. Passing loggers in every function signature is noisy.

## Decision

We use `log/slog` directly, configured once at startup. Components receive a `*slog.Logger`
through their constructor/struct field; request-scoped attributes (`request_id`, `trace_id`)
travel in `context.Context` and are added by a context-aware handler. There is no custom logging
interface and no global mutable logger.

Rules:

- Code MUST log through `*slog.Logger`; third-party loggers (logrus, zap, zerolog) MUST NOT be
  introduced. A zap/zerolog-backed `slog.Handler` is acceptable if performance requires it.
- `main` builds the root logger once (JSON handler, level from config per
  [ADR backend-010](../backend/010-config.md)) with base attributes `service`, `env`,
  `version`, and MAY call `slog.SetDefault(root)` exactly once so stray library logs are
  structured. Nothing else may call `slog.SetDefault` or reassign a package-level logger.
- Long-lived components (services, repositories, workers) take a `Logger *slog.Logger` field and
  scope it with `logger.With("component", "user_service")`. A nil logger falls back to
  `slog.Default()`.
- Request-scoped attributes are put on the context by middleware and emitted by a handler
  wrapper; code logs with the `*Context` methods (`InfoContext`, `ErrorContext`) so the
  attributes appear automatically. Loggers are not passed as function parameters.
- Context keys MUST be unexported typed keys, never strings.
- Keys are `snake_case`; standard keys are `ts, level, msg, service, env, request_id, trace_id,
  error` (see [ADR backend-013](../backend/013-logging.md)).
- Errors are logged once, at the boundary that handles them (usually the transport layer or
  the application service orchestrating the use case); code that returns an error does not also
  log it ([ADR golang-048](048-logging-errors.md)).
- Secrets and PII (emails, tokens, passwords, full card numbers) MUST NOT be logged; log stable
  identifiers (`user_id`) instead.
- Libraries MUST NOT log by default; they return errors or accept an optional `*slog.Logger`.
- Runtime level changes, if needed, use a `slog.LevelVar` owned by `main`.

### Startup

```go
func newLogger(cfg Config) *slog.Logger {
	level := new(slog.LevelVar)
	level.Set(cfg.LogLevel) // parsed and validated with the rest of config

	h := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: level,
		ReplaceAttr: func(_ []string, a slog.Attr) slog.Attr {
			if a.Key == slog.TimeKey {
				a.Key = "ts"
			}
			return a
		},
	})
	return slog.New(contextHandler{h}).With(
		"service", cfg.ServiceName,
		"env", cfg.Env,
		"version", cfg.Version,
	)
}

func main() {
	cfg := mustLoadConfig()
	logger := newLogger(cfg)
	slog.SetDefault(logger) // once, here only

	svc := &user.Service{Repo: repo, Logger: logger.With("component", "user_service")}
	// ...
}
```

### Context-scoped attributes

```go
type ctxKey struct{}

// WithAttrs returns a context carrying extra log attributes.
func WithAttrs(ctx context.Context, attrs ...slog.Attr) context.Context {
	existing, _ := ctx.Value(ctxKey{}).([]slog.Attr)
	return context.WithValue(ctx, ctxKey{}, append(slices.Clone(existing), attrs...))
}

type contextHandler struct{ slog.Handler }

func (h contextHandler) Handle(ctx context.Context, r slog.Record) error {
	if attrs, ok := ctx.Value(ctxKey{}).([]slog.Attr); ok {
		r.AddAttrs(attrs...)
	}
	return h.Handler.Handle(ctx, r)
}

func (h contextHandler) WithAttrs(a []slog.Attr) slog.Handler { return contextHandler{h.Handler.WithAttrs(a)} }
func (h contextHandler) WithGroup(n string) slog.Handler      { return contextHandler{h.Handler.WithGroup(n)} }
```

The request-ID middleware ([ADR backend-002](../backend/002-correlation-id.md)) calls
`WithAttrs(ctx, slog.String("request_id", id))`; tracing middleware adds `trace_id`.

### Component usage

```go
type Service struct {
	Repo   Repository
	Logger *slog.Logger
}

func (s *Service) CreateUser(ctx context.Context, u *User) error {
	if err := u.Validate(); err != nil {
		return fmt.Errorf("create user: %w", err) // returned, not logged
	}
	if err := s.Repo.Save(ctx, u); err != nil {
		return fmt.Errorf("create user %s: %w", u.ID, err)
	}
	s.Logger.InfoContext(ctx, "user created", "user_id", u.ID)
	return nil
}
```

### Testing

Tests inject a logger writing to a buffer (or `slog.New(slog.DiscardHandler)` when output is
irrelevant) and assert on parsed JSON lines — no shared global state, so tests can run in
parallel.

```go
var buf bytes.Buffer
svc := &Service{Repo: fakeRepo{}, Logger: slog.New(slog.NewJSONHandler(&buf, nil))}

require.NoError(t, svc.CreateUser(ctx, &User{ID: "u1"}))

var line map[string]any
require.NoError(t, json.Unmarshal(buf.Bytes(), &line))
assert.Equal(t, "user created", line["msg"])
assert.Equal(t, "u1", line["user_id"])
```

## Consequences

### Positive
- No custom logging framework to maintain; one standard API across services and libraries.
- Dependencies are explicit; tests are isolated and parallel-safe.
- Request correlation is automatic via context, without threading loggers through every call.
- Output format and keys match the organization-wide logging standard.

### Negative / Trade-offs
- Constructors/structs carry a `Logger` field.
- Code that forgets the `*Context` variants loses request attributes; linters (`sloglint`)
  and review catch this.
- `slog.Default` still exists as process-wide state; we accept it only as a startup-time,
  set-once fallback.

## Alternatives Considered
- **Mutable global logger** — simplest, but hidden dependency, racy tests and runtime
  reconfiguration from anywhere. Rejected.
- **Custom `Logger` interface wrapping slog** — adds an abstraction with no benefit now that
  `slog.Handler` is the extension point. Rejected.
- **Logger stored in context** (`FromContext(ctx)`) — hides the dependency and fails silently
  when absent; we store attributes, not loggers, in context.

## References
- [log/slog package](https://pkg.go.dev/log/slog)
- [The Twelve-Factor App: Logs](https://12factor.net/logs)
