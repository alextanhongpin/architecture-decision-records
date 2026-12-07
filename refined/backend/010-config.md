# ADR backend-010: Application Configuration

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-015](015-global-config.md) (runtime settings service), [ADR backend-016](016-versioned-config.md) (versioned config repository), [ADR backend-036](036-external-config.md) (external config sources)

## Context

Services need different settings per environment (hosts, timeouts, pool sizes, log level) and
secrets (database passwords, API keys). Poor practices cause real incidents: a typo in a variable
discovered at the first request instead of at boot, secrets committed in YAML, settings that
silently drift between environments, and package-level config variables mutated at runtime that
make tests order-dependent.

The original ADR built a custom reflection loader merging env vars, YAML files and an external
store, mixed `config:`/`default:` tags with invalid `validate:"range:1024,65535"` syntax,
re-registered the built-in `hostname` validator, and listed "lazy loading" and "hot reload" as
mitigations, which contradicts failing fast at startup. This revision is the canonical
configuration decision; ADRs backend-015, 016 and 036 align with it.

## Decision

Service configuration follows the **12-factor** model: environment variables are parsed **once at
startup** into a **typed, immutable struct**, validated, and the process **fails fast** on any
error. The struct is passed explicitly to the components that need it. There is **no global
mutable configuration**.

### Rules

- **Source:** environment variables are the runtime interface. Values may originate from a
  versioned config repository rendered at deploy time ([ADR backend-016](016-versioned-config.md))
  or Kubernetes ConfigMaps, but the application only reads its environment (plus mounted secret
  files where required).
- **Naming:** `UPPER_SNAKE_CASE`, prefixed by component (`DB_HOST`, `HTTP_READ_TIMEOUT`,
  `PAYMENTS_BASE_URL`).
- **Typed struct:** parsed with `github.com/caarlos0/env/v11` into nested structs; durations use
  Go syntax (`30s`), booleans use `strconv.ParseBool`.
- **Validation:** `github.com/go-playground/validator/v10` with its standard tags, plus explicit
  cross-field checks. All errors are reported together, then the process exits non-zero before
  opening any listener.
- **Defaults:** only for safe, non-environment-specific values (timeouts, pool sizes). Hosts,
  credentials and URLs are `required` — no `localhost` defaults that silently work in
  production.
- **Immutability:** `Load()` returns a value; components receive the sub-struct they need via
  constructors. No package-level `var Config`, no setters, no runtime mutation.
- **Changing configuration** means a new rollout (restart). We do not hot-reload service
  configuration.
- **Dynamic runtime settings** (feature flags, business thresholds editable by operators) are
  *data*, not configuration: they come from the runtime settings service
  ([ADR backend-015](015-global-config.md)) through an injected client, never by mutating this
  struct.
- **Secrets** are stored in a secret manager (Vault, AWS Secrets Manager, etc.) and injected at
  deploy time as env vars or files. They are never committed, never baked into images, and never
  logged: secret fields use a `Secret` type whose `String`/`LogValue` redacts.
- **Size limits:** if a value is too large for an env var (certificates, large JSON), mount it as
  a file and pass the path (`TLS_CERT_FILE`).
- **Effective config** (non-secret fields) is logged once at startup at `INFO` to aid debugging.
- **Documentation:** each service keeps a `.env.example` listing every variable; CI checks it
  against the struct.

### Example

