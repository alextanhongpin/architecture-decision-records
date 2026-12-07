# ADR database-021: PostgreSQL-Centric Application Toolkit (DApp)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges the duplicate `database/021-postgres-app.md` and `database/021-postgres-app-new.md` (identical content). Related: [ADR golang-006](../golang/006-repository-pattern.md), [ADR golang-008](../golang/008-unit-of-work.md), [ADR database-006](006-migration.md), [ADR database-011](011-idempotency.md), [ADR database-024](024-postgres-job-queue.md), [ADR database-008](008-pessimistic-locking.md)

## Context

Our services rely on PostgreSQL for much more than CRUD: idempotency keys, locks, job queues,
outbox, feature flags, audit trails, sagas. Each team kept rebuilding these on top of
`database/sql`, with slightly different transaction handling and schemas. We want a small shared
toolkit, "DApp", that packages these database-backed building blocks behind one transaction
abstraction, with extension points, and that stays thin.

The two originals were byte-for-byte identical, so there is no "newer intent" to reconcile.
Several points in them conflicted with other decisions:

- `Initialize` ran migrations on application start, which conflicts with
  [ADR database-006](006-migration.md).
- The `Tx` interface had no `context.Context` (`Exec`, `Query` without `Context`), so deadlines
  and cancellation were lost.
- The topological sort prepended each component *after* its dependencies, producing the reverse
  order (dependents initialized first).
- The idempotency key was read from the JSON body instead of the `Idempotency-Key` header
  ([ADR database-011](011-idempotency.md)).
- A hook built JSON with `fmt.Sprintf` (injection-prone) and wrote to an ad-hoc `email_queue`
  table instead of the job queue ([ADR database-024](024-postgres-job-queue.md)).
- The DSN was hard-coded instead of coming from typed config
  ([ADR backend-010](../backend/010-config.md)).
- Responses used `snake_case` and `http.Error` with raw error text instead of the standard
  envelope.

## Decision

We provide **DApp**, a Go library with three parts:

1. a **transaction runner**;
2. a **component registry**: components declare dependencies and are initialized in
   dependency order;
3. an **ordered hook system**: hooks run inside the caller's transaction.

Components implement the database patterns we have standardized elsewhere. DApp contains no
business logic and no migration runner. Schema for its components ships as plain SQL migrations
that run in the normal migration pipeline step.

### Rules

- **Transactions**
  - All DApp operations take a `context.Context` and a `DBTX` (satisfied by both `*sql.DB` and
    `*sql.Tx`), so callers can compose several components in one transaction
    ([ADR golang-008](../golang/008-unit-of-work.md)).
  - `App.InTx` commits on success, rolls back on error or panic (re-panicking), and retries
    serialization failures and deadlocks (`40001`, `40P01`) up to 3 times.
- **Migrations**
  - DApp MUST NOT run migrations at startup.
  - Each component ships `migrations/*.up.sql` files with the standard
    `YYYYMMDDHHMMSS_description.up.sql` naming, copied into the service's migration directory and
    applied by the pipeline step ([ADR database-006](006-migration.md)).
  - At startup `App.Initialize` only verifies that the required schema version is present, and
    fails fast if it is not.
- **Components**
  - A component has a `Name()`, `Dependencies()` and `Init(ctx, *App)`.
  - Initialization order is a topological sort with cycle detection. Registration after
    `Initialize` is an error.
  - Components MUST NOT start goroutines in `Init`. Background loops (job workers, outbox
    relays, reapers) are started explicitly by `main` with the service's lifecycle context.
- **Hooks**
  - Hooks are registered per event name (`<component>.<pre|post>_<action>`, e.g.
    `auth.pre_register`) with an integer priority; lower runs first, ties keep registration order.
  - Hooks run inside the same transaction. A hook error aborts the operation.
  - Hooks MUST NOT perform network I/O. Side effects are enqueued as jobs in the transaction.
- **Configuration**
  - The DSN and pool settings come from the service's typed config struct, validated at startup
    ([ADR backend-010](../backend/010-config.md)).
  - DApp never reads environment variables itself.
