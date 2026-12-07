# ADR architecture-019: Reusable Architecture (CAGE)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-014](014-feature-driven-architecture.md), [ADR architecture-011](011-modular-monolith.md), [ADR architecture-001](001-step-driven-development.md), [ADR architecture-007](007-system-flow.md)

## Context

We tried clean, onion and hexagonal architecture. Each has merits, but each also brought layers and
indirection that did not match how we work, and engineers often invent their own variations that
only the author understands. The results:

- high cognitive load when starting a project and analysis paralysis over structure;
- inconsistent patterns across projects and teams;
- the same structural decisions re-made in every repository;
- slow knowledge transfer.

We want one small, pragmatic template for Go services that every project uses.

## Decision

We adopt **CAGE — Controller, Action, Gateway, Entity** — as the standard layout of a feature package
inside a module ([ADR architecture-011](011-modular-monolith.md)), organized by feature
([ADR architecture-014](014-feature-driven-architecture.md)).

| Component | Responsibility | Depends on |
|---|---|---|
| **Controller** | Transport: decode/validate shape, call one action, map errors to HTTP, encode the standard envelope | Action |
| **Action** | One business operation (`Exec`), written as steps ([ADR architecture-001](001-step-driven-development.md)), orchestrating the flow ([ADR architecture-007](007-system-flow.md)) | Entities, a consumer-defined gateway interface |
| **Gateway** | All external I/O for the feature: database (with transactions), cache, other modules, third-party APIs, job enqueueing. Accepts and returns entities | Adapters (`*sql.DB`, clients) |
| **Entity** | Domain types with behavior and invariants; no I/O | Nothing |

### Rules

1. **Actions depend on interfaces they define**, listing only the gateway methods they use. The
   concrete gateway satisfies them implicitly; tests use fakes.
2. **One action per write use case**, public method `Exec(ctx, req) (resp, error)`.
3. **Gateways own atomicity.** A gateway method that must change several rows (or enqueue a job/
   outbox event) does so in one transaction; actions never see `*sql.Tx`.
4. **Errors:** entities/actions return sentinel or typed domain errors; gateways translate driver
   errors (`sql.ErrNoRows` → `ErrUserNotFound`, unique violation → `ErrEmailAlreadyExists`) and wrap
   everything else with `%w`; controllers map with `errors.Is/As` to the envelope with
   `SCREAMING_SNAKE_CASE` codes ([ADR golang-018](../golang/018-errors-management.md), [ADR backend-025](../backend/025-json-response.md)).
5. **Errors from the gateway are not masked.** Only "not found" becomes `ErrInvalidCredentials` in
   login; infrastructure errors propagate as internal errors.
6. **Response types are explicit DTOs** with `camelCase` JSON; entities with sensitive or internal
   fields (password hash, lockout counters) are never encoded directly.
7. **Shared nothing between feature packages.** Each package (`authentication`, `order`, `search`)
   defines its own errors and its own gateway; gateways are never shared across packages (they may
   share the underlying `*sql.DB` adapter).
8. **Wiring in `main`:** typed config from env ([ADR backend-010](../backend/010-config.md)), `slog` logger, constructor
   injection, no globals, secrets never hard-coded.
9. **Metrics** follow RED ([ADR backend-026](../backend/026-red-monitoring.md)) with bounded labels:
   error *class*, never `err.Error()`, as a label value.

### Layout

```
internal/authentication/
├── login.go               # action + request/response DTOs
├── login_controller.go    # controller
├── register.go
├── register_controller.go
├── gateway.go             # gateway (Postgres, token issuer)
├── user.go                # entity
└── errors.go
```

### Entity

```go
type User struct {
	ID                  string
	Email               string
	PasswordHash        string
	Status              UserStatus
	FailedLoginAttempts int
	LockedUntil         *time.Time
}

func (u *User) IsLocked(now time.Time) bool {
	return u.LockedUntil != nil && now.Before(*u.LockedUntil)
}
```

### Action

```go
var (
	ErrInvalidCredentials = errors.New("invalid credentials")
	ErrAccountLocked      = errors.New("account is locked")
	ErrUserNotFound       = errors.New("user not found")
)

type LoginRequest struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}

type LoginResponse struct {
	UserID string `json:"userId"`
	Token  string `json:"token"`
}

type loginGateway interface {
	GetUserByEmail(ctx context.Context, email string) (*User, error)
	RecordFailedLogin(ctx context.Context, userID string) error
	RecordSuccessfulLogin(ctx context.Context, userID string, at time.Time) error
	IssueToken(ctx context.Context, userID string) (string, error)
}

type LoginAction struct {
	gateway loginGateway
	now     func() time.Time
}

func NewLoginAction(g loginGateway, now func() time.Time) *LoginAction {
	return &LoginAction{gateway: g, now: now}
}

func (a *LoginAction) Exec(ctx context.Context, req LoginRequest) (LoginResponse, error) {
	user, err := a.gateway.GetUserByEmail(ctx, strings.ToLower(req.Email))
	if errors.Is(err, ErrUserNotFound) {
		return LoginResponse{}, ErrInvalidCredentials
	}
	if err != nil {
		return LoginResponse{}, fmt.Errorf("get user: %w", err)
	}
	if user.IsLocked(a.now()) {
		return LoginResponse{}, ErrAccountLocked
	}
	if bcrypt.CompareHashAndPassword([]byte(user.PasswordHash), []byte(req.Password)) != nil {
		if err := a.gateway.RecordFailedLogin(ctx, user.ID); err != nil {
			return LoginResponse{}, fmt.Errorf("record failed login: %w", err)
		}
		return LoginResponse{}, ErrInvalidCredentials
	}
	if err := a.gateway.RecordSuccessfulLogin(ctx, user.ID, a.now()); err != nil {
		return LoginResponse{}, fmt.Errorf("record login: %w", err)
	}
	token, err := a.gateway.IssueToken(ctx, user.ID)
	if err != nil {
		return LoginResponse{}, fmt.Errorf("issue token: %w", err)
	}
	return LoginResponse{UserID: user.ID, Token: token}, nil
}
```

