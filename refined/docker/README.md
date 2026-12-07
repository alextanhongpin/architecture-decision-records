# Docker ADRs

How we build and tag container images. This folder owns the canonical Docker decision:
multi-stage builds, distroless runtime images (scratch for static Go binaries), exec-form
`CMD`/`ENTRYPOINT`, and immutable version tags (never deploy `latest`).
See [CONVENTIONS](../CONVENTIONS.md).

| ADR | Title | Original |
|---|---|---|
| [docker-001](001-use-exec-syntax.md) | Use Exec Form for CMD and ENTRYPOINT | `docker/001-use-exec-syntax.md` |
| [docker-002](002-use-scratch-vs-alpine.md) | Base Image Selection (Distroless, Scratch, Alpine) | `docker/002-use-scratch-vs-alpine.md` |
| [docker-003](003-use-distroless.md) | Distroless Runtime Images | `docker/003-use-distroless.md` |
| [docker-004](004-version-tag.md) | Immutable Image Version Tags | `docker/004-version-tag.md` |
