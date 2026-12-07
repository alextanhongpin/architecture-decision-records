# ADR node-004: Automatically Sorted Imports

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-003](003-use-eslint.md)

## Context

Unordered imports create noisy diffs and merge conflicts and make files harder to scan.
Sorting them by hand is a waste of review time.

## Decision

We sort imports and exports automatically with **eslint-plugin-simple-import-sort**, enforced
as errors and auto-fixed by `npm run lint:fix` and editor save actions.

Installation:

```bash
npm install --save-dev eslint-plugin-simple-import-sort
```

Add to the flat config from [ADR node-003](003-use-eslint.md):

```js
import simpleImportSort from 'eslint-plugin-simple-import-sort'

export default tseslint.config(
  // ...existing entries
  {
    plugins: { 'simple-import-sort': simpleImportSort },
    rules: {
      'simple-import-sort/imports': 'error',
      'simple-import-sort/exports': 'error',
    },
  },
)
```

`package.json` (the `--ext` flag is not used with flat config):

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

## Consequences

### Positive

- Deterministic import order, smaller diffs, fewer conflicts.
- Zero manual effort thanks to auto-fix.

### Negative / Trade-offs

- A one-off large diff when enabling it on an existing codebase.

## Alternatives Considered

- **`eslint-plugin-import` `order` rule:** more configurable but slower and more setup.
- **Prettier plugin for import sorting:** mixes formatting with semantics; we keep it in ESLint.
