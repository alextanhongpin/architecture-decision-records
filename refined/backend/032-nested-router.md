# ADR backend-032: Nested Routing with the Standard Library

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-026](026-red-monitoring.md) (route labels), [ADR backend-025](025-json-response.md) (responses), [ADR backend-002](002-correlation-id.md) (request ID middleware), [ADR backend-013](013-logging.md) (request logging), [ADR backend-004](004-use-rate-limiting.md) (rate limiting), [ADR backend-034](034-auth-token.md) (auth middleware), [ADR backend-005](005-use-healthcheck.md) (health checks)

## Context

As services grow we want routes grouped by API version, feature and audience (`/api/v1/users`,
`/admin/...`) with middleware applied per group (auth for protected routes, stricter limits for
admin). Go 1.22's `http.ServeMux` supports method patterns and path wildcards
(`GET /users/{id}`, `r.PathValue("id")`), so a third-party router is no longer needed.

The original ADR's examples did not work as intended:

- Sub-routers were mounted with `mux.Handle("GET /api/v1/", …)`, so every `POST`, `PUT` and
  `DELETE` under the prefix returned 405/404.
- `Group()` created a fresh, unattached `ServeMux`; routes registered on a group were never served.
- Prefixes were concatenated with method patterns (`"/api/v1" + "GET /health"` →
  `"/api/v1GET /health"`), an invalid pattern.
- `http.StripPrefix` with a wildcard (`/{id}/items`) cannot work; the prefix is matched literally.
- Context values used string keys, CORS allowed `*` together with `Authorization`, and health was
  served at `/health` instead of `/livez`/`/readyz`.

## Decision

Each service has **one root `http.ServeMux`**. Nesting is expressed with a small `Router` helper
that holds a path prefix and a middleware chain and registers **full patterns** (`METHOD
/prefix/path`) on the shared root mux. We do not nest `ServeMux` instances with `StripPrefix`,
except for mounting opaque handlers such as static file servers.

### Rules

1. Patterns always include the method: `GET /api/v1/users/{id}`. Path parameters are read with
   `r.PathValue`.
2. Groups are created with `Group(prefix, middleware...)`; a child inherits its parent's prefix and
   middleware and appends its own.
3. Global middleware (order, outermost first): recover → request ID (backend-002) → logging
   (backend-013) → metrics (backend-026, innermost around the mux) — applied once around the root.
   Group middleware (auth, role checks, rate limits, CORS) is applied per route at registration.
4. API versions are top-level groups (`/api/v1`, `/api/v2`). Admin routes live under `/admin` with
   authentication and role middleware and are not exposed on the public ingress.
5. Health endpoints are `GET /livez` and `GET /readyz` on the root, outside versioned groups and
   without auth (backend-005).
6. Context keys are unexported struct types, never strings.
7. CORS uses an explicit origin allow-list from configuration; `*` is never combined with
   credentials.
8. Each feature package exposes `Routes(r *router.Router)` so features register themselves
   without knowing their mount point.

### Router helper

```go
package router

import (
	"net/http"
	"slices"
	"strings"
)

type Middleware func(http.Handler) http.Handler

type Router struct {
	mux    *http.ServeMux
	prefix string
	mw     []Middleware
}

func New() *Router { return &Router{mux: http.NewServeMux()} }

// Group returns a child router sharing the same mux.
func (r *Router) Group(prefix string, mw ...Middleware) *Router {
	return &Router{
		mux:    r.mux,
		prefix: r.prefix + strings.TrimSuffix(prefix, "/"),
		mw:     append(slices.Clone(r.mw), mw...),
	}
}

func (r *Router) Use(mw ...Middleware) { r.mw = append(r.mw, mw...) }

// Handle registers "METHOD prefix+path" with the group's middleware applied.
func (r *Router) Handle(method, path string, h http.Handler) {
	for i := len(r.mw) - 1; i >= 0; i-- {
		h = r.mw[i](h)
	}
	r.mux.Handle(method+" "+r.prefix+path, h)
}

func (r *Router) HandleFunc(method, path string, h http.HandlerFunc) { r.Handle(method, path, h) }

// ServeHTTP serves the shared root mux.
func (r *Router) ServeHTTP(w http.ResponseWriter, req *http.Request) { r.mux.ServeHTTP(w, req) }
```

