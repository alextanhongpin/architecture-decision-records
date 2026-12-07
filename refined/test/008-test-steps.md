# ADR test-008: Test Steps, Not the Whole Implementation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges `test/007-test-inline.md` and `test/011-test-branching.md`. Related: [ADR test-002](002-test-usecase.md), [ADR architecture-001](../architecture/001-step-driven-development.md)

## Context

Large functions with many dependencies, typically in the use-case layer, are hard to test.
Developers often generate mocks and assert the calls made to each dependency. To test step `k`,
every previous step must be mocked to succeed, and each scenario repeats that setup. With `n`
steps and a success/failure case per step, the setup work grows roughly quadratically
(`O(n²)`), and it gets worse when developers test combinations of arguments.

```go
// Repeated setup: every test of a later step re-mocks all earlier steps.
func TestCheckout_paymentFails(t *testing.T) {
	users.EXPECT().Find(gomock.Any(), "u1").Return(user, nil)
	cart.EXPECT().Load(gomock.Any(), "u1").Return(items, nil)
	stock.EXPECT().Reserve(gomock.Any(), items).Return(nil)
	pay.EXPECT().Charge(gomock.Any(), gomock.Any()).Return(ErrDeclined)
	// ...
}
```

The main reason all previous steps must run is **inline logic**: conditions and calculations
written directly in the large function between the dependency calls. The only way to reach
that logic is through the whole function. Inline logic also creates **branching**, and every
branch multiplies the number of tests needed to cover the function.

```go
func (uc *Checkout) Do(ctx context.Context, userID string) error {
	items, err := uc.cart.Load(ctx, userID)
	// ...
	total := 0 // inline logic: reachable only by running the steps above
	for _, it := range items {
		if it.Discounted { total += it.Price * 90 / 100 } else { total += it.Price }
	}
	if total > uc.limit { return ErrLimitExceeded }
	// ...
}
```

## Decision

We **extract logic into steps and test each step on its own**; the orchestrating function
becomes a straight sequence of step calls with minimal branching.

Rules:

- **Don't test inline logic; extract it.** Conditions, calculations and mapping move into
  named, pure functions or step methods with their own table-driven tests.
- **Remove branching from orchestration.** Where a step's behavior varies, put the variation
  behind a step function or a small interface, so the orchestrator does not branch.
- **Test only one layer underneath.** A step's test exercises the step and its direct
  dependency (ideally real or in-memory, [ADR test-006](006-test-redis.md)), not the whole
  call chain.
- **Each step is executed once per test suite**, not repeated for every later scenario.
- The orchestrator gets a small number of behavior tests ([ADR test-002](002-test-usecase.md)):
  the happy path and domain failures.

After extraction:

```go
func calculateTotal(items []Item) int { /* pure, table-driven tests */ }

func checkLimit(total, limit int) error { /* pure, table-driven tests */ }

func (uc *Checkout) Do(ctx context.Context, userID string) error {
	items, err := uc.cart.Load(ctx, userID)
	if err != nil {
		return fmt.Errorf("load cart: %w", err)
	}
	if err := checkLimit(calculateTotal(items), uc.limit); err != nil {
		return err
	}
	return uc.pay.Charge(ctx, userID, calculateTotal(items))
}
```

## Consequences

### Positive

- Test count grows linearly with steps rather than quadratically.
- Steps can be tested with real dependencies or no dependencies at all.
- Clearer code: the orchestrator reads like the business process.

### Negative / Trade-offs

- More small functions and files.
- Wiring between steps is only covered by the few orchestrator behavior tests.
