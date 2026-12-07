# ADR node-007: Absolute Imports from the Source Root

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR node-003](003-use-eslint.md)

## Context

Deep relative imports (`../../../infra/db`) are hard to read and break when files move. With
this layout:

```text
src/
  infra/
    db.ts
  index.ts
```

we want to write:

```typescript
import { connect } from 'infra/db'
```

By default Node treats `infra/db` as a package name and looks only in `node_modules`. The
original ADR solved this with `NODE_PATH`, which only works for CommonJS (Node ignores
`NODE_PATH` for ES modules), and pointed `main` at a `.ts` file.

## Decision

We import application modules relative to the source root. TypeScript resolves them via
`tsconfig.json`, and Node resolves them at runtime via:

- **ES module projects (default for new projects):** Node.js **subpath imports** in
  `package.json`, using a `#` prefix.
- **Existing CommonJS projects:** `NODE_PATH` pointing to `src` in development and `dist` in
  production.

ESM projects:

```json
{
  "type": "module",
  "imports": {
    "#*": {
      "development": "./src/*.ts",
      "default": "./dist/*.js"
    }
  }
}
```

```typescript
import { connect } from '#infra/db'
```

In development, run with the `development` condition enabled (e.g.
`tsx --conditions=development src/index.ts`); production runs compiled `dist/` output.
TypeScript resolves `#` imports from `package.json` with `"module"`/`"moduleResolution"` set to
`"nodenext"` (or `"bundler"`).

CommonJS projects:

```json
{
  "main": "dist/index.js",
  "scripts": {
    "dev": "NODE_PATH=./src nodemon src/index.ts",
    "build": "tsc",
    "start": "NODE_PATH=./dist node dist/index.js"
  }
}
```

with `"baseUrl": "./src"` in `tsconfig.json` so the compiler resolves `infra/db`.

Rules:

- Use one style per project; do not mix relative and absolute imports for cross-folder modules.
- `main` always points to compiled JavaScript, never to `.ts` sources.

## Consequences

### Positive

- Readable imports that survive file moves.
- Subpath imports are a Node standard and work without runtime flags.

### Negative / Trade-offs

- Two mechanisms coexist until CommonJS projects migrate to ESM.
- `NODE_PATH` can shadow npm packages with the same name as a source folder; avoid such names.

## Alternatives Considered

- **tsconfig `paths` + `tsconfig-paths`/bundler aliases:** works, but needs extra runtime
  tooling.

## References

- https://github.com/Microsoft/TypeScript/issues/29272
- Node.js subpath imports: https://nodejs.org/api/packages.html#subpath-imports
