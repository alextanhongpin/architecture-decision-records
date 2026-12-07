# ADR node-001: Branded Types for Domain Primitives

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-005](005-use-zod.md), [ADR node-008](008-string-union-types.md), [ADR node-009](009-use-short-text-and-long-text.md)

## Context

TypeScript type aliases are structural, so they do not stop us from passing an unvalidated
primitive where a domain value is expected:

```typescript
type Email = string

function printEmail(email: Email) {
  console.log(`your email is: ${email}`)
}

printEmail('not-an-email') // compiles: Email is just string
```

We want the compiler to guarantee that values such as emails, IDs or bounded texts have been
validated before they reach domain code.

## Decision

Domain primitives are modeled as **branded types**, defined with one shared `Brand` helper.
A branded value can only be produced by validation at the boundary, through a Zod schema
([ADR node-005](005-use-zod.md)) or an assertion function.

TypeScript typing guidance (shared by node-001, node-005, node-008 and node-009):

1. External input (HTTP bodies, query params, env vars, database rows, queue messages) is
   parsed with a **Zod schema**; types are inferred from schemas.
2. Domain primitives with invariants are **branded types**, produced by a schema or an
   assertion function, never by a bare `as` cast in application code.
3. Closed sets of strings are **string union types** derived from an `as const` array
   ([ADR node-008](008-string-union-types.md)).
4. Assertion functions (`asserts value is T`) and type guards (`value is T`) are used for
   internal checks and inside schemas; they throw domain errors ([ADR node-002](002-use-custom-errors.md)).

The shared helper:

```typescript
// src/types/brand.ts
declare const brand: unique symbol

export type Brand<T, B extends string> = T & { readonly [brand]: B }
```

Defining and producing a branded type:

```typescript
import type { Brand } from './brand'

export type Email = Brand<string, 'Email'>

export function isEmail(value: string): value is Email {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)
}

export function assertIsEmail(value: string): asserts value is Email {
  if (!isEmail(value)) {
    throw new EmailValidationError(value) // extends AppError, see node-002
  }
}

function printEmail(email: Email) {
  console.log(`your email is: ${email}`)
}

printEmail('john.appleseed@mail.com')
// Error: Argument of type 'string' is not assignable to parameter of type 'Email'.

const input: string = 'john.appleseed@mail.com'
assertIsEmail(input) // input is now Email
printEmail(input)    // OK
```

Rules:

- `as Email` casts are only allowed inside the validating function or schema itself, and in
  test fixtures.
- Brand names are `PascalCase` and match the type name.
- Brands carry no runtime cost; they exist only at compile time.

A generic non-null assertion is also provided for internal invariants:

```typescript
export function assertIsDefined<T>(value: T, name = 'value'): asserts value is NonNullable<T> {
  if (value === undefined || value === null) {
    throw new Error(`${name} is not defined`)
  }
}
```

## Consequences

### Positive

- The compiler enforces that only validated values reach domain functions.
- Function signatures document their invariants.

### Negative / Trade-offs

- Slightly more ceremony: every branded type needs a validator.
- Branded values must be re-validated (or cast in one trusted place) when loaded from storage.

## Alternatives Considered

- **Plain type aliases:** no safety.
- **Wrapper classes (`new Email(value)`):** safe, but add runtime allocation and break
  JSON serialization.
- **Zod's `.brand()`:** works, but produces Zod-specific brand types; we keep one `Brand` helper
  so domain code does not depend on Zod.
