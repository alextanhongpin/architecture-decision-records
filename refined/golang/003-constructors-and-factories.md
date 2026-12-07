# ADR golang-003: Constructors and Factory Patterns

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-086](086-remove-constructor.md), [ADR golang-023](023-global-builder.md), [ADR golang-024](024-concrete-dependencies.md)

## Context

Go has no language-level constructors. Teams invent their own creation styles — `New*`
functions, factories, builders, registries, functional options — and apply them inconsistently.
Two failure modes recur:

- Every struct gets a `New` function with a long positional argument list, private fields and
  getters, even when a struct literal would do (see [ADR golang-086](086-remove-constructor.md)).
- Objects that *do* have invariants are created with literals and skip validation.

We need a single rule for choosing the simplest creation pattern that keeps objects valid.

## Decision

Pick the simplest pattern that guarantees a valid object, in this order of preference:
zero value → struct literal → `New` constructor → factory/registry → builder.

Rules:

1. **Zero value / struct literal (default).** If the zero value is useful, or all fields are
   plain data with no cross-field invariants, export the fields and use a literal. No
   constructor.
2. **`New` constructor** when, and only when, the type has invariants to enforce, required
   dependencies, or internal state to initialize (maps, channels, mutex-guarded caches).
   - Naming: `NewT` returns `*T` (or `T` for small value types); variants are named for the
     strategy (`NewUserFromEmail`). We do not use a `Make` prefix.
   - Constructors that can fail MUST return `(T, error)`; errors are domain errors wrapped per
     [ADR golang-018](018-errors-management.md).
   - At most ~3 positional parameters. Beyond that, take an options/config struct with exported,
     named fields and documented defaults.
   - `MustNewT` variants MAY exist only for package-level initialization where failure is a
     programmer error (e.g. compiling a constant regexp).
   - Constructors MUST NOT perform I/O beyond what is needed to validate (no network calls in a
     constructor that tests must stub); opening connections belongs in `main`/the composition
     root.
3. **Factory function / registry** when several implementations of one interface are selected at
   runtime (e.g. by config). A registry is a map from name to factory, populated explicitly at
   startup — not via `init()` side effects.
4. **Abstract factory** only for families of related objects that must vary together (e.g.
   production vs sandbox providers). Rare.
5. **Builder** only when construction is genuinely multi-step or must be validated as a whole at
   `Build()`. A builder MUST validate in `Build() (T, error)` and MUST NOT be shared across
   goroutines. Do not use a builder as a substitute for an options struct.
6. **Functional options** follow [ADR golang-063](063-functional-options.md); within application
   code we prefer an options struct.
7. Getters/setters for plain data are not used; expose fields instead and protect behavior with
   interfaces.

### Examples

Struct literal, no constructor:

```go
type RetryOptions struct {
	Attempts int           // 0 means DefaultAttempts
	Backoff  time.Duration // 0 means DefaultBackoff
}

opts := retry.RetryOptions{Attempts: 5}
```

Constructor that enforces invariants:

```go
var ErrInvalidEmail = errors.New("user: invalid email")

type User struct {
	ID        string
	Email     string
	CreatedAt time.Time
}

func NewUser(id, email string, now time.Time) (*User, error) {
	if !strings.Contains(email, "@") {
		return nil, fmt.Errorf("%w: %q", ErrInvalidEmail, email)
	}
	return &User{ID: id, Email: email, CreatedAt: now}, nil
}
```

Options struct instead of many positional parameters:

```go
type ClientOptions struct {
	BaseURL   string        // required
	Timeout   time.Duration // default 10s
	UserAgent string        // default "app/1.0"
}

func NewClient(opts ClientOptions) (*Client, error) {
	if opts.BaseURL == "" {
		return nil, errors.New("client: BaseURL is required")
	}
	if opts.Timeout == 0 {
		opts.Timeout = 10 * time.Second
	}
	if opts.UserAgent == "" {
		opts.UserAgent = "app/1.0"
	}
	return &Client{
		opts: opts,
		http: &http.Client{Timeout: opts.Timeout},
	}, nil
}
```

Registry selected at runtime:

```go
type Notifier interface {
	Notify(ctx context.Context, to, msg string) error
}

type NotifierFactory func(cfg map[string]string) (Notifier, error)

type Registry struct{ factories map[string]NotifierFactory }

func NewRegistry() *Registry { return &Registry{factories: map[string]NotifierFactory{}} }

func (r *Registry) Register(name string, f NotifierFactory) { r.factories[name] = f }

func (r *Registry) Create(name string, cfg map[string]string) (Notifier, error) {
	f, ok := r.factories[name]
	if !ok {
		return nil, fmt.Errorf("notifier: unknown type %q", name)
	}
	return f(cfg)
}

// main.go
reg := notify.NewRegistry()
reg.Register("email", email.NewNotifier)
reg.Register("sms", sms.NewNotifier)
n, err := reg.Create(cfg.NotifierType, cfg.NotifierConfig)
```

Builder with whole-object validation:

```go
type QueryBuilder struct {
	table string
	where []string
	limit int
}

func (b *QueryBuilder) From(t string) *QueryBuilder      { b.table = t; return b }
func (b *QueryBuilder) Where(c string) *QueryBuilder     { b.where = append(b.where, c); return b }
func (b *QueryBuilder) Limit(n int) *QueryBuilder        { b.limit = n; return b }

func (b *QueryBuilder) Build() (Query, error) {
	if b.table == "" {
		return Query{}, errors.New("query: table is required")
	}
	return Query{Table: b.table, Where: slices.Clone(b.where), Limit: b.limit}, nil
}
```

Constructors are tested with table-driven tests asserting both the happy path and each
invariant (`errors.Is(err, ErrInvalidEmail)`), not by matching error strings.

## Consequences

### Positive
- Most types need no creation code at all; literals are readable and order-independent.
- Where constructors exist, they signal real invariants and are the only way to get a valid
  object.
- Runtime selection of implementations is explicit and testable.

### Negative / Trade-offs
- Exported fields can be mutated after construction; we rely on interfaces and code review
  rather than getters to control behavior.
- Choosing between patterns still needs judgment; reviewers enforce the preference order.

## Alternatives Considered
- **Constructor for every struct with private fields and getters** — verbose, positional,
  and hides nothing useful for plain data. Rejected (see ADR golang-086).
- **Builders everywhere** — fluent but adds a parallel type for every struct and defers errors.
  Restricted to multi-step construction.

## References
- [Effective Go — Composite literals](https://go.dev/doc/effective_go#composite_literals)
- [Go Proverbs — Make the zero value useful](https://go-proverbs.github.io/)
