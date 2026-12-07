# ADR docker-003: Distroless Runtime Images

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR docker-002](002-use-scratch-vs-alpine.md), [ADR docker-001](001-use-exec-syntax.md), [ADR docker-004](004-version-tag.md)

## Context

[ADR docker-002](002-use-scratch-vs-alpine.md) makes distroless the default runtime base image.
Distroless images contain only the application's runtime dependencies (CA certificates,
timezone data, a minimal `/etc/passwd`, and glibc or a language runtime where needed) and no
shell, package manager or other programs. This gives most of the security benefit of scratch
without manually copying certificates, tzdata and user entries.

This ADR defines which distroless variants we use and how we build, run and debug them.

## Decision

Services use **distroless Debian 12 images**, built with multi-stage Dockerfiles, running as
the built-in non-root user, with an exec-form `ENTRYPOINT`.

Variant selection:

| Workload | Runtime image |
|---|---|
| Go (static, `CGO_ENABLED=0`), Rust (static) | `gcr.io/distroless/static-debian12:nonroot` |
| Binaries linked against glibc (e.g. Go with cgo) | `gcr.io/distroless/base-debian12:nonroot` |
| Binaries needing libgcc/libstdc++ | `gcr.io/distroless/cc-debian12:nonroot` |
| Node.js | `gcr.io/distroless/nodejs22-debian12:nonroot` |
| Python | `gcr.io/distroless/python3-debian12:nonroot` |
| Java | `gcr.io/distroless/java21-debian12:nonroot` |

Rules:

- Use the `:nonroot` tag (UID/GID 65532); do not copy `/etc/passwd` from the builder.
- Do not copy CA certificates or tzdata; distroless already includes them.
- Pin the base image by version tag and, in production builds, by digest
  (`@sha256:...`), updated by an automated dependency bot ([ADR docker-004](004-version-tag.md)).
- `:debug` variants (which add a busybox shell) are for local troubleshooting only and MUST NOT
  be deployed.
- Run with a read-only root filesystem where possible (`readOnlyRootFilesystem: true`, with an
  `emptyDir` for `/tmp` if needed).
- Language images already set the interpreter as entrypoint: use
  `CMD ["index.js"]` for Node and `CMD ["main.py"]` for Python, not `ENTRYPOINT ["node", ...]`.
- Images are scanned for vulnerabilities in CI (e.g. Trivy) and the build fails on fixable
  critical findings.

Go example:

```dockerfile
FROM golang:1.23 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download && go mod verify
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/app /app
EXPOSE 8080
ENTRYPOINT ["/app"]
```

Node example:

```dockerfile
FROM node:22-bookworm AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM gcr.io/distroless/nodejs22-debian12:nonroot
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
CMD ["dist/index.js"]
```

Health checks without `curl`:

- In Kubernetes, use HTTP probes on `/livez` and `/readyz` ([ADR backend-005](../backend/005-use-healthcheck.md));
  no tooling is needed in the image.
- For plain Docker/Compose, the binary supports a `--health-check` flag that calls its own
  `/livez` endpoint and exits non-zero on failure:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD ["/app", "--health-check"]
```

```go
func runHealthCheck(addr string) error {
	client := &http.Client{Timeout: 3 * time.Second}
	resp, err := client.Get("http://localhost" + addr + "/livez")
	if err != nil {
		return fmt.Errorf("health check: %w", err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("health check: unexpected status %d", resp.StatusCode)
	}
	return nil
}
```

Debugging:

- Locally: build the same Dockerfile with the `:debug` base (`--build-arg` or a separate
  target) and `docker run -it --entrypoint=sh`.
- In Kubernetes: attach an ephemeral container,
  `kubectl debug -it <pod> --image=busybox:1.36 --target=<container>`.

## Consequences

### Positive

- Minimal attack surface: no shell or package manager for an attacker to use.
- Few OS packages, so vulnerability scans are short and actionable.
- Non-root by default, certificates and tzdata included.

### Negative / Trade-offs

- No shell for `docker exec` debugging; teams must learn ephemeral debug containers.
- Language images lag slightly behind upstream runtime releases.
- Dependence on Google-maintained images and the `gcr.io` registry (mirror into our registry).

## Alternatives Considered

- **Scratch:** smaller still, allowed for static Go binaries ([ADR docker-002](002-use-scratch-vs-alpine.md)).
- **Alpine / slim Debian:** shell access, but more packages and CVEs.
- **Chainguard/Wolfi images:** similar philosophy; acceptable alternative if distroless lacks a
  runtime we need.

## References

- https://github.com/GoogleContainerTools/distroless
