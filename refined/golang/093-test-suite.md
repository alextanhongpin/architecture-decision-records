# ADR golang-093: Stateful Test Suite for Use Cases

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-067](067-test-main.md), [ADR golang-055](055-factories-vs-fixtures.md), [ADR golang-020](020-idempotency.md)

## Context

We test every branch of a use case with parameterized tests. Plain test tables don't always
fit: reaching each outcome (success, each error) often means adjusting several inputs and
fake behaviors, and the table rows turn into opaque blobs of setup functions. We also want to
check idempotency, which means running the same operation twice and comparing the results.
The original draft (with an empty Status section) proposed a simple suite that follows the
arrange–act–assert steps, encapsulates result validation, stores the execution result so the
suite can be re-run, and always includes a success case with valid inputs.

## Decision

Use cases with many branches are tested with a small **per-use-case suite type**. The suite
**arranges** a valid baseline, lets each test **mutate** only what differs, **acts**, and keeps
the result for **assertions** and **re-runs**. Table-driven tests remain the default for pure
functions.

Rules:

- `newSuite(t)` builds a **valid baseline**: valid request and fakes that succeed. Every suite
  MUST include a `success` test that runs the baseline unchanged.
- Each test case changes only what it needs (`s.req.Email = ""`,
  `s.users.createErr = ErrDuplicate`) before `s.act()`.
- `act()` stores the result and the error on the suite. Assertion helpers
  (`s.assertOK()`, `s.assertErrorIs(ErrX)`) encapsulate validation, including the state of
  the fakes.
- Idempotent operations get a test that calls `act()` twice and asserts that the second call
  returns the same result with no additional side effects.
- The suite is created per test (`t.Run`), never shared. Tests may run with `t.Parallel()`.
- No third-party suite framework is needed. The suite is a plain struct with helpers.

```go
type registerSuite struct {
	t     *testing.T
	users *fakeUsers
	uc    *usecase.RegisterUser
	req   usecase.RegisterRequest
	res   *domain.User
	err   error
}

func newRegisterSuite(t *testing.T) *registerSuite {
	t.Helper()
	users := &fakeUsers{}
	return &registerSuite{
		t: t, users: users,
		uc:  &usecase.RegisterUser{Users: users, Now: fixedNow},
		req: usecase.RegisterRequest{Email: "a@example.com", Name: "A"},
	}
}

func (s *registerSuite) act() { s.res, s.err = s.uc.Do(context.Background(), s.req) }

func (s *registerSuite) assertErrorIs(target error) {
	s.t.Helper()
	if !errors.Is(s.err, target) {
		s.t.Fatalf("want error %v, got %v", target, s.err)
	}
}

func TestRegisterUser(t *testing.T) {
	t.Run("success", func(t *testing.T) {
		s := newRegisterSuite(t)
		s.act()
		if s.err != nil || len(s.users.created) != 1 {
			t.Fatalf("want 1 user created, got err=%v created=%d", s.err, len(s.users.created))
		}
	})
	t.Run("duplicate email", func(t *testing.T) {
		s := newRegisterSuite(t)
		s.users.createErr = domain.ErrDuplicateEmail
		s.act()
		s.assertErrorIs(domain.ErrDuplicateEmail)
	})
	t.Run("idempotent", func(t *testing.T) {
		s := newRegisterSuite(t)
		s.act()
		first := s.res
		s.act()
		if s.res.ID != first.ID || len(s.users.created) != 1 {
			t.Fatal("second call must not create another user")
		}
	})
}
```

## Consequences

### Positive
- Each test shows only what differs from a known-good baseline.
- A success path is always tested, and idempotency checks are cheap to add.

### Negative / Trade-offs
- A suite type per use case is more code than a table. Use it only where tables become
  unreadable.
- Shared helpers can hide setup. Keep the baseline small and explicit.

## Alternatives Considered
- **Pure table-driven tests:** still the default for simple functions, but rows become opaque
  for complex arrange steps.
- **testify/suite:** a heavier lifecycle with shared state between tests, which is exactly
  what we avoid.