### Gateway

```go
type Gateway struct {
	db     *sql.DB
	tokens TokenIssuer
}

func (g *Gateway) GetUserByEmail(ctx context.Context, email string) (*User, error) {
	var u User
	err := g.db.QueryRowContext(ctx, `
		SELECT id, email, password_hash, status, failed_login_attempts, locked_until
		FROM users WHERE email = $1`, email).
		Scan(&u.ID, &u.Email, &u.PasswordHash, &u.Status, &u.FailedLoginAttempts, &u.LockedUntil)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, ErrUserNotFound
	}
	if err != nil {
		return nil, fmt.Errorf("query user: %w", err)
	}
	return &u, nil
}

// RecordFailedLogin increments the counter and locks the account after 5 failures, atomically.
func (g *Gateway) RecordFailedLogin(ctx context.Context, userID string) error {
	_, err := g.db.ExecContext(ctx, `
		UPDATE users
		SET failed_login_attempts = failed_login_attempts + 1,
		    locked_until = CASE WHEN failed_login_attempts + 1 >= 5
		                        THEN now() + INTERVAL '30 minutes' ELSE locked_until END
		WHERE id = $1`, userID)
	if err != nil {
		return fmt.Errorf("record failed login: %w", err)
	}
	return nil
}
```

### Controller

```go
func (c *LoginController) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	var req LoginRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		httpx.WriteError(w, r, http.StatusBadRequest, "INVALID_BODY", "invalid request body")
		return
	}
	resp, err := c.action.Exec(r.Context(), req)
	switch {
	case errors.Is(err, ErrInvalidCredentials):
		httpx.WriteError(w, r, http.StatusUnauthorized, "INVALID_CREDENTIALS", "invalid credentials")
	case errors.Is(err, ErrAccountLocked):
		httpx.WriteError(w, r, http.StatusForbidden, "ACCOUNT_LOCKED", "account is locked")
	case err != nil:
		httpx.WriteInternalError(w, r, err) // logs once with request_id
	default:
		httpx.WriteData(w, r, http.StatusOK, resp)
	}
}
```

### Wiring

```go
func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	cfg, err := config.Load() // typed, validated, from env
	if err != nil {
		logger.Error("load config", "error", err)
		os.Exit(1)
	}
	db, err := sql.Open("pgx", cfg.DatabaseURL)
	if err != nil {
		logger.Error("open database", "error", err)
		os.Exit(1)
	}
	defer db.Close()

	authGateway := authentication.NewGateway(db, jwt.NewIssuer(cfg.JWTSigningKey))
	login := authentication.NewLoginAction(authGateway, time.Now)

	mux := http.NewServeMux()
	mux.Handle("POST /v1/auth/login", authentication.NewLoginController(login))

	srv := &http.Server{Addr: cfg.HTTPAddr, Handler: mux, ReadTimeout: 5 * time.Second, WriteTimeout: 10 * time.Second}
	logger.Info("server starting", "addr", cfg.HTTPAddr)
	if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		logger.Error("server stopped", "error", err)
		os.Exit(1)
	}
}
```

(Graceful shutdown per [ADR golang-005](../golang/005-graceful-shutdown.md) is omitted for brevity.)

### Testing

- Entities and pure steps: table-driven unit tests.
- Actions: table-driven tests with a hand-written fake implementing the consumer interface.
- Gateways: integration tests against real Postgres (testcontainers).
- Controllers: HTTP tests with snapshot assertions of the envelope.

## Consequences

### Positive

- One structure across projects: lower cognitive load, faster onboarding, fewer debates.
- Actions are testable with simple fakes; gateways are tested for real.
- Clear place for every kind of code.

### Negative / Trade-offs

- Some duplication across features.
- Gateways can grow large; split by feature when they exceed a few hundred lines.
- Requires discipline (and review) to keep business logic out of controllers and gateways.

### Anti-patterns

- Actions depending on concrete gateways or `*sql.DB`.
- Actions calling other features' actions directly.
- Leaking `sql`/HTTP types into actions or entities.
- Encoding entities directly as API responses.
- God actions.
