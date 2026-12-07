# ADR golang-086: Remove Unnecessary Constructors

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-035](035-constructor.md) (constructor rules), [ADR golang-003](003-constructors-and-factories.md), [ADR golang-023](023-global-builder.md), [ADR golang-076](076-public-fields.md)

## Context

The original note was two sentences: "Constructors are bad, especially those that require external
dependencies. It is also redundant to accept all values for the struct fields — just make all
public." Two problems are behind it:

1. **Pass-through constructors.** `NewClient(baseURL, timeout, retries, logger)` only copies its
   arguments into private fields. It adds code, forces positional arguments (easy to swap two
   `time.Duration`s), and breaks every call site when a field is added — while a struct literal
   with public, named fields does the same job.
2. **Constructors that acquire external dependencies.** `NewService()` that opens its own database
   connection, reads environment variables or dials a remote service hides dependencies, performs
   I/O at construction time, and makes the type hard to test or reuse.

Taken literally ("constructors are bad"), the note would conflict with
[ADR golang-035](035-constructor.md) and [ADR golang-003](003-constructors-and-factories.md), which
still allow constructors where they protect invariants. This ADR records the reconciled position.

## Decision

Delete constructors that only copy arguments into fields, and never let a constructor acquire its
own external dependencies. Use exported fields and struct literals by default; keep a `New` function
only when invariants or internal state require it, exactly as defined in
[ADR golang-035](035-constructor.md).

Rules:

- A constructor whose body is only `return &T{a: a, b: b, ...}` MUST be removed; export the fields
  and use a literal.
- Constructors MUST NOT create their own external dependencies (DB pools, HTTP clients, Redis
  clients, loggers, config from the environment). Dependencies are built in the composition root
  ([ADR golang-023](023-global-builder.md)) and passed in as fields.
- Prefer a useful zero value with documented defaults applied lazily (`cmp.Or(c.Timeout, 10*time.Second)`)
  over a constructor that sets defaults.
- A `New` function is kept only when it validates invariants (returning `(T, error)`), initializes
  unexported state (maps, channels, mutex-guarded caches), or enforces a mandatory dependency with no
  sensible default — per ADR golang-035.
- Exported fields are set at construction and not mutated afterwards by convention; consumers depend
  on small interfaces that expose behavior, not fields ([ADR golang-076](076-public-fields.md)).

### Before

```go
type Notifier struct {
	client  *http.Client
	baseURL string
	timeout time.Duration
	logger  *slog.Logger
}

func NewNotifier(baseURL string, timeout time.Duration) *Notifier {
	return &Notifier{
		client:  &http.Client{},                                   // hidden dependency
		baseURL: baseURL,
		timeout: timeout,
		logger:  slog.New(slog.NewJSONHandler(os.Stdout, nil)),    // hidden dependency
	}
}
```

### After

```go
type Notifier struct {
	Client  *http.Client  // required; built in main with timeouts (ADR golang-007)
	BaseURL string        // required
	Timeout time.Duration // optional; default 5s
	Logger  *slog.Logger  // optional; default slog.Default()
}

func (n *Notifier) Notify(ctx context.Context, msg Message) error {
	ctx, cancel := context.WithTimeout(ctx, cmp.Or(n.Timeout, 5*time.Second))
	defer cancel()
	// ...
}

// composition root
notifier := &notify.Notifier{Client: httpClient, BaseURL: cfg.NotifyURL, Logger: logger}
```

### When a constructor stays

```go
// Validates an invariant and initializes internal state: keep the constructor.
func NewLimiter(rate int, burst int) (*Limiter, error) {
	if rate <= 0 || burst <= 0 {
		return nil, errors.New("limiter: rate and burst must be positive")
	}
	return &Limiter{rate: rate, burst: burst, buckets: make(map[string]*bucket)}, nil
}
```

## Consequences

### Positive
- Less boilerplate; call sites name every field and survive new optional fields.
- Dependencies are explicit and injected, so types are easy to test.
- No I/O at construction time.

### Negative / Trade-offs
- Exported fields can be mutated after construction; we rely on convention and interfaces.
- Missing required fields are detected at first use (or by an explicit `Validate`) instead of at
  compile time.

## Alternatives Considered
- **Ban constructors entirely** (literal reading of the original note) — loses invariant
  enforcement for types that need it. Rejected in favour of ADR golang-035's criteria.
- **Functional options** — see [ADR golang-063](063-functional-option.md); heavier than an exported
  field for most cases.
