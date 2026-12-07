# ADR backend-020: Business Logic Layering

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-021](021-validator.md) (request validation), [ADR backend-025](025-json-response.md) (error envelope), [ADR golang-018](../golang/018-errors-management.md) (domain errors), [ADR golang-038](../golang/038-use-strict-layering.md) (package layering), [ADR golang-006](../golang/006-repository-pattern.md) (repositories), [ADR architecture-009](../architecture/009-aggregate.md) (aggregates)

## Context

Business rules — what a valid user is, who may change a role, how many admins may exist — tend
to get scattered: some in HTTP handlers, some in SQL, some duplicated in both. When the same rule
lives in two places they drift; when it lives in the wrong place it is skipped by a second entry
point (a worker, a CLI, a new endpoint).

The original ADR proposed four layers (request, model, aggregate, database) but its example
undermined the idea: the minimum-age rule was implemented in both the request and the model, the
"admins cannot be inactive" rule appeared twice with different wording, request validation built a
fresh validator per call (so the registered custom tags were unknown), data was validated *before*
being sanitized, uniqueness was checked with `SELECT` before `INSERT` (a race), a rate limit was
enforced in the database layer, JSON tags were `snake_case` and errors were untyped strings.

## Decision

We split business logic into four layers with a **single home for every rule**. A use-case service
orchestrates the layers; transports (HTTP, gRPC, jobs, CLI) only call the service.

| Layer | Owns | Does not own |
|---|---|---|
| **Request** (transport) | Decoding, normalization (trim, lowercase emails), shape validation: required, length, format, enum ([ADR backend-021](021-validator.md)) | Anything that needs stored state |
| **Model** (domain entity / value object) | Invariants of one entity and its state transitions, as methods returning domain errors | I/O |
| **Aggregate / service** | Rules spanning several entities or needing stored state (e.g. "max 10 admins", "upgrade requires an active subscription"), transaction boundaries, audit and outbox writes | HTTP status codes, SQL details |
| **Database** | Last line of defense: `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, `CHECK` constraints | Business decisions that need context |

Rules:

1. **One rule, one layer.** If a rule appears in two layers, delete one. Database constraints MAY
   duplicate a model invariant as a safety net, but the application never relies on parsing a
   constraint name for its *primary* check — except for uniqueness (rule 4).
2. **Normalize, then validate.** The request layer normalizes input first, then validates it, then
   maps it to domain types.
3. **Domain errors are typed.** Model and service return sentinel or typed errors
   (`ErrUserTooYoung`, `ErrAdminLimitReached`); the transport maps them to HTTP status and
   `error.code` with `errors.Is/As` (ADR golang-018, backend-025). No layer below transport knows
   HTTP.
4. **Uniqueness is enforced by the database.** Insert and translate the unique-violation error
   (`23505` in Postgres) into a domain error. Never `SELECT` then `INSERT`.
5. **Cross-entity rules run inside the transaction** that writes the data, with the rows they
   depend on locked (`SELECT … FOR UPDATE`) or guarded by a constraint, so concurrent requests cannot
   both pass the check.
6. **Side effects are transactional.** Audit rows and outbox/job rows are written in the same
   transaction as the change ([ADR architecture-003](../architecture/003-background-job.md)).
7. **Cross-cutting policies stay out.** Rate limiting (backend-004), authentication (backend-034)
   and idempotency (database-011) are middleware or infrastructure, not business layers.
8. **Time is injected** (`now func() time.Time` or a clock interface) so rules such as age checks
   are testable.

### Example

Request layer — normalize, validate shape, map to a command:

```go
package httpapi

type CreateUserRequest struct {
	Username  string   `json:"username"`
	Email     string   `json:"email"`
	BirthDate string   `json:"birthDate"` // YYYY-MM-DD
	Role      string   `json:"role"`
	Tags      []string `json:"tags"`
}

func (r *CreateUserRequest) Normalize() {
	r.Username = strings.ToLower(strings.TrimSpace(r.Username))
	r.Email = strings.ToLower(strings.TrimSpace(r.Email))
	r.Tags = dedupeLower(r.Tags)
}

func (r CreateUserRequest) Validate() validate.Errors { // ADR backend-021
	var errs validate.Errors
	validate.Check(&errs, "username", r.Username, validate.Required, validate.Length(3, 20), validate.Identifier)
	validate.Check(&errs, "email", r.Email, validate.Required, validate.Email)
	validate.Check(&errs, "birthDate", r.BirthDate, validate.Optional(validate.Date))
	validate.Check(&errs, "role", r.Role, validate.Required, validate.OneOf("user", "manager", "admin"))
	validate.Check(&errs, "tags", r.Tags, validate.MaxItems[string](10))
	return errs
}
```

Model layer — invariants and transitions, no I/O:

```go
package user

