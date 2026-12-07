# ADR backend-036: External Configuration Sources

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Aligns with [ADR backend-010](010-config.md) (canonical config model), [ADR backend-015](015-global-config.md) (runtime settings service) and [ADR backend-016](016-versioned-config.md) (versioned config repository). Related: [ADR backend-005](005-use-healthcheck.md), [ADR backend-013](013-logging.md)

## Context

Configuration values originate outside the service: a versioned config repository, a secret
manager, platform metadata (Kubernetes namespace, region), and operator-editable runtime settings.
We need one clear rule for how each external source reaches a running process so that every
service is predictable, testable and safe.

The original ADR built a generic `ConfigManager` with pluggable providers (Git, environment, HTTP
config server) that services queried **by key at runtime**. That design contradicted backend-010:

- values were fetched lazily on first use, so a missing or malformed key surfaced at the first
  request instead of at boot;
- typed getters (`GetString(key, default)`) silently fell back to defaults on errors, hiding
  misconfiguration in production;
- watchers mutated a shared cache and invoked callbacks in goroutines, i.e. global, runtime-mutable
  configuration with data races (the watcher slice was unprotected);
- the Git provider shelled out to `git clone/pull` from every pod, needed repository credentials
  at runtime, and stored "encrypted" secrets in the repository;
- it used `ioutil`, `interface{}` values and a custom logger interface instead of `log/slog`.

## Decision

External sources are resolved **outside or before** the application's configuration loading, and
the service sees only its environment (plus mounted files), parsed once into the typed, validated,
immutable struct of backend-010. Services contain no generic key-value config client.

| Source | What it holds | How it reaches the service | When |
|---|---|---|---|
| Versioned config repository (backend-016) | Non-secret, per-environment values | Rendered by the deploy pipeline into ConfigMaps / env vars | Deploy time |
| Secret manager (Vault, AWS Secrets Manager, GCP Secret Manager) | Credentials, keys, certificates | Injected by the platform (External Secrets Operator / CSI driver / agent) as env vars or mounted files | Deploy / pod start |
| Platform metadata | Namespace, region, pod name, version | Kubernetes downward API env vars | Pod start |
| Runtime settings service (backend-015) | Feature flags, operator-tunable business thresholds | Typed client injected into the components that need it | Runtime, read as data |

### Rules

1. **Only env vars and mounted files.** Application code reads configuration exclusively through
   `config.Load()` (backend-010). No runtime calls to Git, config servers or key-value stores to
   obtain configuration.
2. **Fail fast.** If a required value is missing or invalid, the process exits at startup before
   serving traffic (readiness never turns green, backend-005). No silent defaults for
   environment-specific values.
3. **No runtime mutation, no hot reload.** A configuration change is a new rollout. The deploy
   pipeline triggers the rollout when the rendered config or a referenced secret version changes
   (for example a checksum annotation on the Deployment).
4. **No secrets in repositories**, encrypted or not. Config repositories hold references
   (secret names/paths), and the platform resolves them from the secret manager.
5. **Secret rotation.** Rotated secrets are delivered by a rollout, or — for mounted files — the
   client re-reads the file when it reconnects (for example a database driver's password callback).
   Short-lived cloud credentials come from the platform identity (workload identity / IRSA) through
   the SDK's credential provider; they are credentials, not configuration, and never enter the
   config struct.
6. **Dynamic values are runtime settings.** Anything operators must change without a rollout is
   modeled in backend-015 and accessed through its typed client with a declared safe default per
   setting. Infrastructure wiring (hosts, ports, pool sizes, credentials) is never a runtime setting.
7. **Precedence** is decided before the process starts: the pipeline renders one environment per
   deployment; there is no in-process merging of multiple providers.
8. **Local development** uses a `.env` file (git-ignored) loaded by the developer's tooling, not by
   the service, and `.env.example` documents every variable (backend-010).
9. **Audit.** Changes to config repositories go through pull requests (backend-016); secret
   manager access is audited by the provider; runtime setting changes are audited by backend-015.
   The service logs its effective non-secret config once at startup (backend-013).

### Example: deployment wiring

```yaml
# Rendered by the pipeline from the config repository (backend-016).
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-config
data:
  APP_ENV: production
  SERVICE_NAME: orders
  HTTP_READ_TIMEOUT: 10s
  DB_HOST: orders-db.internal
  DB_MAX_OPEN_CONNS: "40"
  PAYMENTS_BASE_URL: https://payments.internal
---
# Synced from the secret manager by the External Secrets Operator.
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: orders-secrets
spec:
  secretStoreRef: { name: platform-vault, kind: ClusterSecretStore }
  target: { name: orders-secrets }
  data:
    - secretKey: DB_PASSWORD
      remoteRef: { key: prod/orders/db, property: password }
    - secretKey: PAYMENTS_API_KEY
      remoteRef: { key: prod/orders/payments, property: apiKey }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  template:
    metadata:
      annotations:
        config/checksum: "<sha256 of rendered config + secret versions>" # forces rollout on change
    spec:
      containers:
        - name: orders
          image: registry.example.com/orders:1.42.0
          envFrom:
            - configMapRef: { name: orders-config }
            - secretRef: { name: orders-secrets }
          env:
            - name: POD_NAMESPACE
              valueFrom: { fieldRef: { fieldPath: metadata.namespace } }
```

### Example: service startup

```go
func main() {
	cfg, err := config.Load() // env -> typed struct -> validate (ADR backend-010)
	if err != nil {
		slog.Error("invalid configuration", "error", err)
		os.Exit(1)
	}
	logger := logging.New(cfg.Log, cfg.Service, cfg.Env)
	logger.Info("configuration loaded", "config", cfg.Redacted())

	// Dynamic values come from the runtime settings service, not from cfg (ADR backend-015).
	settings := settingsclient.New(cfg.Settings, logger)

	srv := app.New(cfg, settings, logger) // explicit dependencies, no globals
	if err := srv.Run(context.Background()); err != nil {
		logger.Error("server stopped", "error", err)
		os.Exit(1)
	}
}
```

## Consequences

### Positive

- One mental model for every service: external sources are the platform's concern; the service
  reads a validated struct.
- Misconfiguration is caught at startup or in the pipeline, not at the first request.
- No Git or secret-manager credentials and no config-server dependency inside application pods.
- Config changes are versioned, reviewed and rolled out like code, and can be rolled back.

### Negative / Trade-offs

- Every static config change needs a rollout (seconds to minutes).
- Requires platform components (External Secrets Operator or CSI driver, pipeline rendering).
- Teams must classify each value correctly as static config, secret, or runtime setting.

## Alternatives Considered

- **In-process provider chain with lazy key lookup and watchers** (original) — late failures,
  silent defaults, global mutable state. Rejected.
- **Services pulling a Git config repository at runtime** — runtime dependency on Git, credentials in
  every pod. Rejected (backend-016).
- **Spring Cloud Config / Consul KV as the live source of service config** — reintroduces runtime
  coupling and hot reload. Rejected; Consul/etcd may back the runtime settings service only.
- **Encrypted secrets in the config repository (SOPS, sealed values)** — workable, but splits secret
  storage across tools and complicates rotation and audit. Rejected in favor of the secret manager.
