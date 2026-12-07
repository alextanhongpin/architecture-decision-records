# Node.js / TypeScript ADRs

Conventions for Node.js and TypeScript services: typing, validation, errors, tooling and
migrations. See [CONVENTIONS](../CONVENTIONS.md).

Typing guidance in short: parse external input with Zod schemas and infer types from them;
model domain primitives as branded types; derive string unions from `as const` arrays; throw
`AppError` subclasses with `SCREAMING_SNAKE_CASE` codes.

| ADR | Title | Original |
|---|---|---|
| [node-001](001-use-brand.md) | Branded Types for Domain Primitives | `node/001-use-brand.md` |
| [node-002](002-use-custom-errors.md) | Custom Application Errors | `node/002-use-custom-errors.md` |
| [node-003](003-use-eslint.md) | ESLint for Linting TypeScript | `node/003-use-eslint.md` |
| [node-004](004-use-sort-imports.md) | Automatically Sorted Imports | `node/004-use-sort-imports.md` |
| [node-005](005-use-zod.md) | Zod for Runtime Validation at Boundaries | `node/005-use-zod.md` |
| [node-006](006-use-migration.md) | Database Migrations in Node Projects | `node/006-use-migration.md` |
| [node-007](007-node-path.md) | Absolute Imports from the Source Root | `node/007-node-path.md` |
| [node-008](008-string-union-types.md) | Validating String Union Types | `node/008-string-union-types.md` |
| [node-009](009-use-short-text-and-long-text.md) | Short Text and Long Text Types | `node/009-use-short-text-and-long-text.md` |
