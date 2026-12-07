# ADR architecture-014: Feature-Driven Architecture

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-019](019-reusable-architecture.md) (concrete layout), [ADR architecture-011](011-modular-monolith.md), [ADR architecture-001](001-step-driven-development.md)

## Context

Large legacy projects organized by technical layer (`controllers/`, `services/`, `repositories/`,
`models/`) slow us down:

- **Too many layers:** one feature is spread over four or five packages.
- **Distributed logic:** business rules end up partly in services, partly in repositories.
- **Cognitive overhead:** understanding one workflow requires many file jumps.
- **Hard debugging:** tracing a request means navigating layer after layer.

## Decision

We **organize code by feature (vertical slice), not by technical layer.** Everything needed to
understand and change one feature — request/response types, validation, business rules, data access,
errors — lives together in the module that owns it. Features are grouped into modules (bounded
contexts) per [ADR architecture-011](011-modular-monolith.md); the concrete file template inside a
module is CAGE (Controller, Action, Gateway, Entity) from
[ADR architecture-019](019-reusable-architecture.md). This ADR records the principle; 019 records the
template.

### Rules

1. **Feature completeness.** A feature's action, controller, gateway methods and errors live in the
   same package, named after the feature (`register.go`, `register_controller.go`).
2. **Minimal file jumping.** A developer should understand a feature by reading its action file
   top to bottom ([ADR architecture-001](001-step-driven-development.md)).
3. **Locality over DRY.** Small duplication between features is acceptable; extract shared code
   only when three or more features need the same, stable logic.
4. **Self-contained features.** Features do not call each other's actions. Cross-module needs go
   through the other module's public API or events ([ADR architecture-011](011-modular-monolith.md)).
5. **Side effects are durable.** Emails, notifications and integration events are enqueued in the
   same transaction as the state change ([ADR architecture-003](003-background-job.md)) — never
   fired in a goroutine after commit.
6. **Consistency with platform conventions.** JSON is `camelCase` in the standard response envelope
   ([ADR backend-025](../backend/025-json-response.md)), domain errors are sentinels mapped to HTTP only in the controller
   ([ADR golang-018](../golang/018-errors-management.md)), logs never contain PII such as email addresses.

### Layout

```
internal/user/
├── register.go               # action: RegisterAction + request/response types
├── register_controller.go    # HTTP transport for register
├── login.go
├── login_controller.go
├── password_reset.go
├── gateway.go                # data access for the user module (users, tokens, jobs)
├── user.go                   # entity
└── errors.go
internal/order/
├── create.go
├── cancel.go
├── refund.go
├── gateway.go
└── ...
```

### Example: a complete feature

```go
// internal/user/register.go
package user

type RegisterRequest struct {
	Email     string `json:"email"`
	Password  string `json:"password"`
	FirstName string `json:"firstName"`
	LastName  string `json:"lastName"`
}

type RegisterResponse struct {
	UserID    string    `json:"userId"`
	CreatedAt time.Time `json:"createdAt"`
}

type registerGateway interface {
	// Inserts the user and verification token and enqueues the verification email job
	// in one transaction. Returns ErrEmailAlreadyExists on unique violation.
	CreateUnverifiedUser(ctx context.Context, u User, verificationToken string) error
}

type RegisterAction struct {
	gateway registerGateway
	tokens  func() (string, error)
	now     func() time.Time
}

func (a *RegisterAction) Exec(ctx context.Context, req RegisterRequest) (RegisterResponse, error) {
	if err := validateRegister(req); err != nil { // pure step: required fields, email, strength
		return RegisterResponse{}, err
	}
	hash, err := bcrypt.GenerateFromPassword([]byte(req.Password), bcrypt.DefaultCost)
	if err != nil {
		return RegisterResponse{}, fmt.Errorf("hash password: %w", err)
	}
	token, err := a.tokens()
	if err != nil {
		return RegisterResponse{}, fmt.Errorf("generate token: %w", err)
	}
	u := User{
		ID:           uuid.NewString(),
		Email:        strings.ToLower(req.Email),
		PasswordHash: string(hash),
		FirstName:    req.FirstName,
		LastName:     req.LastName,
		Status:       StatusPendingVerification,
		CreatedAt:    a.now(),
	}
	if err := a.gateway.CreateUnverifiedUser(ctx, u, token); err != nil {
		return RegisterResponse{}, fmt.Errorf("create user: %w", err)
	}
	return RegisterResponse{UserID: u.ID, CreatedAt: u.CreatedAt}, nil
}
```

```go
// internal/user/errors.go
var (
	ErrEmailAlreadyExists = errors.New("email already registered")
	ErrWeakPassword       = errors.New("password does not meet requirements")
	ErrInvalidEmail       = errors.New("invalid email")
)
```

```go
// internal/user/register_controller.go
func (c *RegisterController) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	var req RegisterRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		httpx.WriteError(w, r, http.StatusBadRequest, "INVALID_BODY", "invalid request body")
		return
	}
	resp, err := c.action.Exec(r.Context(), req)
	switch {
	case errors.Is(err, ErrEmailAlreadyExists):
		httpx.WriteError(w, r, http.StatusConflict, "EMAIL_ALREADY_EXISTS", err.Error())
	case errors.Is(err, ErrWeakPassword), errors.Is(err, ErrInvalidEmail):
		httpx.WriteError(w, r, http.StatusUnprocessableEntity, "VALIDATION_FAILED", err.Error())
	case err != nil:
		httpx.WriteInternalError(w, r, err) // logs once with request_id
	default:
		httpx.WriteData(w, r, http.StatusCreated, resp)
	}
}
```

Uniqueness of email is enforced by a unique index and mapped to `ErrEmailAlreadyExists` in the
gateway, not by a racy `SELECT COUNT(*)` before insert.

### Testing

- Pure steps (`validateRegister`) with table-driven unit tests.
- The action's success path with a fake gateway.
- The gateway against real Postgres with testcontainers (unique violation, job enqueued in the same
  transaction). We do not mock `*sql.DB`.

## Consequences

### Positive

- A feature is understood and changed in one place; faster onboarding and debugging.
- Clear ownership per feature/module.
- Features can be added or removed with little impact on others.

### Negative / Trade-offs

- Some duplication across features.
- Feature files can grow; large actions must be split into steps.
- Cross-cutting changes touch many features (mitigated by the shared platform package).

### Anti-patterns

- Feature sprawl: one feature file handling many use cases.
- Hidden dependencies between features (calling another feature's action or tables).
- Shared mutable global state.
- Firing side effects in goroutines after commit.