- **HTTP**
  - DApp is transport-agnostic. Handlers that expose components use the standard response
    envelope, `camelCase` fields and error codes
    ([ADR backend-025](../backend/025-json-response.md)), with errors mapped at the transport
    layer.

### Components

| Component | Implements | Canonical ADR |
|---|---|---|
| `idempotency` | `Idempotency-Key` storage, request hash, 24 h replay | [database-011](011-idempotency.md) |
| `jobs` | Queue with `FOR UPDATE SKIP LOCKED`, leases, retries | [database-024](024-postgres-job-queue.md) |
| `outbox` | Transactional outbox and relay | [database-023](023-processing-outbox.md) |
| `locking` | Advisory locks and `FOR UPDATE` helpers | [database-008](008-pessimistic-locking.md) |
| `statemachine` | Guarded status transitions with history | [database-010](010-state-machine.md) |
| `audit` | Change history tables written in-transaction | [database-019](019-update.md) |
| `saga` | Saga state and compensation steps | [database-022](022-independent-schema.md) |
| `config`, `featureflags`, `experiments` | Runtime settings with cache and change history | — |
| `auth` | Users, password hashes (argon2id), sessions | — |
| `tagging` | Generic entity tags | — |

### Core API (essential code)

```go
package dapp

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"slices"
	"sort"
	"sync"
)

// DBTX is the subset of *sql.DB / *sql.Tx that components use.
type DBTX interface {
	ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
	QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

type Component interface {
	Name() string
	Dependencies() []string
	Init(ctx context.Context, app *App) error
}

type Hook interface {
	Run(ctx context.Context, tx DBTX, event string, data any) error
	Priority() int
}

type App struct {
	db          *sql.DB
	mu          sync.RWMutex
	components  map[string]Component
	hooks       map[string][]Hook
	initialized bool
}

var ErrAlreadyInitialized = errors.New("dapp: already initialized")

func New(db *sql.DB) *App {
	return &App{db: db, components: map[string]Component{}, hooks: map[string][]Hook{}}
}

func (a *App) Register(c Component) error {
	a.mu.Lock()
	defer a.mu.Unlock()
	if a.initialized {
		return fmt.Errorf("register %s: %w", c.Name(), ErrAlreadyInitialized)
	}
	a.components[c.Name()] = c
	return nil
}

func (a *App) RegisterHook(event string, h Hook) {
	a.mu.Lock()
	defer a.mu.Unlock()
	a.hooks[event] = append(a.hooks[event], h)
	sort.SliceStable(a.hooks[event], func(i, j int) bool {
		return a.hooks[event][i].Priority() < a.hooks[event][j].Priority()
	})
}

// Initialize verifies schema and initializes components, dependencies first.
func (a *App) Initialize(ctx context.Context, requiredSchema string) error {
	a.mu.Lock()
	defer a.mu.Unlock()
	if a.initialized {
		return nil
	}
	if err := a.checkSchema(ctx, requiredSchema); err != nil { // reads the migration table
		return fmt.Errorf("dapp schema check: %w", err)
	}
	ordered, err := a.dependencyOrder()
	if err != nil {
		return err
	}
	for _, c := range ordered {
		if err := c.Init(ctx, a); err != nil {
			return fmt.Errorf("init component %s: %w", c.Name(), err)
		}
	}
	a.initialized = true
	return nil
}

// dependencyOrder returns components with every dependency before its dependents.
func (a *App) dependencyOrder() ([]Component, error) {
	const (
		unvisited = iota
		visiting
		done
	)
	state := map[string]int{}
	var out []Component
	var visit func(name string, path []string) error
	visit = func(name string, path []string) error {
		switch state[name] {
		case visiting:
			return fmt.Errorf("dapp: dependency cycle %v", append(path, name))
		case done:
			return nil
		}
		c, ok := a.components[name]
		if !ok {
			return fmt.Errorf("dapp: component %q not registered (needed by %v)", name, path)
		}
		state[name] = visiting
		for _, dep := range c.Dependencies() {
			if err := visit(dep, append(path, name)); err != nil {
				return err
			}
		}
		state[name] = done
		out = append(out, c) // append after deps: dependencies come first
		return nil
	}
	names := make([]string, 0, len(a.components))
	for n := range a.components {
		names = append(names, n)
	}
	slices.Sort(names) // deterministic order
	for _, n := range names {
		if err := visit(n, nil); err != nil {
			return nil, err
		}
	}
	return out, nil
}

// InTx runs fn in a transaction; retries on serialization failure/deadlock.
func (a *App) InTx(ctx context.Context, fn func(tx *sql.Tx) error) error {
	return withRetry(ctx, 3, func() (err error) {
		tx, err := a.db.BeginTx(ctx, nil)
		if err != nil {
			return fmt.Errorf("begin: %w", err)
		}
		defer func() {
			if p := recover(); p != nil {
				_ = tx.Rollback()
				panic(p)
			}
		}()
		if err := fn(tx); err != nil {
			_ = tx.Rollback()
			return err
		}
		return tx.Commit()
	})
}

// RunHooks executes hooks for event inside tx, in priority order.
func (a *App) RunHooks(ctx context.Context, tx DBTX, event string, data any) error {
	a.mu.RLock()
	hooks := slices.Clone(a.hooks[event])
	a.mu.RUnlock()
	for _, h := range hooks {
		if err := h.Run(ctx, tx, event, data); err != nil {
			return fmt.Errorf("hook %T on %s: %w", h, event, err)
		}
	}
	return nil
}
```

