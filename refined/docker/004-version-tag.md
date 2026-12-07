# ADR docker-004: Immutable Image Version Tags

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR docker-002](002-use-scratch-vs-alpine.md), [ADR docker-003](003-use-distroless.md), [ADR infra-003](../infra/003-policy.md)

## Context

The image tag is how a deployment says what it runs. Mutable tags (`latest`, `main`, `stable`)
point to different images over time, so we cannot tell what is deployed, rollbacks may pull a
different image than before, and nodes with cached images can run different code under the
same tag.

The original version of this ADR listed many strategies (semver, commit SHA, dependency hash,
timestamp, branch) and its example scripts tagged `latest` and `stable` on `main` while also
calling `latest` a bad practice. We need one consistent scheme.

## Decision

Every build produces images with **immutable, traceable version tags**; we **never deploy
`latest`** or any other moving tag.

Tags per build:

| Tag | When | Example | Purpose |
|---|---|---|---|
| `sha-<short-commit>` | every build | `myapp:sha-a1b2c3d` | Exact source traceability; default deploy tag for continuous deployment |
| `<semver>` | on a Git release tag `vX.Y.Z` | `myapp:1.4.2` | Human-readable releases |
| `pr-<number>-<short-commit>` | pull request builds | `myapp:pr-123-a1b2c3d` | Preview environments |

Rules:

- Tags are **immutable**: registry tag immutability is enabled (ECR/GAR/Harbor/GHCR settings),
  so a pushed tag can never be overwritten. A rebuild of the same commit gets the same content
  or fails to push.
- Deployments reference a `sha-*` or semver tag, ideally resolved to a digest
  (`myapp:1.4.2@sha256:...`). `latest`, branch names, `stable` and floating semver tags
  (`1`, `1.4`) MUST NOT be used in deployment manifests; admission policy rejects them
  ([ADR infra-003](../infra/003-policy.md)).
- We do not publish `latest` for internal service images. Base images in `FROM` are pinned to a
  version (and digest for production builds) and bumped by an automated dependency bot.
- Images carry OCI labels: `org.opencontainers.image.version`, `.revision` (full commit SHA),
  `.created`, `.source`.
- Environment promotion (dev → staging → prod) deploys the **same tag/digest**; we never rebuild
  per environment.
- A dependency hash (of `go.mod`, `go.sum`, `Dockerfile`) MAY be used as a **build cache key**,
  but never as a deploy tag, because it does not change when source code changes.
- Retention: keep all semver tags and anything deployed in the last 90 days; delete other
  `sha-*`/`pr-*` tags older than 30 days via registry lifecycle rules.
- Release images are signed (cosign) and verified at admission where supported.

CI example (GitHub Actions):

```yaml
- uses: docker/metadata-action@v5
  id: meta
  with:
    images: ghcr.io/acme/myapp
    flavor: |
      latest=false
    tags: |
      type=sha,prefix=sha-
      type=semver,pattern={{version}}
      type=ref,event=pr,prefix=pr-,suffix=-{{sha}}

- uses: docker/build-push-action@v6
  with:
    push: true
    tags: ${{ steps.meta.outputs.tags }}
    labels: ${{ steps.meta.outputs.labels }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

Rollback means redeploying the previous `sha-*`/semver tag, which is guaranteed to be the same
image as before.

## Consequences

### Positive

- We always know exactly which commit is running, in every environment.
- Rollbacks are deterministic.
- Promotion of one artifact through environments ("build once, deploy many").

### Negative / Trade-offs

- SHA tags are not human-friendly; semver tags and labels compensate.
- More tags to clean up; lifecycle rules are required.
- No convenient `latest` for ad-hoc local use; developers pull a specific tag.

## Alternatives Considered

- **`latest` / branch tags for deployment:** convenient, but non-reproducible and unsafe for
  rollback.
- **Timestamp tags:** ordered, but not traceable to source.
- **Dependency-hash tags:** efficient for caching, but identical across source changes.
