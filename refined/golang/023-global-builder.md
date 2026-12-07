# ADR golang-023: Build Globals Explicitly at the Composition Root

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-003](003-constructors-and-factories.md), [ADR golang-004](004-logger-management.md), [ADR golang-072](072-dependency-injection.md), [ADR backend-010](../backend/010-config.md)

## Context

The original note for this ADR was a single line: "Clear variables initialized later". It refers
to a recurring smell: package-level variables declared in one place and assigned later — in an
`init()` function, in `main`, or by a `Setup()` call that must happen first:

```go
var db *sql.DB          // nil until someone calls Setup
var cfg Config          // filled by init() from env
var client *http.Client // reassigned in tests

func Setup(dsn string) { db, _ = sql.Open("pgx", dsn) }
```

Such variables hide dependencies, make initialization order matter (nil pointer panics when a
caller forgets `Setup`), are mutated by tests (preventing `t.Parallel()`), and make it unclear
which value is in effect at any moment. They also contradict our canonical "no global mutable
config" rule ([ADR backend-010](../backend/010-config.md)) and the logger rule in
[ADR golang-004](004-logger-management.md).

## Decision

All runtime dependencies (config, loggers, database pools, clients, services) are built in one
place — the composition root in `main` (a `run` function or a small `app` builder) — and passed
explicitly to the components that need them. Package-level variables are only allowed when they
are initialized at declaration and never reassigned.

Rules:

- Package-level `var`s MUST be initialized in their declaration and treated as immutable:
  sentinel errors, compiled regexps (`regexp.MustCompile`), lookup tables, `embed.FS`. No package
  `var` may be assigned outside its declaration (enforced in review; linters such as
  `gochecknoglobals` with an allowlist help).
- No `init()` functions that read the environment, open connections or register mutable state.
  `init()` is acceptable only for pure registration required by a library (e.g. a database driver
  import) and for computing immutable tables.
- No `Setup()`/`Init()` functions that populate package globals. A package that needs a
  dependency exposes a type with fields or a constructor ([ADR golang-003](003-constructors-and-factories.md)).
- `main` stays tiny: it calls `run(ctx, os.Args, os.Getenv, os.Stdout) error`, which loads config,
  builds dependencies in order, wires them, and starts servers. Passing `getenv` and writers makes
  the root itself testable.
- Wiring is plain Go code; a DI container or code generator follows
  [ADR golang-072](072-dependency-injection.md) and is optional.
- The only process-wide state we accept is `slog.SetDefault` called once at startup
  ([ADR golang-004](004-logger-management.md)).
- Tests construct their own dependencies instead of overriding globals.

### Example

```go
// Allowed package-level values: initialized at declaration, never reassigned.
var (
	ErrNotFound = errors.New("user: not found")
	slugRe      = regexp.MustCompile(`^[a-z0-9-]+$`)
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
	defer stop()
	if err := run(ctx, os.Getenv, os.Stdout); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}

func run(ctx context.Context, getenv func(string) string, stdout io.Writer) error {
	cfg, err := config.Load(getenv) // typed, validated, fail fast
	if err != nil {
		return err
	}
	logger := newLogger(stdout, cfg)
	slog.SetDefault(logger)

	db, err := postgres.Open(ctx, cfg.DatabaseURL)
	if err != nil {
		return err
	}
	defer db.Close()

	users := &postgres.UserRepository{DB: db}
	svc := &user.Service{Repo: users, Logger: logger.With("component", "user_service")}
	srv := httpserver.New(cfg.HTTP, api.Routes(svc, logger))

	return serve(ctx, srv, cfg.Shutdown) // graceful shutdown per ADR golang-005
}
```

Anti-pattern:

```go
var userService *user.Service // assigned in main, read by handlers: hidden, order-dependent

func init() { cfg = loadFromEnv() } // side effects at import time
```

## Consequences

### Positive
- Initialization order is visible in one function; no nil-global panics.
- Dependencies are explicit, so components are testable in isolation and in parallel.
- `run` can be tested end to end with fake environment and writers.

### Negative / Trade-offs
- More parameters/fields to thread through constructors.
- The composition root grows with the service; split it into small `build*` helpers when needed.

## Alternatives Considered
- **Package globals with `Setup()`** — convenient, but hidden coupling and order dependence.
  Rejected.
- **Service locator / global registry** — same problems with an extra indirection. Rejected.

## References
- Mat Ryer, [How I write HTTP services in Go after 13 years](https://grafana.com/blog/2024/02/09/how-i-write-http-services-in-go-after-13-years/)
- Peter Bourgon, [A theory of modern Go](https://peter.bourgon.org/blog/2017/06/09/theory-of-modern-go.html)
