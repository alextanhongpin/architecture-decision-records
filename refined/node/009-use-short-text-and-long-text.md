# ADR node-009: Short Text and Long Text Types

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-001](001-use-brand.md), [ADR node-005](005-use-zod.md), [ADR database-005](../database/005-limit-text-length.md)

## Context

Unbounded text input lets users send extremely long strings, which wastes storage, bloats
indexes and can be abused. MySQL `VARCHAR(n)` rejects (or, in old modes, silently truncates)
overlong values; we prefer to tell users their text is too long rather than truncate it.
Postgres `TEXT` has no length limit, but business rules should still bound it.

## Decision

Free-text fields use two branded types ([ADR node-001](001-use-brand.md)), validated at the
boundary with the same limits as the database constraints
([ADR database-005](../database/005-limit-text-length.md)):

| Type | Max length | Typical use | Database |
|---|---|---|---|
| `ShortText` | 255 characters | names, titles, labels | `VARCHAR(255)` / `TEXT` + `CHECK (char_length(col) <= 255)` |
| `LongText` | 1,000 characters | descriptions, comments | `VARCHAR(1000)` / `TEXT` + `CHECK (char_length(col) <= 1000)` |

Fields with different business limits define their own branded type in the same way.

```typescript
import { z } from 'zod'
import type { Brand } from './brand'

export const SHORT_TEXT_MAX = 255
export const LONG_TEXT_MAX = 1000

export type ShortText = Brand<string, 'ShortText'>
export type LongText = Brand<string, 'LongText'>

export const ShortTextSchema = z.string().trim().max(SHORT_TEXT_MAX).transform((s) => s as ShortText)
export const LongTextSchema = z.string().trim().max(LONG_TEXT_MAX).transform((s) => s as LongText)

export function assertIsShortText(text: string): asserts text is ShortText {
  if (text.length > SHORT_TEXT_MAX) {
    throw new TextTooLongError('ShortText', SHORT_TEXT_MAX, text.length) // extends AppError
  }
}

function printShortText(text: ShortText) {
  console.log(text)
}

const title = ShortTextSchema.parse('hello') // ShortText
printShortText(title)
```

Rules:

- Validation errors are user-facing `AppError`s with code `TEXT_TOO_LONG` and the limit in
  `details`, so clients can show a helpful message.
- Limits are counted in characters, matching `char_length` in the database. (JavaScript
  `length` counts UTF-16 code units; use `[...text].length` where emoji-heavy input matters.)
- The database constraint is the last line of defense, not the primary validation.

## Consequences

### Positive

- Users get clear errors instead of silent truncation.
- Consistent limits between API, domain and database.

### Negative / Trade-offs

- Limits must be kept in sync across code and schema; constants and migrations are reviewed
  together.
