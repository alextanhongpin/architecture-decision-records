# ADR golang-079: Authenticate With a Function, Not JWT Middleware

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-034](../backend/034-auth-token.md), [ADR golang-060](060-context.md), [ADR golang-077](077-clean-handler.md)

## Context

A common pattern is JWT middleware that verifies the token, stores the claims in
`context.Context`, and leaves handlers to fetch them back with a type assertion. The original
note rejected this as redundant, for three reasons:

- The middleware must be attached to every route that needs it. Forgetting one route means
  an unauthenticated endpoint.
- A context value is created only to be retrieved later. That is an untyped, implicit
  dependency, and a missing value surfaces as a runtime failure.
- A plain function call gives the same result explicitly.

## Decision

Handlers (or the handler adapter) obtain the authenticated principal by **calling an
authenticator function** that returns typed claims or an error. We do not use JWT-verifying
middleware that passes claims through the context.

Rules:

- `Authenticator.Authenticate(r *http.Request) (Principal, error)` verifies the token
  (signature, `exp`, `nbf`, `iss`, `aud`, and allowed algorithms) and returns a typed
  `Principal`.
- Endpoints that require auth call it first and return `401 UNAUTHENTICATED` on error.
  Authorization checks (`403 FORBIDDEN`) use the returned principal explicitly.
- For the typed handler adapter (ADR golang-077), authenticated routes are registered with an
  `Authed(...)` variant whose function signature receives the principal:
  `func(ctx, Principal, Req) (Res, error)`. Forgetting auth therefore doesn't compile.
- Cross-cutting middleware that doesn't produce data for handlers (request ID, logging,
  rate limiting, CORS) remains middleware.
- If something downstream that we don't control needs the user ID (e.g. the logger), it MAY
  be added to the context *in addition to* the explicit parameter, for logging only.

```go
func Authed[Req, Res any](auth *Authenticator, dec Decoder, enc Encoder,
	fn func(context.Context, Principal, Req) (Res, error)) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		p, err := auth.Authenticate(r)
		if err != nil {
			enc.EncodeError(w, r, err) // maps to 401
			return
		}
		Handle(dec, enc, func(ctx context.Context, req Req) (Res, error) {
			return fn(ctx, p, req)
		}).ServeHTTP(w, r)
	})
}
```

## Consequences

### Positive
- Auth requirements are visible in each route's signature and checked by the compiler.
- There are no untyped context lookups or hidden ordering dependencies between middleware.

### Negative / Trade-offs
- Each authenticated route uses a slightly different registration helper.
- Third-party handlers that expect claims in the context need a small adapter.

## Alternatives Considered
- **JWT middleware + context claims:** implicit, easy to forget on a route, and fails at
  runtime.
- **Route-group middleware:** reduces forgetting, but still relies on untyped context values.
