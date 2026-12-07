# ADR architecture-001: Step-Driven Development

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-007](007-system-flow.md), [ADR architecture-014](014-feature-driven-architecture.md), [ADR architecture-019](019-reusable-architecture.md)

## Context

Layered architectures (clean, onion, hexagonal) split code by technical responsibility. In practice
we deliver features, and every feature change cuts vertically through all layers. Several problems
follow:

- **Layers are a human concern.** They do not change how the program runs, and in Go they rarely
  decouple cleanly: a use case that declares its own repository interface still ends up importing
  types from the repository package.
- **Layers grow at different rates.** Controllers stay thin (decode, delegate, encode). The use
  case layer keeps growing until a single method is hundreds of lines long — a big ball of mud with
  no guidance on how to break it down.
- **Size does not shrink by moving code.** Splitting a large use case into private helpers or
  other files does not reduce its size; it only fragments the logic and makes the overall flow
  harder to follow.
- **Inlined logic makes testing expensive.** A calculation buried in the middle of a use case can
  only be tested by running (and mocking around) the whole use case.

We need a way to divide large use cases into understandable, independently testable pieces without
losing the overall picture.

## Decision

We structure non-trivial write use cases as an explicit **sequence of steps**. The use case's main
method reads like pseudocode — one line per step — and each step is a small unit with a clear input
and output that can be tested on its own. This is the internal structure of an *Action* in our
standard feature layout ([ADR architecture-019](019-reusable-architecture.md)); the orchestration
concerns (composition, compensation, documentation of flows) are covered in
[ADR architecture-007](007-system-flow.md).

### Rules

1. **One struct per write use case.** A write use case (business unit) MUST be its own struct with a
   single public method `Exec(ctx, req) (resp, error)`. Steps are private methods or injected
   step dependencies.
2. **Reads MAY be grouped.** Read use cases are usually a single query and MAY live on one reader
   struct with many methods.
3. **No inlined logic.** Calculations, mappings and business rules MUST be extracted into steps
   (preferably pure functions) rather than written inline in `Exec`.
4. **Steps are black boxes.** A step is a data transformation: validate its input, produce its
   output. As long as the output of one step matches the input of the next, they can be chained
   like Unix pipes. Prefer steps with no dependencies on each other.
5. **Pure steps first.** Pure function steps are used directly. Steps with side effects receive
   their dependencies through a consumer-defined interface.
6. **One gateway per use case.** All external data access for a use case goes through a single
   gateway (repository) that accepts and returns domain types
   ([ADR architecture-019](019-reusable-architecture.md)).
7. **Substeps.** A step MAY contain substeps; these are typically: build request → map →
   business rule → side effect.
8. **Derive steps from the system flow.** Steps are derived from the documented system flow (see
   [ADR backend-007](../backend/007-system-flow.md)) rather than directly from user stories.

### Example

Before — everything inlined:

```go
func (uc *AuthUsecase) Login(ctx context.Context, req LoginRequest) error {
	// fetch user, compare password, update last login, send email ... all inline
}
```

After — a single-purpose use case whose `Exec` lists the steps:

```go
type authenticateGateway interface {
	FindUserByEmail(ctx context.Context, email string) (*User, error)
	RecordLogin(ctx context.Context, userID string, at time.Time) error
}

type AuthenticateUseCase struct {
	gateway authenticateGateway
	tokens  TokenIssuer
	now     func() time.Time
}

func (uc *AuthenticateUseCase) Exec(ctx context.Context, req AuthenticateRequest) (string, error) {
	if err := validateAuthenticateRequest(req); err != nil { // pure step
		return "", err
	}
	user, err := uc.gateway.FindUserByEmail(ctx, req.Email) // side-effect step
	if err != nil {
		return "", fmt.Errorf("find user: %w", err)
	}
	if err := checkPassword(user, req.Password); err != nil { // pure step
		return "", err
	}
	if err := uc.gateway.RecordLogin(ctx, user.ID, uc.now()); err != nil {
		return "", fmt.Errorf("record login: %w", err)
	}
	return uc.tokens.Issue(user.ID)
}
```

When a new requirement arrives ("email the user on login"), we add one step line (enqueueing the
email as a background job, see [ADR architecture-003](003-background-job.md)) instead of touching
unrelated code across layers.

### Testing

- Test each step independently, including all of its failure cases.
- Test the whole use case **only for the success path** (and wiring). Mocking each step to fail and
  re-running the whole use case leads to O(n²) tests for n steps.
- Do not mock a step's *response* to drive the next step: that discards the first step's
  validation and couples the two tests. Test the next step directly with a real input instead.
- For long use cases, split at a clear step boundary, snapshot the output of the first half and use
  it as the input of the second half's test. This keeps both halves *continuous* (see the snapshot
  testing ADRs under `test-*`).

### Code as documentation

Because `Exec` reads as pseudocode, it doubles as documentation. Steps MAY be instrumented to log
each step's input/output (with secrets and PII redacted) or to generate sequence diagrams
([ADR architecture-013](013-diagram-as-code.md)).

## Consequences

### Positive

- Large use cases become a readable list of steps; new requirements add or swap steps.
- Steps are reusable, swappable, and testable in isolation; less mocking overall.
- Alternative flows can be expressed by composing different step sequences.

### Negative / Trade-offs

- More small functions/types; developers must find the right step granularity.
- Chaining steps creates an implicit contract between adjacent steps' output and input types.
- Discipline is needed to keep logic out of `Exec`.

## Alternatives Considered

- **Strict layered architecture with service classes** — keeps growing the use case layer without
  guidance on decomposition.
- **Splitting into private helper methods ad hoc** — reduces method length but fragments context
  without improving testability.
