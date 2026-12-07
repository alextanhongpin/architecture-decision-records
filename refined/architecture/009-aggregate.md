# ADR architecture-009: Aggregates

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR architecture-008](008-domain-driven-design.md), [ADR architecture-005](005-event-sourcing.md), [ADR architecture-002](002-event-driven.md)

## Context

In complex domains ([ADR architecture-008](008-domain-driven-design.md)) several objects must change
together to keep business rules true: an order's total must equal the sum of its lines, a confirmed
order cannot be modified. If any code can mutate any object, invariants are enforced inconsistently
and concurrent updates corrupt state.

An aggregate is a cluster of objects treated as one unit for changes, with a single root as its only
entry point. We need consistent rules for sizing, persisting and connecting aggregates.

## Decision

We model consistency boundaries as aggregates with these rules:

1. **Root is the only entry point.** External code calls methods on the root; internal entities and
   value objects are never modified directly. Fields are unexported.
2. **Invariants are checked in every command method** before state changes; a method either fully
   succeeds or leaves the aggregate unchanged.
3. **Small aggregates, designed around invariants**, not around data relationships or screens.
4. **Reference other aggregates by ID only**, never by pointer.
5. **One aggregate per transaction.** A command modifies one aggregate instance. Cross-aggregate
   changes are coordinated with domain events (eventual consistency) or, across systems, with a saga
   ([ADR architecture-007](007-system-flow.md)).
6. **Optimistic concurrency.** Each aggregate has a `version`; saves use
   `UPDATE … WHERE id = $1 AND version = $2` and fail with a conflict error if no row is updated.
7. **State-based persistence by default.** The repository saves the aggregate's current state and
   its pending domain events into the outbox **in the same transaction**
   ([ADR architecture-002](002-event-driven.md)). Event-sourced aggregates are the exception and
   follow [ADR architecture-005](005-event-sourcing.md); we do not mix both styles in one aggregate.
8. **Currency and other context come from the domain**, never from hard-coded defaults.
9. **Factories** construct valid aggregates (`NewOrder`); rehydration from storage uses a separate
   constructor that does not raise events.

### Example: Order aggregate

`Money` is the value object from [ADR architecture-008](008-domain-driven-design.md).

```go
var (
	ErrOrderNotPending   = errors.New("order is not pending")
	ErrOrderNotConfirmed = errors.New("order is not confirmed")
	ErrEmptyOrder        = errors.New("order has no items")
	ErrInvalidQuantity   = errors.New("quantity must be positive")
	ErrItemNotFound      = errors.New("item not found")
	ErrVersionConflict   = errors.New("version conflict")
)

type OrderItem struct { // value object inside the aggregate
	ProductID ProductID
	Quantity  int
	UnitPrice Money
}

func (i OrderItem) Total() Money { return i.UnitPrice.Mul(i.Quantity) }

type Order struct {
	id         OrderID
	customerID CustomerID // reference by ID
	currency   Currency
	items      []OrderItem
	status     OrderStatus
	version    int
	events     []DomainEvent
}

func NewOrder(id OrderID, customerID CustomerID, currency Currency) *Order {
	o := &Order{id: id, customerID: customerID, currency: currency, status: OrderStatusPending}
	o.raise(OrderCreated{OrderID: id, CustomerID: customerID})
	return o
}

func (o *Order) AddItem(productID ProductID, qty int, price Money) error {
	if o.status != OrderStatusPending {
		return ErrOrderNotPending
	}
	if qty <= 0 {
		return ErrInvalidQuantity
	}
	if price.Currency() != o.currency {
		return ErrCurrencyMismatch
	}
	for i := range o.items {
		if o.items[i].ProductID == productID {
			o.items[i].Quantity += qty
			o.raise(OrderItemQuantityChanged{OrderID: o.id, ProductID: productID, Quantity: o.items[i].Quantity})
			return nil
		}
	}
	o.items = append(o.items, OrderItem{ProductID: productID, Quantity: qty, UnitPrice: price})
	o.raise(OrderItemAdded{OrderID: o.id, ProductID: productID, Quantity: qty})
	return nil
}

func (o *Order) RemoveItem(productID ProductID) error {
	if o.status != OrderStatusPending {
		return ErrOrderNotPending
	}
	for i := range o.items {
		if o.items[i].ProductID == productID {
			o.items = slices.Delete(o.items, i, i+1)
			o.raise(OrderItemRemoved{OrderID: o.id, ProductID: productID})
			return nil
		}
	}
	return ErrItemNotFound
}

// Total is derived, so it can never drift from the items.
func (o *Order) Total() Money {
	total := Zero(o.currency)
	for _, it := range o.items {
		total, _ = total.Add(it.Total()) // same currency guaranteed by AddItem
	}
	return total
}

func (o *Order) Confirm() error {
	if o.status != OrderStatusPending {
		return ErrOrderNotPending
	}
	if len(o.items) == 0 {
		return ErrEmptyOrder
	}
	o.status = OrderStatusConfirmed
	o.raise(OrderConfirmed{OrderID: o.id, CustomerID: o.customerID, Total: o.Total()})
	return nil
}

func (o *Order) Ship(trackingNumber string) error {
	if o.status != OrderStatusConfirmed {
		return ErrOrderNotConfirmed
	}
	o.status = OrderStatusShipped
	o.raise(OrderShipped{OrderID: o.id, TrackingNumber: trackingNumber})
	return nil
}

func (o *Order) raise(e DomainEvent)       { o.events = append(o.events, e) }
func (o *Order) PullEvents() []DomainEvent { e := o.events; o.events = nil; return e }
```

Deriving the total (instead of storing and recalculating it) removes a whole class of "total
mismatch" invariant checks.

### Cross-aggregate example: checkout

Checking out a cart and creating an order touch two aggregates, so they happen in two transactions:

1. `cart.Checkout()` marks the cart checked out and raises `CartCheckedOut{CartID, CustomerID, Items}`.
2. A handler for `CartCheckedOut` (delivered via the outbox) creates the `Order` in its own
   transaction, idempotently keyed by `CartID`.

### Repository

```go
func (r *OrderRepository) Save(ctx context.Context, o *Order) error {
	tx, err := r.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin tx: %w", err)
	}
	defer tx.Rollback()

	res, err := tx.ExecContext(ctx, `
		UPDATE orders SET status = $3, items = $4, version = version + 1
		WHERE id = $1 AND version = $2`,
		o.id, o.version, o.status, encodeItems(o.items))
	if err != nil {
		return fmt.Errorf("update order: %w", err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return ErrVersionConflict
	}
	if err := insertOutboxEvents(ctx, tx, o.PullEvents()); err != nil {
		return fmt.Errorf("insert outbox events: %w", err)
	}
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("commit: %w", err)
	}
	o.version++
	return nil
}
```

(New aggregates are inserted with `version = 0` by a separate `Create` method.)

## Consequences

### Positive

- Invariants are enforced in exactly one place.
- Small aggregates mean small transactions and fewer lock conflicts.
- Events leave the aggregate reliably through the outbox.

### Negative / Trade-offs

- Cross-aggregate consistency is eventual; UIs must tolerate intermediate states.
- Finding the right boundaries takes iteration.
- Queries spanning aggregates need read models or SQL views rather than aggregate traversal.

### Anti-patterns

- God aggregates that load half the database.
- Modifying two aggregates in one transaction "for convenience".
- Saving both a state snapshot and an event stream for the same aggregate.
- Exposing internal slices/maps that callers can mutate.