var (
	ErrTooYoung          = errors.New("user must be at least 13 years old")
	ErrSuspendedNeedsAdmin = errors.New("suspended users can only be reactivated by an admin")
	ErrAdminDeactivation = errors.New("admin users cannot be deactivated")
)

type User struct {
	ID        string
	Username  string
	Email     string
	BirthDate *time.Time
	Role      Role
	Status    Status
	Tags      []string
	UpdatedAt time.Time
}

func New(username, email string, birth *time.Time, role Role, now time.Time) (*User, error) {
	if birth != nil && age(*birth, now) < 13 {
		return nil, ErrTooYoung
	}
	return &User{Username: username, Email: email, BirthDate: birth, Role: role,
		Status: StatusActive, UpdatedAt: now}, nil
}

func (u *User) ChangeStatus(to Status, actor Role, now time.Time) error {
	switch {
	case u.Role == RoleAdmin && to == StatusInactive:
		return ErrAdminDeactivation
	case u.Status == StatusSuspended && to == StatusActive && actor != RoleAdmin:
		return ErrSuspendedNeedsAdmin
	}
	u.Status, u.UpdatedAt = to, now
	return nil
}
```

Service layer — cross-entity rules, transaction, database constraint as guard:

```go
package user

var (
	ErrEmailTaken        = errors.New("email already registered")
	ErrAdminLimitReached = errors.New("maximum number of admins reached")
)

const maxAdmins = 10

func (s *Service) Create(ctx context.Context, cmd CreateCommand) (*User, error) {
	u, err := New(cmd.Username, cmd.Email, cmd.BirthDate, cmd.Role, s.now())
	if err != nil {
		return nil, err
	}
	err = s.tx.WithinTx(ctx, func(ctx context.Context, repo Repository) error {
		if u.Role == RoleAdmin {
			n, err := repo.CountAdminsForUpdate(ctx) // locks the counter row
			if err != nil {
				return fmt.Errorf("count admins: %w", err)
			}
			if n >= maxAdmins {
				return ErrAdminLimitReached
			}
		}
		if err := repo.Insert(ctx, u); err != nil {
			if isUniqueViolation(err, "users_email_key") {
				return ErrEmailTaken
			}
			return fmt.Errorf("insert user: %w", err)
		}
		return repo.InsertAudit(ctx, AuditEntry{UserID: u.ID, Action: "user_created"})
	})
	if err != nil {
		return nil, err
	}
	return u, nil
}
```

Database layer:

```sql
CREATE TABLE users (
    id          uuid PRIMARY KEY,
    username    text NOT NULL CHECK (length(username) BETWEEN 3 AND 20),
    email       text NOT NULL,
    role        text NOT NULL CHECK (role IN ('user', 'manager', 'admin')),
    status      text NOT NULL CHECK (status IN ('active', 'inactive', 'suspended')),
    birth_date  date,
    created_at  timestamptz NOT NULL DEFAULT now(),
    updated_at  timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT users_email_key UNIQUE (email)
);
```

Transport mapping (only place that knows HTTP):

```go
switch {
case errors.Is(err, user.ErrEmailTaken):
	response.Fail(w, r, http.StatusConflict, "EMAIL_ALREADY_EXISTS", "Email already registered", nil)
case errors.Is(err, user.ErrTooYoung):
	response.Fail(w, r, http.StatusBadRequest, "USER_TOO_YOUNG", err.Error(), nil)
case errors.Is(err, user.ErrAdminLimitReached):
	response.Fail(w, r, http.StatusConflict, "ADMIN_LIMIT_REACHED", err.Error(), nil)
}
```

## Consequences

### Positive

- Every rule has one obvious home; reviewers can check "is this in the right layer?".
- Domain and service layers are testable without HTTP or a database.
- Workers, CLIs and new endpoints reuse the same rules by calling the service.
- Concurrency-sensitive rules are correct because they run inside the transaction or rely on
  constraints.

### Negative / Trade-offs

- More types (request DTO, command, entity) than a handler-does-everything style.
- Deciding the layer for borderline rules needs judgment; we record the choice in code comments.
- Database constraints must be kept in sync with model invariants via migrations.

## Alternatives Considered

- **Fat handlers** — fastest to write, impossible to reuse, rules skipped by other entry points.
- **Database-only rules (triggers, stored procedures)** — strong guarantees but poor testability and
  error messages; we use constraints only as a safety net.
- **Validate everywhere ("defense in depth" by duplication)** — causes drift and contradictory
  messages. Rejected in favor of one home per rule plus constraints.