```go
package config

type Config struct {
    Env     string `env:"APP_ENV,required" validate:"oneof=development staging production"`
    Service string `env:"SERVICE_NAME,required"`

    HTTP     HTTPConfig     `envPrefix:"HTTP_"`
    DB       DBConfig       `envPrefix:"DB_"`
    Log      LogConfig      `envPrefix:"LOG_"`
    Payments ServiceConfig  `envPrefix:"PAYMENTS_"`
}

type HTTPConfig struct {
    Port         int           `env:"PORT"          envDefault:"8080" validate:"min=1,max=65535"`
    ReadTimeout  time.Duration `env:"READ_TIMEOUT"  envDefault:"10s"  validate:"gt=0,lte=5m"`
    WriteTimeout time.Duration `env:"WRITE_TIMEOUT" envDefault:"10s"  validate:"gt=0,lte=5m"`
}

type DBConfig struct {
    Host           string `env:"HOST,required"     validate:"hostname|ip"`
    Port           int    `env:"PORT"              envDefault:"5432" validate:"min=1,max=65535"`
    Name           string `env:"NAME,required"`
    User           string `env:"USER,required"`
    Password       Secret `env:"PASSWORD,required"`
    MaxConns       int    `env:"MAX_CONNS"         envDefault:"25" validate:"min=1,max=100"`
    SSLMode        string `env:"SSL_MODE"          envDefault:"require" validate:"oneof=disable require verify-full"`
}

type LogConfig struct {
    Level  string `env:"LEVEL"  envDefault:"info" validate:"oneof=debug info warn error"`
    Format string `env:"FORMAT" envDefault:"json" validate:"oneof=json text"`
}

type ServiceConfig struct {
    BaseURL string        `env:"BASE_URL,required" validate:"url"`
    Timeout time.Duration `env:"TIMEOUT"           envDefault:"2s" validate:"gt=0"`
}

// Secret redacts itself in fmt and slog output.
type Secret string

func (Secret) String() string         { return "[REDACTED]" }
func (Secret) LogValue() slog.Value   { return slog.StringValue("[REDACTED]") }
func (s Secret) Reveal() string       { return string(s) }

func Load() (Config, error) {
    cfg, err := env.ParseAs[Config]()
    if err != nil {
        return Config{}, fmt.Errorf("parse config: %w", err)
    }
    if err := validator.New().Struct(cfg); err != nil {
        return Config{}, fmt.Errorf("validate config: %w", err)
    }
    if cfg.Env == "production" && cfg.DB.SSLMode == "disable" {
        return Config{}, errors.New("validate config: DB_SSL_MODE=disable is not allowed in production")
    }
    return cfg, nil
}
```

Startup wiring (fail fast, explicit injection):

```go
func main() {
    cfg, err := config.Load()
    if err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
    logger := logging.New(cfg.Service, cfg.Env, version, cfg.Log) // version set via -ldflags
    logger.Info("configuration loaded", slog.Any("http", cfg.HTTP), slog.Any("db", cfg.DB))

    db, err := postgres.Open(cfg.DB)
    // ...
    payments := payments.NewClient(cfg.Payments, httpClient)
}
```

### Testing

Tests build `Config` values directly (no environment needed) or use `t.Setenv` with
`env.ParseAs` to test parsing; table-driven tests cover missing required values, invalid ranges
and production-only rules.

## Consequences

### Positive

- Misconfiguration is caught at boot, before traffic, with all errors listed at once.
- Typed, immutable config removes a whole class of runtime and test-ordering bugs.
- Works identically locally, in CI and in Kubernetes; no config service is needed to start.
- Secrets stay out of code, images and logs.

### Negative / Trade-offs

- Changing a value requires a rollout; operator-tunable values must be modeled as runtime
  settings ([ADR backend-015](015-global-config.md)).
- Env vars are flat strings; deeply nested configuration is awkward (we keep config shallow).
- Two libraries (env parsing and validation) are added to every service.

## Alternatives Considered

- **Custom reflection loader with multiple sources and priorities**: more code, harder to reason
  about which source won; rejected.
- **Viper with config files and hot reload**: encourages global access and runtime mutation.
- **Fetching config from a remote store at startup**: adds a hard boot dependency; values are
  rendered into the environment at deploy time instead ([ADR backend-016](016-versioned-config.md),
  [ADR backend-036](036-external-config.md)).

## References

- [The Twelve-Factor App: Config](https://12factor.net/config)
- [caarlos0/env](https://github.com/caarlos0/env)
- [go-playground/validator](https://github.com/go-playground/validator)
