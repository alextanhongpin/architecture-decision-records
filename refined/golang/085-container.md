# ADR golang-085: Centralized Container

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-072](072-dependency-injection.md) (DI approach, owner), [ADR golang-076](076-public-fields.md), [ADR golang-086](086-remove-constructor.md), [ADR backend-010](../backend/010-config.md)

## Context

If construction logic is spread across packages, those packages import infrastructure they
don't need. For example, an action package's `NewLogin(db *sql.DB)` builds its own repository
and imports `database/sql`. Config also gets read wherever it's needed. The original note
proposed a `container` package that constructs all dependencies (controllers, actions,
repositories), uses `sync.OnceValue` for singletons, hides configuration, and offered a choice
between lazy env loading (late, delayed errors) and loading at init (panics if values are
missing, "more secure").

## Decision

All construction happens in a single **`container` package** (the composition root).
Application packages declare dependencies as public fields and have **no constructors that
build their own dependencies**. Configuration is loaded **once at startup** and validated
(the fail-fast choice), and is never read outside the config and container packages.

Rules:

- Only `main`, the container and tests construct components. Packages such as `usecase`,
  `handler` and `repository` MUST NOT import infrastructure only to build their own
  dependencies.
- Components expose dependencies as public fields (ADR golang-076). Instead of
  `NewLogin(db)`, the container writes `&usecase.Login{Repo: &repository.Login{DB: db}}`.
  Constructors that just accept the dependencies are redundant and removed (ADR golang-086).
- Config is parsed and validated before the container is built (ADR backend-010). Lazy
  env reads are not allowed. Missing values fail startup with a clear error, not a panic.
- Config values reach components as explicit fields. The container does not export a global
  config, and there is no package-level config variable.
- Shared components are singletons. They are built once in `container.New`, or with
  `sync.OnceValue` / `sync.OnceValues` accessors for components that are expensive or
  optional. Their errors propagate to startup.
- The container exposes ready-made components (`c.LoginHandler()`, `c.Routes()`), not
  factories that callers must configure.

```go
type Container struct {
	cfg   config.Config
	db    *sql.DB
	login func() *handler.Login
}

func New(ctx context.Context, cfg config.Config) (*Container, error) {
	db, err := openDB(ctx, cfg.Database)
	if err != nil {
		return nil, err
	}
	c := &Container{cfg: cfg, db: db}
	c.login = sync.OnceValue(func() *handler.Login {
		return &handler.Login{
			Login: &usecase.Login{
				Repo:     &repository.Login{DB: c.db},
				TokenTTL: c.cfg.Auth.TokenTTL,
			},
		}
	})
	return c, nil
}

func (c *Container) LoginHandler() *handler.Login { return c.login() }
```

## Consequences

### Positive
- Application packages stay free of infrastructure imports and construction code.
- Config is validated once, and missing values stop the deploy rather than a late request.
- Singletons and wiring live in one place.

### Negative / Trade-offs
- The container package imports everything and grows with the app. Split it by feature into
  several files.
- Nil dependencies are only detected when the graph is built. A test that builds every
  container accessor catches them.

## Alternatives Considered
- **Lazy env loading in each component:** errors appear late, and config reads are scattered.
- **Constructors in each package that take infrastructure:** couples packages to
  infrastructure.
