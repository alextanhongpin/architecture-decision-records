# ADR docker-002: Base Image Selection (Distroless, Scratch, Alpine)

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR docker-003](003-use-distroless.md), [ADR docker-001](001-use-exec-syntax.md), [ADR docker-004](004-version-tag.md)

## Context

The runtime base image determines image size, attack surface, vulnerability count and how
easily a container can be debugged. The candidates:

| | Scratch | Distroless | Alpine | Debian/Ubuntu |
|---|---|---|---|---|
| Contents | nothing | CA certs, tzdata, `/etc/passwd`, (optionally) glibc / language runtime | musl, busybox shell, `apk` | full distro |
| Size (base) | 0 MB | ~2 MB (static) to ~20 MB (base) | ~5 MB | 30-100+ MB |
| Shell / package manager | no | no (`:debug` variants add busybox) | yes | yes |
| Non-root user | manual | built in (`:nonroot`, UID 65532) | manual | manual |
| libc | none (static only) | glibc | musl | glibc |

The originals of this ADR and [ADR docker-003](003-use-distroless.md) gave conflicting advice
(alpine for development and staging, scratch or distroless for production). Building different
images per environment means what we test is not what we ship.

## Decision

We use **one runtime image for all environments**, chosen as follows:

1. **Distroless is the default** runtime base for all services
   (`gcr.io/distroless/static-debian12:nonroot` for static binaries,
   `base-debian12` / `cc-debian12` for glibc-linked binaries, and the language images for Node,
   Python and Java). Details in [ADR docker-003](003-use-distroless.md).
2. **Scratch is allowed for static Go binaries** (`CGO_ENABLED=0`) when we want the absolute
   minimum. The Dockerfile MUST then copy CA certificates (and tzdata if needed, or build with
   `-tags timetzdata`) and set a numeric non-root `USER`.
3. **Alpine only when a shell or OS package is genuinely needed at runtime** (e.g. a tool the
   service shells out to that is not available otherwise). The reason MUST be documented in
   the Dockerfile, and the image still runs as non-root with exec-form `ENTRYPOINT`.
4. Full Debian/Ubuntu images are used only as **build** stages, never as runtime bases.

Rules that apply to all choices:

- Multi-stage builds: compile in a full builder image, copy only the artifact into the runtime
  image.
- Pin base images to a version tag (and optionally a digest); never `FROM ...:latest`
  ([ADR docker-004](004-version-tag.md)).
- Run as non-root; use exec-form `ENTRYPOINT` ([ADR docker-001](001-use-exec-syntax.md)).
- Debugging is done with the distroless `:debug` variant locally, or with ephemeral debug
  containers in Kubernetes (`kubectl debug -it <pod> --image=busybox --target=<container>`),
  not by shipping a shell in production images.
- Health checks do not rely on `curl`/`wget` in the image: Kubernetes probes call `/livez` and
  `/readyz` ([ADR backend-005](../backend/005-use-healthcheck.md)); for plain Docker, the binary
  provides a `--health-check` mode (see [ADR docker-003](003-use-distroless.md)).

Scratch example:

```dockerfile
FROM golang:1.23 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -tags timetzdata -o /out/app ./cmd/app

FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /out/app /app
USER 65532:65532
ENTRYPOINT ["/app"]
```

Alpine example (only with a documented need):

```dockerfile
FROM alpine:3.20
# Needed: the service shells out to `git` at runtime.
RUN apk add --no-cache ca-certificates git \
 && adduser -D -u 10001 app
COPY --from=builder /out/app /app
USER 10001
ENTRYPOINT ["/app"]
```

Verify a binary is static before using scratch or `static-debian12`:
`ldd ./app` must print `not a dynamic executable`.

## Consequences

### Positive

- Small images with minimal attack surface and few CVEs to triage.
- The same image is tested and deployed; no environment-specific variants.
- A single, predictable rule for choosing a base image.

### Negative / Trade-offs

- No shell in running containers; debugging needs `:debug` images or ephemeral containers.
- Scratch requires manual handling of certificates, timezone data and users.
- musl (alpine) and glibc differences can surface when alpine is used.

## Alternatives Considered

- **Alpine everywhere:** convenient shell access, but larger attack surface and musl quirks.
- **Different images per environment (alpine in dev, scratch in prod):** rejected; it breaks
  "test what you ship".
