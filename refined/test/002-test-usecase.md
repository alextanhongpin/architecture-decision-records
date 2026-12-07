# ADR test-002: Behavior-Driven Use Case Tests

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-008](008-test-steps.md), [ADR test-003](003-test-repository.md), [ADR architecture-001](../architecture/001-step-driven-development.md)

## Context

We distinguish:

- **Unit tests:** stateless components, such as library functions.
- **Integration tests:** services with their dependencies.

Unit testing is usually straightforward; integration and use-case testing is often done poorly.
Most use-case tests mock every dependency and then either test only the happy path, or try to
cover every branch by making each mock fail in turn. Neither describes the **behavior** of the
system. For a use case with `n` steps, re-running all previous steps for every failure of step
`k` grows quadratically, and the tests mostly verify that mocks were called.

Tests are meant to describe the behavior of the system: someone integrating with our service
should understand the possible scenarios by reading the test cases.

## Decision

Use-case tests treat the use case as a **black box** and describe its **behavior**: the
successful scenarios and the **domain conditions** that make it fail, not every internal error
branch.

Rules:

- **Don't cover all paths.** Do not re-test every step's success and failure in combination;
  test each step on its own ([ADR test-008](008-test-steps.md)).
- **Don't mock error paths from dependencies.** A mocked "database returned an error" adds
  little value; the use case just propagates it. Infrastructure failures are covered by
  repository/integration tests and by error-wrapping conventions.
- **Do test domain failures.** Unhappy paths that are domain behavior ("user already exists",
  "insufficient balance") are tested as named scenarios.
- **Put branching logic in steps.** Conditional logic lives in small step functions with their
  own table-driven tests, so the use case is a straight sequence of steps
  ([ADR architecture-001](../architecture/001-step-driven-development.md)).
- **Mock only one layer down, and prefer real dependencies.** Don't over-mock: use real
  repositories against a test database ([ADR test-003](003-test-repository.md)) or in-memory
  fakes ([ADR test-006](006-test-redis.md)).
- Test names read as behavior: `TestRegister/fails_when_email_already_registered`.

Example:

```go
func TestRegister(t *testing.T) {
	tests := []struct {
		name    string
		seed    func(t *testing.T, repo *UserRepository)
		input   RegisterInput
		wantErr error
	}{
		{name: "registers a new user", input: RegisterInput{Email: "a@example.com"}},
		{
			name:    "fails when email already registered",
			seed:    func(t *testing.T, repo *UserRepository) { mustCreateUser(t, repo, "a@example.com") },
			input:   RegisterInput{Email: "a@example.com"},
			wantErr: ErrEmailTaken,
		},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			repo := NewUserRepository(testDB(t)) // real Postgres via dockertest
			if tt.seed != nil {
				tt.seed(t, repo)
			}
			_, err := NewRegisterUseCase(repo).Register(context.Background(), tt.input)
			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("want %v, got %v", tt.wantErr, err)
			}
		})
	}
}
```

## Consequences

### Positive

- Tests document behavior and serve as usage examples.
- Fewer, faster, less brittle tests; refactoring internals does not break them.

### Negative / Trade-offs

- Lower line coverage of trivial error propagation branches, by design.
- Requires test infrastructure for real dependencies.
