# ADR backend-031: JSON UI for Internal Tools

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-025](025-json-response.md) (response envelope), [ADR backend-028](028-url-query.md) (filtering and pagination), [ADR backend-034](034-auth-token.md) (authentication), [ADR backend-032](032-nested-router.md) (admin routes)

## Context

Teams need internal screens: inspecting a user's state, browsing jobs, checking configuration,
debugging an order. Building a proper frontend for each is slow and the screens are rarely used
by more than a handful of engineers and support staff. Often the most useful view is simply the
data itself.

The original ADR proposed rendering JSON in a minimal HTML page, which we keep, but the sample code
had serious security problems: table cells and headers were written with `fmt.Sprintf("%v")` into
HTML (stored XSS from any user-controlled field), the search box built a `RegExp` from user input
and assigned it to `innerHTML` (XSS and crashes on invalid patterns), raw `err.Error()` was sent to
the browser, and authentication was only a best-practice bullet. It also used 0-based `page` and
`page_size` parameters that contradicted backend-028, matched `Accept` headers exactly, and listed
gorilla/mux although we use the standard library router.

## Decision

Internal tools default to a **JSON UI**: an authenticated admin endpoint that returns the data as
the standard envelope (backend-025) and, when requested by a browser, wraps the same JSON in a
small read-only HTML viewer. A bespoke frontend is built only when a tool is used daily by
non-engineers or needs complex workflows.

### Rules

1. **Same handler, two representations.** The endpoint returns `application/json` by default and
   HTML when the `Accept` header prefers `text/html` (or `?format=html`). Both carry identical data.
2. **Authentication and authorization are mandatory**: admin routes sit behind the auth middleware
   (backend-034) plus a role check, are not exposed on the public ingress, and every access is
   logged with the actor and `request_id`. HTTPS only.
3. **Safe rendering.** HTML is produced only through `html/template` with the JSON passed as data,
   never by string concatenation. Client-side code uses `textContent`, not `innerHTML`, and search
   is plain substring matching. A strict `Content-Security-Policy` is set
   (`default-src 'none'; style-src 'self'; script-src 'self'`).
4. **Data minimization.** Secrets and credentials are never shown; PII is masked unless the role
   requires it. Views are read-only; mutations use explicit `POST` actions with confirmation and
   audit, not inline editing.
5. **Listing conventions** follow backend-028 (`limit`, `cursor`, or 1-based `page` for small
   admin lists; `camelCase` filter names).
6. **Errors** use the envelope with generic messages; details go to logs.

### Implementation

```go
package jsonui

import (
	"embed"
	"encoding/json"
	"html/template"
	"net/http"
	"strings"
)

//go:embed viewer.html viewer.js viewer.css
var assets embed.FS

var viewer = template.Must(template.ParseFS(assets, "viewer.html"))

// Render writes data as the standard envelope (JSON) or as the HTML viewer.
func Render(w http.ResponseWriter, r *http.Request, title string, data any) {
	if !wantsHTML(r) {
		response.OK(w, r, http.StatusOK, data) // ADR backend-025
		return
	}
	pretty, err := json.MarshalIndent(data, "", "  ")
	if err != nil {
		response.Fail(w, r, http.StatusInternalServerError, "INTERNAL_ERROR", "An internal error occurred", nil)
		return
	}
	w.Header().Set("Content-Type", "text/html; charset=utf-8")
	w.Header().Set("Content-Security-Policy",
		"default-src 'none'; style-src 'self'; script-src 'self'; connect-src 'self'")
	w.Header().Set("X-Content-Type-Options", "nosniff")
	// html/template escapes the JSON string; it is shown inside <pre>.
	_ = viewer.Execute(w, struct {
		Title string
		JSON  string
	}{title, string(pretty)})
}

func wantsHTML(r *http.Request) bool {
	if r.URL.Query().Get("format") == "html" {
		return true
	}
	accept := r.Header.Get("Accept")
	return strings.Contains(accept, "text/html") && !strings.HasPrefix(accept, "application/json")
}

// Assets serves the static viewer files.
func Assets() http.Handler { return http.FileServerFS(assets) }
```

`viewer.html` (excerpt):

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>{{.Title}}</title>
  <link rel="stylesheet" href="/admin/assets/viewer.css">
  <script src="/admin/assets/viewer.js" defer></script>
</head>
<body>
  <h1>{{.Title}}</h1>
  <input id="search" type="search" placeholder="Filter lines…">
  <button id="copy">Copy JSON</button>
  <pre id="json">{{.JSON}}</pre>
</body>
</html>
```

`viewer.js` filters lines by substring using `textContent` only:

```js
const pre = document.getElementById('json');
const original = pre.textContent;
document.getElementById('search').addEventListener('input', (e) => {
  const q = e.target.value.toLowerCase();
  pre.textContent = q
    ? original.split('\n').filter((l) => l.toLowerCase().includes(q)).join('\n')
    : original;
});
document.getElementById('copy').addEventListener('click', () =>
  navigator.clipboard.writeText(original));
```

Wiring an admin view (router helper from backend-032):

```go
admin := root.Group("/admin", auth.Required, auth.RequireRole("support"), audit.Log)
admin.Handle("GET", "/assets/", http.StripPrefix("/admin/assets/", jsonui.Assets()))
admin.HandleFunc("GET", "/users/{id}", func(w http.ResponseWriter, r *http.Request) {
	view, err := support.UserView(r.Context(), r.PathValue("id")) // masked PII
	if err != nil {
		response.Fail(w, r, http.StatusNotFound, "NOT_FOUND", "User not found", nil)
		return
	}
	jsonui.Render(w, r, "User "+r.PathValue("id"), view)
})
```

Tabular views, if needed, are rendered with `html/template` `range` loops over typed rows (every
cell auto-escaped), never via reflection-built HTML strings.

## Consequences

### Positive

- Internal tools ship in minutes; the JSON endpoint doubles as an API for scripts.
- Raw data visibility helps debugging.
- A single hardened viewer replaces many ad-hoc admin pages.

### Negative / Trade-offs

- Not suitable for non-technical users or complex workflows; those get a real frontend.
- Limited interactivity by design (read-only, simple filtering).

## Alternatives Considered

- **Bespoke admin frontends per tool** — best UX, highest cost. Used only when justified.
- **Admin frameworks / low-code tools with direct database access** — fast, but bypass our
  business rules and audit. Rejected for write access; acceptable for read-only replicas with
  separate access control.
- **Browser JSON extensions only** — no auth story, no masking, no audit. Rejected.
