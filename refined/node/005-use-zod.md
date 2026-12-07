# ADR node-005: Zod for Runtime Validation at Boundaries

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-001](001-use-brand.md), [ADR node-002](002-use-custom-errors.md), [ADR node-008](008-string-union-types.md)

## Context

TypeScript types disappear at runtime. Data crossing a boundary, such as user input in the
REST layer or rows returned by SQL in the repository layer, can have any shape, and a type
annotation alone does not check it. We need runtime validation that also gives us static
types, without maintaining types and validators separately.

## Decision

We use **Zod** to validate and parse all data entering the application. The **schema is the
source of truth**; TypeScript types are inferred from it with `z.infer`. This follows the
shared typing guidance in [ADR node-001](001-use-brand.md).

Rules:

- Every boundary (HTTP request bodies/params, env vars, database rows, queue messages, third
  party API responses) MUST parse input with a schema (`schema.parse` or `safeParse`) before
  use.
- Types for boundary data are derived with `z.infer<typeof Schema>`; we do not hand-write a
  duplicate type.
- Branded domain primitives ([ADR node-001](001-use-brand.md)) are produced by schemas that
  refine and then cast in one place.
- String unions use `z.enum` over the same `as const` array as the union type
  ([ADR node-008](008-string-union-types.md)).
- Validation failures are converted into an `AppError` subclass with the Zod issues in
  `details` ([ADR node-002](002-use-custom-errors.md)).

Objects and inferred types:

```typescript
import { z } from 'zod'

// All properties are required by default.
export const Dog = z.object({
  name: z.string(),
  age: z.number().int().nonnegative(),
})

export type Dog = z.infer<typeof Dog> // { name: string; age: number }
```

Branded types:

```typescript
import { z } from 'zod'
import { type Email, isEmail } from '../types/email' // from node-001

export const EmailSchema = z
  .string()
  .refine(isEmail, { message: 'invalid email' })
  .transform((value) => value as Email)

export const LoginRequestSchema = z.object({
  email: EmailSchema,
  password: z.string().min(8),
})

export type LoginRequest = z.infer<typeof LoginRequestSchema> // { email: Email; password: string }
```

Custom error details inside a schema:

```typescript
export const StrictEmailSchema = z.string().superRefine((value, ctx) => {
  if (!isEmail(value)) {
    const error = new EmailValidationError(value)
    ctx.addIssue({ code: 'custom', message: error.message, params: error.toJSON() })
  }
}).transform((value) => value as Email)
```

Converting validation failures:

```typescript
export class LoginValidationError extends AppError<{ issues: z.ZodIssue[] }> {
  readonly code = 'LOGIN_VALIDATION_FAILED'
  readonly kind = ErrorKind.BadInput

  constructor(issues: z.ZodIssue[]) {
    super('invalid login request', { issues })
  }
}

const result = LoginRequestSchema.safeParse(req.body)
if (!result.success) {
  throw new LoginValidationError(result.error.issues)
}
const login: LoginRequest = result.data
```

## Consequences

### Positive

- One definition gives both runtime validation and static types.
- Invalid data is rejected at the edge with consistent errors.

### Negative / Trade-offs

- Runtime cost of parsing (negligible for typical payloads, measurable for very large ones).
- A dependency on Zod in boundary code (domain code depends only on the `Brand` helper).

## Alternatives Considered

- **Hand-written type guards:** no dependency, but verbose and easy to get out of sync.
- **class-validator / io-ts / Valibot:** viable; Zod has the best ergonomics and ecosystem for
  our use.
