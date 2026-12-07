# ADR node-008: Validating String Union Types

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-001](001-use-brand.md), [ADR node-005](005-use-zod.md)

## Context

String unions (`'private' | 'group'`) model closed sets of values well, but they only exist at
compile time. Data arriving at runtime is just `string`, and we need to validate it without
repeating the list of allowed values in several places (type, validator, schema).

## Decision

Each string union is derived from a single **`as const` array**, which is also the source for
its type guard, assertion function and Zod schema. This follows the shared typing guidance in
[ADR node-001](001-use-brand.md).

```typescript
export const CHAT_TYPES = ['private', 'group'] as const

export type ChatType = (typeof CHAT_TYPES)[number] // 'private' | 'group'

export function isChatType(value: string): value is ChatType {
  return (CHAT_TYPES as readonly string[]).includes(value)
}

export function assertIsChatType(value: string): asserts value is ChatType {
  if (!isChatType(value)) {
    throw new TypeError(`ChatType: invalid value "${value}"`)
  }
}
```

At boundaries, use the same array with Zod ([ADR node-005](005-use-zod.md)):

```typescript
import { z } from 'zod'

export const ChatTypeSchema = z.enum(CHAT_TYPES)

const Message = z.object({ type: ChatTypeSchema })
const message = Message.parse({ type: 'private' }) // message.type: ChatType
```

Rules:

- Do not use TypeScript `enum` for string sets that cross boundaries; `as const` arrays give
  plain strings in JSON and an iterable list of values.
- Never cast (`as ChatType`) unvalidated input; use the guard, assertion or schema.
- Inside domain code, throw an `AppError` subclass instead of `TypeError` when the failure is
  user-facing ([ADR node-002](002-use-custom-errors.md)).

## Consequences

### Positive

- One source of truth for allowed values; type, guard and schema cannot drift.
- Exhaustive `switch` checks work on the union type.

### Negative / Trade-offs

- The `includes` check needs a widening cast to `readonly string[]`, a known TypeScript quirk.
