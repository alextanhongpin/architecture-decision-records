# ADR golang-011: Write Use Cases as Pseudo Code

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-008](008-unit-of-work.md), [ADR golang-016](016-saga.md), [ADR golang-022](022-outbox-pattern.md), [ADR golang-048](048-logging-errors.md)

## Context

Application-service (use case) methods often interleave the business workflow with hashing,
SQL, HTTP calls and logging. Reviewers cannot see the steps at a glance, missing steps go
unnoticed, and stakeholders cannot validate the flow. We want the top-level method to read like
the business process and push technical details down.

The original examples also contained practices that conflict with other ADRs: "check if the user
exists, then insert" (a race; uniqueness belongs to a database constraint), sending emails and
writing audit records synchronously and "logging but not failing" (inconsistent with the outbox
and log-once rules), manual payment refunds with ignored errors (a saga concern), and `err !=
domain.ErrUserNotFound` comparisons.

## Decision

Each use case has one public method that reads as numbered business steps; each step is a call to
a well-named private method (or a domain method). Technical details live in those helpers.

Rules:

- The public method contains only: step calls, error returns, and the transaction boundary. No
  SQL, no string formatting beyond error wrapping, no logging of returned errors.
- Steps are named with business verbs in a consistent form: `validateX`, `ensureY`, `createZ`,
  `reserveW`, `chargeV`, `recordEvent`. Avoid vague names (`doPayment`, `makeSub`, `process`).
- A short step comment states business intent when the name alone is not enough; numbered
  comments are optional once names are clear.
- **Critical steps** (must succeed for the use case to succeed) run inside the unit of work
  ([ADR golang-008](008-unit-of-work.md)).
- **Non-critical side effects** (welcome email, notifications, analytics, shipping scheduling)
  are not executed inline; the use case records an event in the outbox in the same transaction
  ([ADR golang-022](022-outbox-pattern.md)) and a consumer performs them with retries.
- Steps that span external systems with compensation (payment, inventory) are modeled as a saga
  ([ADR golang-016](016-saga.md)), not ad-hoc refunds in `if err != nil` branches.
- Uniqueness is enforced by database constraints; the step translates the resulting domain error
  rather than pre-checking with a separate read.
- Errors are wrapped with `%w`, compared with `errors.Is/As`, and logged once by the caller at the
  boundary ([ADR golang-048](048-logging-errors.md)).
- Tests exercise the public method with fakes for each dependency; complex private steps MAY have
  focused in-package tests.

### Example

```go
type RegisterUser struct {
	UoW    unitOfWork
	Users  userRepo
	Outbox outbox
	Hasher passwordHasher
	Clock  clock
	IDs    idGenerator
}

func (uc *RegisterUser) Execute(ctx context.Context, req RegisterUserRequest) (*user.User, error) {
	// 1. Validate input against registration rules.
	email, err := uc.validateRegistration(req)
	if err != nil {
		return nil, err
	}

	// 2. Prepare credentials.
	hash, err := uc.hashPassword(req.Password)
	if err != nil {
		return nil, err
	}

	var u *user.User
	err = uc.UoW.Do(ctx, func(ctx context.Context) error {
		// 3. Create the account (unique email enforced by the database).
		if u, err = uc.createAccount(ctx, email, hash); err != nil {
			return err
		}
		// 4. Record "user registered" so the welcome email and audit happen asynchronously.
		return uc.recordRegistered(ctx, u)
	})
	if err != nil {
		return nil, fmt.Errorf("register user: %w", err)
	}
	return u, nil
}

func (uc *RegisterUser) validateRegistration(req RegisterUserRequest) (user.Email, error) {
	if len(req.Password) < 12 {
		return "", user.ErrWeakPassword
	}
	return user.ParseEmail(req.Email)
}

func (uc *RegisterUser) hashPassword(pw string) ([]byte, error) {
	h, err := uc.Hasher.Hash(pw)
	if err != nil {
		return nil, fmt.Errorf("hash password: %w", err)
	}
	return h, nil
}

func (uc *RegisterUser) createAccount(ctx context.Context, email user.Email, hash []byte) (*user.User, error) {
	u := user.New(user.UserID(uc.IDs.New()), email, uc.Clock.Now())
	if err := uc.Users.Create(ctx, u, hash); err != nil {
		return nil, err // user.ErrAlreadyExists on unique violation
	}
	return u, nil
}

func (uc *RegisterUser) recordRegistered(ctx context.Context, u *user.User) error {
	return uc.Outbox.Add(ctx, u.Events()...)
}
```

### Anti-pattern

```go
// Bad: unclear steps, check-then-insert race, inline side effects, swallowed errors.
func (uc *RegisterUser) Execute(ctx context.Context, req RegisterUserRequest) (*user.User, error) {
	if _, err := uc.Users.GetByEmail(ctx, req.Email); err == nil {
		return nil, user.ErrAlreadyExists
	}
	u := uc.make(req)
	uc.Users.Create(ctx, u, nil)
	if err := uc.mailer.SendWelcome(ctx, u); err != nil {
		log.Printf("email failed: %v", err)
	}
	return u, nil
}
```

## Consequences

### Positive
- The business flow is readable in a few lines and reviewable by non-specialists.
- Missing or misordered steps are easy to spot; steps are easy to change independently.
- Consistent placement of transactions, events and compensations across use cases.

### Negative / Trade-offs
- More small methods and dependencies per use case.
- Very simple use cases can feel over-structured; for a two-line use case, inline code is fine.
- Asynchronous side effects mean the user may receive the welcome email slightly later.

## Alternatives Considered
- **Inline implementation in one long method** — fewer indirections, but hides the workflow.
- **Workflow engine / DSL** — useful for long-running processes; overkill for request-scoped use
  cases.