### Usage

```go
func main() {
	cfg := config.MustLoad() // typed, validated (backend-010)
	db := postgres.MustOpen(cfg.Database)

	app := dapp.New(db)
	must(app.Register(auth.New()))
	must(app.Register(idempotency.New(24 * time.Hour)))
	must(app.Register(jobs.New()))
	app.RegisterHook("auth.pre_register", BlockedEmailHook{})
	app.RegisterHook("auth.post_register", WelcomeEmailHook{})
	must(app.Initialize(ctx, cfg.Database.RequiredSchema))

	go jobs.NewWorker(db, "emails", handlers).Run(ctx) // started explicitly
	// HTTP server setup ...
}

// WelcomeEmailHook enqueues a job in the registering transaction; no I/O here.
type WelcomeEmailHook struct{}

func (WelcomeEmailHook) Priority() int { return 20 }

func (WelcomeEmailHook) Run(ctx context.Context, tx dapp.DBTX, _ string, data any) error {
	u, ok := data.(auth.RegisteredUser)
	if !ok {
		return fmt.Errorf("welcome hook: unexpected payload %T", data)
	}
	_, err := jobs.Enqueue(ctx, tx, "send_welcome_email",
		map[string]any{"userId": u.ID}, // marshalled with encoding/json, never Sprintf
		jobs.Options{Queue: "emails", ExternalID: fmt.Sprintf("welcome-email:%d", u.ID)})
	return err
}
```

For idempotent endpoints, handlers read the key from the `Idempotency-Key` header and call
`idempotency.Execute(ctx, key, requestHash, fn)`. The component stores the response for 24 h and
returns `422 IDEMPOTENCY_KEY_MISMATCH` when the same key arrives with a different payload
([ADR database-011](011-idempotency.md)).

## Consequences

### Positive

- One tested implementation of each database pattern, consistent with its canonical ADR.
- Components compose in a single transaction, so cross-cutting writes (business row + job +
  outbox event + audit) are atomic.
- Hooks let services extend behavior (validation, side-effect enqueueing) without forking
  components.
- No hidden startup side effects: migrations stay in the pipeline, and goroutines are started
  explicitly.

### Negative / Trade-offs

- Services take a dependency on a shared library and its schema; component upgrades need
  coordinated migrations.
- Hooks are indirect control flow and are harder to trace than direct calls. We log hook
  execution at `debug` and keep hook counts small.
- More load on PostgreSQL as it takes on queue, locks and flags. Capacity planning must include
  them.

## Alternatives Considered

- **Each service builds its own:** maximum freedom, but duplicated bugs and inconsistent
  semantics (the situation that motivated this ADR).
- **Full application framework with DI container and auto-migration:** more magic than we
  want. It conflicts with the migration pipeline and explicit wiring.
- **External services per concern (Redis locks, broker, flag SaaS):** appropriate at larger
  scale. They lose transactional composition with business data.
