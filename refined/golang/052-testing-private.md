# ADR golang-052: Testing Private Functions and Fields

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-038](038-use-strict-layering.md), [ADR golang-014](014-http-snapshot-testing.md), [ADR golang-067](067-test-main.md)

## Context

Go controls visibility per package: lowercase identifiers are unexported. A test file can either live
in the same package (`package order`, *white-box*: sees everything) or in the external test package
(`package order_test`, *black-box*: sees only the exported API, like a real consumer).

The original ADR showed both approaches but also recommended reflection + `unsafe` helpers
(`GetPrivateField`, `SetPrivateField`, `CallPrivateMethod`) to reach unexported members from outside.
Those helpers bypass the type system, break silently on renames, and are unnecessary given the
options Go already provides. Its examples also used `snake_case` JSON and a non-standard error body.

## Decision

**Test through the public API by default (black-box); use white-box tests for complex unexported
logic; never use reflection or `unsafe` to reach private members.**

Rules:

1. Black-box tests (`package xxx_test`) MUST be used for: HTTP/gRPC handlers, exported package APIs,
   and integration tests across layers. They protect the contract and survive refactoring.
2. White-box tests (same package) MAY be used for complex unexported logic where testing through the
   public API would be indirect or combinatorially expensive: pricing calculations, query builders,
   parsers, state machines. Keep them table-driven.
3. When a black-box test needs a hook into internals, expose it through an `export_test.go` file in
   the package under test. It is compiled only during tests, so production API is unchanged:

   ```go
   // export_test.go
   package order

   var CalculateTotal = (*priceCalculator).calculateTotal

   func (s *Service) SetClock(c func() time.Time) { s.now = c }
   ```

4. Reflection or `unsafe` access to unexported fields/methods MUST NOT be used in tests.
5. If you keep wanting to test an unexported piece in depth, consider whether it is a separate concept
   that deserves its own small package with an exported API.
6. Do not test trivial code (plain field access, pure delegation).
7. Handler tests assert the real wire format: `camelCase` fields and the standard envelope
   (`data`, `error{code,message,details}`, `meta`), preferably with snapshots
   ([ADR golang-014](014-http-snapshot-testing.md)).
8. Prefer integer minor units for money in examples and code; floating point totals produce flaky
   equality assertions.

```go
// White-box: complex unexported logic, table-driven.
package order

func TestPriceCalculator_calculateTotal(t *testing.T) {
    calc := priceCalculator{taxBasisPoints: 1000, discountBasisPoints: 500}
    tests := []struct {
        name  string
        items []Item
        want  Money
    }{
        {"single item", []Item{{PriceCents: 10000, Quantity: 2}}, 20900}, // 200.00 - 5% + 10% tax
        {"empty", nil, 0},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            if got := calc.calculateTotal(tt.items); got != tt.want {
                t.Errorf("calculateTotal() = %d, want %d", got, tt.want)
            }
        })
    }
}
```

```go
// Black-box: handler contract.
package rest_test

func TestCreateOrder_validationError(t *testing.T) {
    h := rest.NewOrderHandler(fakeOrderService{})
    body := strings.NewReader(`{"customerId": "", "items": []}`)
    req := httptest.NewRequest(http.MethodPost, "/orders", body)
    rec := httptest.NewRecorder()

    h.ServeHTTP(rec, req)

    if rec.Code != http.StatusBadRequest {
        t.Fatalf("status = %d, want 400", rec.Code)
    }
    var resp struct {
        Data  any `json:"data"`
        Error struct {
            Code string `json:"code"`
        } `json:"error"`
    }
    if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
        t.Fatal(err)
    }
    if resp.Data != nil || resp.Error.Code != "VALIDATION_ERROR" {
        t.Errorf("unexpected body: %s", rec.Body)
    }
}
```

## Consequences

### Positive

- Contracts are protected by black-box tests; internals can be refactored freely.
- Complex internal logic still gets focused, fast tests.
- No fragile reflection helpers; renames are caught by the compiler.

### Negative / Trade-offs

- White-box tests couple to implementation details and must change with refactoring.
- `export_test.go` is a less familiar idiom and must be kept minimal.
- Developers need judgment to decide which style fits a given component.

## Alternatives Considered

- **Black-box only:** rejected; some algorithmic code is impractical to cover exhaustively through
  the public surface.
- **Reflection/`unsafe` helpers:** rejected (rule 4).
- **Exporting identifiers just for tests:** rejected; pollutes the production API.
