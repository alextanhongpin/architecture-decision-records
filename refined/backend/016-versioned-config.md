# ADR backend-016: Versioned Configuration Repository

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-010](010-config.md) (canonical config model), [ADR backend-015](015-global-config.md) (runtime settings), [ADR backend-036](036-external-config.md) (external config sources); docker-004 (immutable version tags) aligns with this ADR

## Context

Per-environment configuration values (hosts, timeouts, pool sizes, flags for static behavior)
are often edited by hand in deployment consoles. That leaves no audit trail, no review, no
atomic rollback, and environments drift apart.

The original ADR proposed a Git repository for configuration, which solves these problems, but
had services clone the repository **at runtime** with go-git, watch it for changes and hot-reload;
baked the config into images by passing a Git token as a Docker build argument (which leaks into
image history) on top of `alpine:latest`; and stored database and Redis passwords in the YAML.
Those parts contradict [ADR backend-010](010-config.md) and our Docker rules. This revision keeps
the repository and moves its consumption to deploy time.

## Decision

Non-secret configuration values live in a **dedicated, versioned Git repository**, validated
against schemas in CI, released as **immutable tags**, and **rendered into each service's
environment at deploy time** (Kubernetes ConfigMap / env vars). Applications never read the
repository; they read environment variables as defined in [ADR backend-010](010-config.md).

### Repository layout

```text
config-repo/
├── schemas/
│   └── order-api.schema.json        # JSON Schema of the service's env/config keys
├── base/
│   └── order-api.yaml               # defaults shared by all environments
├── environments/
│   ├── staging/order-api.yaml       # overrides only
│   └── production/order-api.yaml
└── scripts/
    └── render.sh                    # base + overrides → env file / ConfigMap
```

```yaml
# environments/production/order-api.yaml
HTTP_READ_TIMEOUT: 10s
DB_HOST: orders-db.prod.internal
DB_MAX_CONNS: "40"
PAYMENTS_BASE_URL: https://api.payments.example.com
LOG_LEVEL: info
```

### Rules

- **No secrets**, ever. Secrets are referenced by name and injected by the secret manager
  integration (e.g. External Secrets Operator), never stored in the repository. A CI secret
  scanner blocks commits containing credentials.
- **Schema first:** each service publishes a JSON Schema of its keys; CI validates every
  environment file (`ajv validate`) and also checks the rendered result against the service's
  `.env.example`.
- **Review:** changes go through pull requests with CODEOWNERS per service; production overrides
  require approval from the owning team.
- **Releases:** merging to `main` creates an immutable tag (`config-YYYYMMDDHHMMSS`). The
  deployment manifest pins **both** the image tag and the config tag, so code and config are
  deployed — and rolled back — together.
- **Rendering:** the deploy pipeline renders base + environment overrides into a ConfigMap whose
  name includes a content hash (Kustomize `configMapGenerator` or Helm checksum annotation), so
  any config change triggers a normal rolling restart.
- **No runtime fetch or hot reload:** services do not clone, pull or watch the repository.
  A config change is a rollout. Values that must change without a rollout are runtime settings
  ([ADR backend-015](015-global-config.md)).
- **Drift detection:** a scheduled job compares the live ConfigMaps with the rendered output of
  the deployed tag and alerts on differences.
- **Bootstrap:** the only configuration not in this repository is what the platform needs to
  deploy (cluster credentials), held by the CI system.

### Pipeline

```yaml
# .github/workflows/config.yml (config-repo)
name: config
on:
  pull_request:
  push:
    branches: [main]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm i -g ajv-cli
      - name: Validate every environment against its schema
        run: |
          for schema in schemas/*.schema.json; do
            svc=$(basename "$schema" .schema.json)
            for env in environments/*/; do
              ./scripts/render.sh "$svc" "$(basename "$env")" > "/tmp/$svc.json"
              ajv validate -s "$schema" -d "/tmp/$svc.json"
            done
          done
      - name: Scan for secrets
        uses: gitleaks/gitleaks-action@v2
  release:
    needs: validate
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          tag="config-$(date -u +%Y%m%d%H%M%S)"
          git tag "$tag" && git push origin "$tag"
```

Service deployment (Kustomize):

```yaml
# deploy/production/kustomization.yaml
resources:
  - ../../base
images:
  - name: order-api
    newName: registry.example.com/order-api
    newTag: 1.8.0                       # immutable image tag
configMapGenerator:
  - name: order-api-config
    envs:
      - config/order-api.env            # rendered from config-repo tag config-20261206101500
```

The container then simply uses `envFrom: [{configMapRef: {name: order-api-config}}]` plus
secret references; the application code is unchanged from [ADR backend-010](010-config.md).

## Consequences

### Positive

- Full history, blame and review for every configuration change.
- Code and config roll out and roll back together, pinned by tags.
- Schema validation catches invalid values before deployment; the app's own validation is the
  second line of defense.
- No runtime dependency on Git; images contain no configuration or credentials.

### Negative / Trade-offs

- Every config change requires a pipeline run and a rolling restart.
- Changes that touch several services need coordinated releases.
- One more repository and pipeline to maintain.

## Alternatives Considered

- **Runtime clone/pull with hot reload**: rejected; boot-time dependency on Git, credentials in
  every pod, and mutable config at runtime.
- **Baking config into images**: couples one image to one environment and risks leaking tokens
  via build args.
- **Config in each service repository**: workable for small teams; a central repository gives
  cross-service visibility and uniform validation. Teams MAY keep `base/` values next to the code
  if the same rendering and validation rules apply.
- **Peru / Jsonnet-based distribution**: more tooling than needed; Kustomize/Helm already render
  manifests.

## References

- [The Twelve-Factor App: Config](https://12factor.net/config)
- [Kustomize configMapGenerator](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/configmapgenerator/)
- [External Secrets Operator](https://external-secrets.io/)
