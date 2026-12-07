# ADR backend-034: Authentication Tokens and Sessions

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-025](025-json-response.md) (`UNAUTHORIZED`, `TOKEN_EXPIRED`, `FORBIDDEN`), [ADR backend-032](032-nested-router.md) (auth middleware, context keys), [ADR backend-035](035-redis-naming.md) (session keys), [ADR backend-004](004-use-rate-limiting.md) (login rate limits), [ADR backend-013](013-logging.md) (never log tokens), [ADR backend-010](010-config.md) (key material via config/secrets)

## Context

Web, mobile and service clients authenticate against our APIs. We want stateless request
verification for performance, but also the ability to revoke a session (logout, stolen device,
password change) quickly, list a user's active sessions and devices, and support several identity
providers (password, Google, Apple).

The original ADR used JWTs for both access and refresh tokens and had several flaws:

- refresh did not rotate or revoke the old session, so every refresh created a new session and
  the old refresh token stayed valid for 7 days;
- access and refresh tokens shared the same `jti` (the session ID), so tokens were not individually
  identifiable;
- email, IP address and user agent were embedded in the JWT, which is readable by anyone holding it;
- one shared HMAC secret per token type meant every verifying service could also mint tokens;
- context values used string keys (`"auth_claims"`), errors were plain text instead of the
  envelope, the device ID was derived from device type and IP, and JSON fields were `snake_case`.

## Decision

We use **short-lived signed JWT access tokens** plus **opaque, rotating refresh tokens** bound to a
server-side **session**.

### Access token

- JWT, **15-minute** lifetime, signed with an asymmetric key (`ES256`); the header carries `kid`.
  Only the auth service holds private keys; other services verify with the public keys from the
  auth service's JWKS endpoint (cached, refreshed on unknown `kid`). Keys rotate every 90 days with
  overlap.
- Claims are minimal: `iss`, `aud`, `sub` (user ID), `sid` (session ID), `jti` (unique per token),
  `iat`, `nbf`, `exp`, `roles`, `scope` (space-separated), `amr` (auth method/provider). No email,
  IP, user agent or other PII.
- Verification MUST pin the algorithm (`jwt.WithValidMethods`), and check `iss`, `aud` and `exp`
  with ≤ 30 s leeway.
- **Revocation check:** the middleware also checks that `sid` is not revoked via a Redis set of
  revoked sessions (`<env>:auth:session:<sid>:revoked`, TTL = remaining access-token lifetime).
  Revocation therefore takes effect immediately, at the cost of one Redis lookup per request.
  If Redis is unavailable the check fails open only for read-only routes; write routes fail closed.

### Refresh token and session

- Opaque 256-bit random value, sent once to the client, stored **only as a SHA-256 hash** in the
  `sessions` table with user, device ID, provider, created/last-used timestamps and expiry
  (sliding **30 days** of inactivity, absolute maximum 90 days).
- **Rotation on every use:** `/auth/refresh` exchanges a refresh token for a new access token and a
  new refresh token in one transaction; the old refresh token becomes invalid.
- **Reuse detection:** presenting an already-rotated refresh token revokes the whole session
  (likely theft) and returns `401`.
- Logout revokes the current session; "log out everywhere", password change and admin actions
  revoke all sessions of the user. Revocation marks the session row and writes the Redis revoked
  marker.
- Device ID is a client-generated UUID persisted on the device (or a server-generated ID in a
  long-lived cookie for web), never derived from IP or user agent.

### Transport per platform

- **Web (first-party SPA/SSR):** tokens live in cookies only, never in JS-readable storage.
  Access token: `__Host-access_token`, `Path=/`, `HttpOnly; Secure; SameSite=Lax`. Refresh token:
  `__Secure-refresh_token`, `Path=/auth/refresh`, `HttpOnly; Secure; SameSite=Strict`.
  State-changing requests with cookie auth additionally require a CSRF defense (custom header
  `X-Requested-With` checked server-side plus `SameSite`).
- **Mobile:** tokens are returned in the response body and stored in Keychain / Keystore; requests
  use `Authorization: Bearer <token>`.
- **Service-to-service:** OAuth2 client credentials issue access tokens with `scope`; no refresh
  tokens.

### Responses and errors

Token responses use the envelope (backend-025) with `camelCase` fields:

```json
{
  "data": { "accessToken": "eyJ…", "refreshToken": "rt_…", "tokenType": "Bearer", "expiresIn": 900 },
  "meta": { "requestId": "…", "timestamp": "2026-12-06T10:30:00Z" }
}
```

`refreshToken` is omitted for web clients (cookie only). Missing/invalid token → `401
UNAUTHORIZED`; expired → `401 TOKEN_EXPIRED` (clients refresh and retry once); insufficient role or
scope → `403 FORBIDDEN`. Login and refresh endpoints are rate limited per account and per IP
(backend-004). Tokens and cookies are never logged (backend-013).

### Verification middleware