### Composition

```go
func NewHTTPHandler(d Deps) http.Handler {
	root := router.New()
	root.HandleFunc("GET", "/livez", health.Live)
	root.HandleFunc("GET", "/readyz", d.Health.Ready)
	root.Handle("GET", "/metrics", promhttp.Handler())

	v1 := root.Group("/api/v1", cors.AllowOrigins(d.Cfg.CORS.Origins), d.RateLimit.PerClient)
	v1.HandleFunc("GET", "/version", version.Handler)

	authed := v1.Group("", d.Auth.Required)
	users.Routes(authed.Group("/users"), d.Users)
	orders.Routes(authed.Group("/orders"), d.Orders)

	admin := root.Group("/admin", d.Auth.Required, auth.RequireRole("admin"))
	adminusers.Routes(admin.Group("/users"), d.AdminUsers)

	// Global middleware, outermost first; metrics wraps the mux directly (backend-026).
	return recoverer(requestid.Middleware(d.Logger)(logging.Requests(metrics.Middleware(root))))
}
```

A feature registers relative paths; nested resources are just longer patterns:

```go
package orders

func Routes(r *router.Router, h *Handler) {
	r.HandleFunc("GET", "/", h.List)              // GET /api/v1/orders/
	r.HandleFunc("POST", "/", h.Create)
	r.HandleFunc("GET", "/{id}", h.Get)
	r.HandleFunc("PATCH", "/{id}", h.Update)
	r.HandleFunc("DELETE", "/{id}", h.Delete)

	items := r.Group("/{id}/items")
	items.HandleFunc("GET", "/", h.ListItems)     // GET /api/v1/orders/{id}/items/
	items.HandleFunc("POST", "/", h.AddItem)
	items.HandleFunc("DELETE", "/{itemId}", h.RemoveItem)
}
```

Trailing-slash patterns such as `GET /api/v1/orders/` match the whole subtree in `ServeMux`;
collection routes therefore use `{$}` when an exact match is needed:
`r.HandleFunc("GET", "/{$}", h.List)`. Teams pick one style per service and keep it consistent.

### Auth context key

```go
type claimsKey struct{}

func WithClaims(ctx context.Context, c *Claims) context.Context {
	return context.WithValue(ctx, claimsKey{}, c)
}

func ClaimsFrom(ctx context.Context) (*Claims, bool) {
	c, ok := ctx.Value(claimsKey{}).(*Claims)
	return c, ok
}
```

### Testing

Routes are tested end to end through `NewHTTPHandler` with `httptest`, asserting status codes for
every method on nested paths (this is what would have caught the original `GET`-only mounts), and
that protected groups return `401` without credentials.

## Consequences

### Positive

- No third-party router dependency; patterns are visible and greppable.
- Middleware composition per group is explicit and correct.
- `r.Pattern` gives bounded metric labels for free.

### Negative / Trade-offs

- `ServeMux` lacks regex constraints on wildcards; parameters are validated in handlers.
- Conflicting patterns panic at registration (useful, but surprising at first).
- Middleware is applied per route, so a group's middleware list is fixed once routes are registered.

## Alternatives Considered

- **chi / gorilla/mux / Gin** — mature, but redundant since Go 1.22; gorilla/mux was archived for a
  period and Gin uses its own context type. Existing services may keep their router until rewritten.
- **Nested `ServeMux` with `StripPrefix`** (original) — breaks method routing and wildcards in
  prefixes. Rejected except for opaque sub-handlers such as file servers.
