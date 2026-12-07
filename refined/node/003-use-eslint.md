# ADR node-003: ESLint for Linting TypeScript

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-004](004-use-sort-imports.md)

## Context

Without an enforced linter, coding style and common mistakes (unused variables, floating
promises, accidental `any`) are caught inconsistently, if at all, in code review. The original
version of this ADR used the legacy `.eslintrc` + `.eslintignore` setup, which ESLint 9 no
longer uses by default.

## Decision

All Node/TypeScript projects use **ESLint** with **typescript-eslint**, configured with the
flat config file `eslint.config.mjs`, and run it in CI.

Installation:

```bash
npm install --save-dev eslint @eslint/js typescript-eslint
```

`eslint.config.mjs`:

```js
import eslint from '@eslint/js'
import tseslint from 'typescript-eslint'

export default tseslint.config(
  { ignores: ['node_modules/', 'dist/', 'coverage/'] },
  eslint.configs.recommended,
  ...tseslint.configs.recommended,
)
```

`package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

Rules:

- CI runs `npm run lint` and fails on errors.
- Ignores live in the `ignores` entry of the flat config (no `.eslintignore`).
- Projects MAY enable the type-aware presets (`tseslint.configs.recommendedTypeChecked`) for
  rules such as `no-floating-promises`.
- Formatting is left to Prettier (or the team's formatter); ESLint focuses on correctness.
- Project-wide rule changes are made in the shared config via PR, not with inline disables.

## Consequences

### Positive

- Consistent style and early detection of common bugs.
- Less style discussion in code review.

### Negative / Trade-offs

- Lint time in CI; type-aware rules are slower.
- Upgrading ESLint major versions occasionally requires config changes.

## Alternatives Considered

- **Biome:** much faster all-in-one linter/formatter; a valid future option, but smaller rule
  ecosystem today.
