# ADR architecture-008: Domain-Driven Design

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-009](009-aggregate.md), [ADR architecture-011](011-modular-monolith.md), [ADR architecture-005](005-event-sourcing.md), [ADR architecture-002](002-event-driven.md)

## Context

Business rules that live in handlers, SQL and ad-hoc helpers drift away from how the business talks
about them. Generic names (`Record`, `Data`, `Item`) hide meaning, the same word means different
things in different areas ("customer" in billing vs. support), and one shared model couples every
feature to every other.

Domain-Driven Design (DDD) offers strategic tools (ubiquitous language, bounded contexts, context
mapping) and tactical patterns (entities, value objects, aggregates, domain events, domain
services, repositories). Applied everywhere, the tactical patterns are over-engineering for CRUD.

## Decision

We apply **strategic DDD everywhere** and **tactical DDD only in complex core domains**.

### Strategic rules (always)

1. **Ubiquitous language.** Types, functions, events and API fields use the terms domain experts
   use (`Order.Confirm`, `OrderConfirmed`), recorded in a short glossary per bounded context.
2. **Bounded context = module.** Each bounded context is a module (boundary) of the modular
   monolith ([ADR architecture-011](011-modular-monolith.md)) with its own model, tables and
   events. The same real-world concept may have different models in different contexts.
3. **No shared domain model across contexts.** Contexts integrate through published interfaces or
   events, translated at the edge by an **anti-corruption layer** (ACL). External systems are
   always behind an ACL.
4. **Event storming** is used to discover contexts, commands and events for new domains.

### Tactical rules (complex domains only)

1. **Value objects** for concepts with rules (email, money, address): immutable, validated in the
   constructor, compared by value. Invalid instances cannot be constructed.
2. **Entities** have identity and behavior; state changes go through methods that enforce
   invariants (no anemic models with public setters).
3. **Aggregates** define consistency boundaries; one aggregate per transaction, referenced by ID
   only. Details in [ADR architecture-009](009-aggregate.md).
4. **Domain events** are raised by aggregates and persisted via the transactional outbox in the
   same transaction ([ADR architecture-002](002-event-driven.md)); they are not dispatched
   synchronously to other contexts in-process. Event sourcing is opt-in per
   [ADR architecture-005](005-event-sourcing.md).
5. **Domain services** hold domain logic that spans several aggregates or value objects and does
   not belong to one of them (e.g. pricing). They are stateless and contain no I/O beyond injected
   interfaces.
6. **Repositories/gateways** are defined by the domain/application layer in domain types; their
   implementations live in infrastructure ([ADR architecture-019](019-reusable-architecture.md)).
7. Domain errors are sentinel/typed errors (`ErrOrderNotPending`) wrapped with `%w`; mapping to
   HTTP happens only in transport ([ADR golang-018](../golang/018-errors-management.md)).

For simple CRUD contexts we skip tactical patterns and use plain structs with a gateway.

### Examples

Value objects:

```go
var (
	ErrInvalidEmail     = errors.New("invalid email")
	ErrNegativeAmount   = errors.New("amount cannot be negative")
	ErrCurrencyRequired = errors.New("currency is required")
	ErrCurrencyMismatch = errors.New("currency mismatch")
)

type EmailAddress struct{ value string }

func NewEmailAddress(s string) (EmailAddress, error) {
	addr, err := mail.ParseAddress(s)
	if err != nil || addr.Address != s {
		return EmailAddress{}, fmt.Errorf("%w: %q", ErrInvalidEmail, s)
	}
	return EmailAddress{value: strings.ToLower(s)}, nil
}

func (e EmailAddress) String() string { return e.value }

type Currency string

// Money is shared by the examples in ADR architecture-009.
type Money struct {
	amount   decimal.Decimal
	currency Currency
}

func NewMoney(amount decimal.Decimal, currency Currency) (Money, error) {
	if amount.IsNegative() {
		return Money{}, ErrNegativeAmount
	}
	if currency == "" {
		return Money{}, ErrCurrencyRequired
	}
	return Money{amount: amount, currency: currency}, nil
}

func Zero(currency Currency) Money { return Money{amount: decimal.Zero, currency: currency} }

func (m Money) Amount() decimal.Decimal { return m.amount }
func (m Money) Currency() Currency      { return m.currency }

func (m Money) Add(o Money) (Money, error) {
	if m.currency != o.currency {
		return Money{}, fmt.Errorf("%w: %s vs %s", ErrCurrencyMismatch, m.currency, o.currency)
	}
	return Money{amount: m.amount.Add(o.amount), currency: m.currency}, nil
}

func (m Money) Sub(o Money) (Money, error) {
	if m.currency != o.currency {
		return Money{}, fmt.Errorf("%w: %s vs %s", ErrCurrencyMismatch, m.currency, o.currency)
	}
	if m.amount.LessThan(o.amount) {
		return Money{}, ErrNegativeAmount
	}
	return Money{amount: m.amount.Sub(o.amount), currency: m.currency}, nil
}

func (m Money) Mul(qty int) Money {
	return Money{amount: m.amount.Mul(decimal.NewFromInt(int64(qty))), currency: m.currency}
}
```

Domain service:

```go
type PricingService struct {
	discounts DiscountPolicy
	taxes     TaxCalculator
}

func (s PricingService) Total(ctx context.Context, order *Order, c CustomerProfile) (Money, error) {
	subtotal := order.Subtotal()
	discount, err := s.discounts.For(ctx, c, subtotal)
	if err != nil {
		return Money{}, fmt.Errorf("discount: %w", err)
	}
	net, err := subtotal.Sub(discount)
	if err != nil {
		return Money{}, err
	}
	tax, err := s.taxes.Tax(ctx, net, c.ShippingAddress)
	if err != nil {
		return Money{}, fmt.Errorf("tax: %w", err)
	}
	return net.Add(tax)
}
```

Anti-corruption layer between contexts:

```go
// In the ordering context: ordering's own view of a customer.
type Buyer struct {
	ID    BuyerID
	Email EmailAddress
}

type customerDirectory interface { // implemented by an adapter over the customer module's API
	Buyer(ctx context.Context, id BuyerID) (Buyer, error)
}
```

## Consequences

### Positive

- Code speaks the business language; fewer translation errors between product and engineering.
- Bounded contexts align with modules, enabling independent evolution and later extraction.
- Invariants are enforced in one place (value objects/aggregates).

### Negative / Trade-offs

- Learning curve; boundaries are hard to get right initially and will be refactored.
- More types and translation code (ACLs) than a shared model.
- Over-engineering risk if tactical patterns are applied to CRUD.

### Anti-patterns

- Anemic domain model (structs with setters, logic in services).
- God aggregates and a single shared model for the whole system.
- Domain concepts leaking infrastructure types (`sql.NullString` in entities).
- Synchronous in-process dispatch of domain events across contexts (use the outbox).

## References

- Eric Evans, *Domain-Driven Design*.
- Vaughn Vernon, *Implementing Domain-Driven Design*.
