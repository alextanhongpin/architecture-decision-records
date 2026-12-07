# ADR golang-072: Dependency Injection

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-085](085-container.md) (container package rules), [ADR golang-076](076-public-fields.md), [ADR golang-086](086-remove-constructor.md), [ADR golang-024](024-use-concrete-dependencies.md), [ADR backend-010](../backend/010-config.md), [ADR golang-067](067-test-main.md)

## Context

We want code that is testable and loosely coupled, without a DI framework. The original ADR
described a container, but it had several problems:

- It loaded config lazily with silent defaults (`getEnv("DATABASE_URL", "postgres://localhost…")`),
  which contradicts the canonical config rule (typed struct, validated at startup, fail fast).
- It **panicked** inside `sync.Once` on connection failure, so failures surfaced at the first
  request instead of at boot.
- Its repository, service and handler sections repeated the user CRUD example with snake_case
  JSON tags.
- Its test container used deprecated testcontainers APIs and inline DDL.

## Decision

We use **manual dependency injection** wired in one **composition root** (the `container`
package, details in [ADR golang-085](085-container.md)). Components declare their dependencies
as **public fields** typed by small consumer-side interfaces or concrete types
(ADR golang-024, ADR golang-076). Infrastructure is created **once at startup**, and any
failure stops startup with an error.

Rules:

- **No DI frameworks** or reflection-based injection. Wiring is plain Go that the compiler
  checks.
- **Config:** `main` parses env vars into a typed `Config` and validates it before anything
  else (ADR backend-010). Required values have **no defaults**. The container receives the
  config and doesn't read env vars ad hoc.
- **Lifetimes:**
  - *Singleton:* infrastructure (`*sql.DB`, Redis client, HTTP client, logger) and stateless
    services, repositories and handlers. They are created once and shared.
  - *Per call:* requests, entities and value objects. These are not managed by the container.
- **Fail fast:** infrastructure constructors return errors. The container opens and pings
  connections in `New`, and `main` exits non-zero on error. No `panic` in wiring code.
- **Cleanup:** the container records closers in creation order and closes them in reverse on
  shutdown (ADR golang-005), joining errors with `errors.Join`.
- **Dependencies are fields, not hidden lookups:** components never call the container
  themselves (no service locator). Only `main` and tests touch the container.
- **Interfaces belong to consumers** and stay small. Mocks/fakes are passed by setting the
  field in tests.

```go
package container

type Container struct {
	Config Config
	Logger *slog.Logger
	DB     *sql.DB
	Redis  *redis.Client

	closers []func() error
}

func New(ctx context.Context, cfg Config) (*Container, error) {
	c := &Container{Config: cfg}
	c.Logger = slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: cfg.LogLevel})).
		With("service", cfg.Service, "env", cfg.Env)

	db, err := sql.Open("pgx", cfg.DatabaseURL)
	if err != nil {
		return nil, fmt.Errorf("opening database: %w", err)
	}
	c.closers = append(c.closers, db.Close)
	db.SetMaxOpenConns(cfg.DBMaxOpenConns)
	if err := db.PingContext(ctx); err != nil {
		return nil, errors.Join(fmt.Errorf("pinging database: %w", err), c.Close())
	}
	c.DB = db

	opts, err := redis.ParseURL(cfg.RedisURL)
	if err != nil {
		return nil, errors.Join(fmt.Errorf("parsing redis url: %w", err), c.Close())
	}
	c.Redis = redis.NewClient(opts)
	c.closers = append(c.closers, c.Redis.Close)
	if err := c.Redis.Ping(ctx).Err(); err != nil {
		return nil, errors.Join(fmt.Errorf("pinging redis: %w", err), c.Close())
	}
	return c, nil
}

// Application components: plain struct literals with public dependency fields.
func (c *Container) UserHandler() *handler.User {
	repo := &repository.User{DB: c.DB}
	svc := &usecase.RegisterUser{Users: repo, Cache: c.Redis}
	return &handler.User{Register: svc}
}

func (c *Container) Close() error {
	var errs []error
	for i := len(c.closers) - 1; i >= 0; i-- {
		errs = append(errs, c.closers[i]())
	}
	return errors.Join(errs...)
}
```

```go
func main() {
	if err := run(context.Background()); err != nil {
		slog.Error("startup failed", "error", err)
		os.Exit(1)
	}
}

func run(ctx context.Context) error {
	cfg, err := config.Load() // parse + validate env, fail fast
	if err != nil {
		return err
	}
	c, err := container.New(ctx, cfg)
	if err != nil {
		return err
	}
	defer c.Close()
	return server.Run(ctx, c.Config.HTTP, c.Routes())
}
```

**Tests:** unit tests build components directly with fakes in the public fields. Integration
tests build a real container from a `Config` that points at testcontainers instances
(ADR golang-067). The schema comes from the real migrations.

## Consequences

### Positive
- The dependency graph is explicit, checked at compile time, and easy to read in one place.
- Misconfiguration and unreachable dependencies fail at boot, not on the first request.
- Tests substitute dependencies by assigning a field, with no framework involved.

### Negative / Trade-offs
- Wiring code grows with the application. We keep it organized by feature inside the
  container package.
- Eager connection at startup means a dependency outage blocks deploys. The readiness probe
  (`/readyz`) handles runtime outages separately.

## Alternatives Considered
- **DI frameworks (wire, fx, dig):** code generation or runtime reflection, for little gain at
  our scale. `wire` remains an option if wiring becomes very large.
- **Lazy singletons that panic on failure** (the original design): failures surface late
  and crash in-flight requests.
- **Global variables per dependency:** hidden coupling and hard to test.