```go
package auth

import (
	"context"
	"errors"
	"net/http"
	"slices"
	"strings"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

type Claims struct {
	jwt.RegisteredClaims
	SessionID string   `json:"sid"`
	Roles     []string `json:"roles,omitempty"`
	Scope     string   `json:"scope,omitempty"`
	AMR       []string `json:"amr,omitempty"`
}

type claimsKey struct{}

func ClaimsFrom(ctx context.Context) (*Claims, bool) {
	c, ok := ctx.Value(claimsKey{}).(*Claims)
	return c, ok
}

type Verifier struct {
	keys      jwt.Keyfunc // resolves kid via cached JWKS
	issuer    string
	audience  string
	revoked   RevocationChecker // Redis lookup on sid
}

func (v *Verifier) Parse(ctx context.Context, raw string) (*Claims, error) {
	var c Claims
	_, err := jwt.ParseWithClaims(raw, &c, v.keys,
		jwt.WithValidMethods([]string{"ES256"}),
		jwt.WithIssuer(v.issuer),
		jwt.WithAudience(v.audience),
		jwt.WithExpirationRequired(),
		jwt.WithLeeway(30*time.Second),
	)
	if err != nil {
		return nil, err
	}
	if revoked, err := v.revoked.IsRevoked(ctx, c.SessionID); err != nil || revoked {
		return nil, ErrSessionRevoked
	}
	return &c, nil
}

var ErrSessionRevoked = errors.New("auth: session revoked")

func (v *Verifier) Required(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		raw := bearer(r)
		if raw == "" {
			response.Fail(w, r, http.StatusUnauthorized, "UNAUTHORIZED", "Authentication required", nil)
			return
		}
		c, err := v.Parse(r.Context(), raw)
		switch {
		case errors.Is(err, jwt.ErrTokenExpired):
			response.Fail(w, r, http.StatusUnauthorized, "TOKEN_EXPIRED", "Access token expired", nil)
			return
		case err != nil:
			response.Fail(w, r, http.StatusUnauthorized, "UNAUTHORIZED", "Invalid token", nil)
			return
		}
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), claimsKey{}, c)))
	})
}

func bearer(r *http.Request) string {
	if h := r.Header.Get("Authorization"); strings.HasPrefix(h, "Bearer ") {
		return strings.TrimPrefix(h, "Bearer ")
	}
	if c, err := r.Cookie("__Host-access_token"); err == nil {
		return c.Value
	}
	return ""
}

func RequireRole(roles ...string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			c, ok := ClaimsFrom(r.Context())
			if !ok || !slices.ContainsFunc(c.Roles, func(role string) bool { return slices.Contains(roles, role) }) {
				response.Fail(w, r, http.StatusForbidden, "FORBIDDEN", "Insufficient permissions", nil)
				return
			}
			next.ServeHTTP(w, r)
		})
	}
}
```

### Refresh with rotation and reuse detection

```go
func (s *SessionService) Refresh(ctx context.Context, presented string) (TokenPair, error) {
	hash := sha256Hex(presented)
	var pair TokenPair
	err := s.tx.WithinTx(ctx, func(ctx context.Context, repo SessionRepo) error {
		sess, err := repo.FindByRefreshHashForUpdate(ctx, hash)
		if errors.Is(err, ErrNotFound) {
			// Possibly a rotated (stolen) token: revoke the family it belonged to.
			if old, err := repo.FindByPreviousHash(ctx, hash); err == nil {
				return errors.Join(ErrRefreshReuse, s.revoke(ctx, repo, old.ID))
			}
			return ErrInvalidRefresh
		}
		if err != nil {
			return fmt.Errorf("load session: %w", err)
		}
		if sess.Revoked || s.now().After(sess.ExpiresAt) {
			return ErrInvalidRefresh
		}
		newRefresh := randomToken(32)
		if err := repo.Rotate(ctx, sess.ID, hash, sha256Hex(newRefresh), s.now()); err != nil {
			return fmt.Errorf("rotate session: %w", err)
		}
		access, err := s.issuer.Issue(sess.UserID, sess.ID, sess.Roles, sess.Scope)
		if err != nil {
			return fmt.Errorf("issue access token: %w", err)
		}
		pair = TokenPair{AccessToken: access, RefreshToken: newRefresh, TokenType: "Bearer", ExpiresIn: 900}
		return nil
	})
	return pair, err
}
```

### Sessions table (essentials)

```sql
CREATE TABLE sessions (
    id                    uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id               uuid NOT NULL,
    device_id             text NOT NULL,
    provider              text NOT NULL,          -- password, google, apple
    refresh_hash          text NOT NULL UNIQUE,
    previous_refresh_hash text,                   -- for reuse detection
    created_at            timestamptz NOT NULL DEFAULT now(),
    last_used_at          timestamptz NOT NULL DEFAULT now(),
    expires_at            timestamptz NOT NULL,
    revoked_at            timestamptz
);
CREATE INDEX idx_sessions_user ON sessions (user_id) WHERE revoked_at IS NULL;
```

`GET /auth/sessions` lists active sessions (device, provider, last used) for the current user;
`DELETE /auth/sessions/{id}` revokes one.

## Consequences

### Positive

- Request verification is local (signature + one Redis lookup); revocation is immediate.
- Stolen refresh tokens are detected on reuse; database leaks do not expose usable refresh tokens.
- Downstream services can verify but not mint tokens.
- No PII travels in tokens.

### Negative / Trade-offs

- The revocation lookup adds a Redis dependency to every authenticated request.
- Rotation requires clients to store the newest refresh token; concurrent refreshes from one client
  can trip reuse detection (clients serialize refreshes; we allow a 10-second grace window for the
  immediately previous token).
- Key rotation and JWKS caching are operational work owned by the auth service.

## Alternatives Considered

- **Stateful opaque access tokens** (lookup on every request) — simplest revocation, but a central
  dependency on every call. Rejected in favor of JWT + revocation marker.
- **JWT refresh tokens** (original) — cannot be rotated or revoked without server state anyway.
  Rejected.
- **HS256 shared secrets** (original) — any verifier can forge tokens. Rejected.
- **Tokens in `localStorage`** — exposed to XSS. Rejected for web.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
