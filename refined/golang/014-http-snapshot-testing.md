# ADR golang-014: HTTP Snapshot Testing

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR test-001](../test/001-use-test-snapshot.md), [ADR golang-019](019-grpc-integration-testing.md), [ADR golang-039](039-httpreplay.md), [ADR golang-058](058-multi-dump.md)

## Context

Most of our services expose HTTP APIs. Go's `net/http/httptest` lets us exercise handlers
without a running server (`httptest.NewRecorder`) and test clients against a fake server
(`httptest.NewServer`). The pain is in the assertions: large JSON payloads, the question of
which fields to assert, and the same payload asserted in several tests.

For a handler test we care about the transport contract — request parsing (method, URL, query,
headers, body) and the response (status, headers, body) — not the business logic, which is tested
in the use-case layer.

## Decision

Handler and HTTP-client tests use **snapshot testing**: the full request/response exchange is
written to a human-readable `.http` file under `testdata/`, committed, and compared on subsequent
runs. Manual assertions are reserved for values that cannot be snapshotted.

Rules:

- Snapshots are stored as `testdata/<TestName>/<subtest>.http` in the HTTP message format
  (request line, headers, blank line, body; then `###`, then the response), so they can be read
  without the Go structs and replayed with tools such as `httpyac` or the VS Code REST client.
- JSON bodies are pretty-printed with sorted keys so diffs are stable and line-based.
- Snapshots are created on first run and updated only when the test is run with `-update`
  (e.g. `go test ./... -update`); CI never updates snapshots and fails on any diff.
- **Dynamic values** (IDs, timestamps, request IDs, tokens) MUST be either made deterministic
  (injected clock, fixed ID generator) or masked by JSON path/header name (including nested
  objects and arrays, e.g. `$.data[*].createdAt`). Masked fields may still be asserted for type
  or format (e.g. "is RFC 3339").
- Secrets (Authorization headers, cookies) MUST be masked before writing.
- Diffs on failure show added/removed lines and changed values (`go-cmp`/unified diff).
- Business dependencies are faked at the use-case interface; the snapshot covers only the
  transport layer.
- Snapshot files are reviewed in pull requests like code; an unexpected snapshot change is a
  contract change.
- Multiple related dumps in one test (e.g. outbound call plus inbound response) are combined with
  `txtar` per [ADR golang-058](058-multi-dump.md).

### Handler test

```go
var update = flag.Bool("update", false, "update snapshot files")

func TestGetUser(t *testing.T) {
	h := api.Routes(api.Deps{
		Users: fakeUsers{"u1": {ID: "u1", Email: "a@example.com"}},
		Clock: fixedClock(time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)),
	})

	req := httptest.NewRequest(http.MethodGet, "/v1/users/u1", nil)
	req.Header.Set("X-Request-ID", "req-1")
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, req)

	httpdump.Snapshot(t, req, rec.Result(),
		httpdump.Update(*update),
		httpdump.MaskHeaders("Authorization", "Set-Cookie"),
		httpdump.MaskJSON("$.meta.requestId"),
	)
}
```

Resulting `testdata/TestGetUser.http`:

```http
GET /v1/users/u1 HTTP/1.1
X-Request-ID: req-1

###

HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "email": "a@example.com",
    "id": "u1"
  },
  "meta": {
    "requestId": "[MASKED]"
  }
}
```

### Minimal snapshot helper

`httpdump` is a small internal test helper (or an equivalent library) built on
`net/http/httputil`:

```go
func Snapshot(t *testing.T, req *http.Request, resp *http.Response, opts ...Option) {
	t.Helper()
	cfg := newConfig(opts...)

	got := cfg.render(req, resp) // DumpRequest/DumpResponse, mask, pretty-print JSON
	path := filepath.Join("testdata", t.Name()+".http")

	if cfg.update {
		require.NoError(t, os.MkdirAll(filepath.Dir(path), 0o755))
		require.NoError(t, os.WriteFile(path, got, 0o644))
		return
	}
	want, err := os.ReadFile(path)
	if errors.Is(err, fs.ErrNotExist) {
		require.NoError(t, os.MkdirAll(filepath.Dir(path), 0o755))
		require.NoError(t, os.WriteFile(path, got, 0o644)) // first run creates it
		return
	}
	require.NoError(t, err)
	if diff := cmp.Diff(string(want), string(got)); diff != "" {
		t.Fatalf("snapshot mismatch (-want +got):\n%s\nrun with -update to accept", diff)
	}
}
```

### Client test

For HTTP clients, `httptest.NewServer` records the outbound request and returns a canned
response; the request is snapshotted the same way, verifying URL, query parameters, headers and
body produced by the client.

## Consequences

### Positive
- Much less hand-written assertion code; tests are faster to write.
- `.http` files document the API with real data, readable without Go structs, and runnable
  manually.
- Any unintended change to the contract shows up as a reviewable diff.

### Negative / Trade-offs
- Snapshots can be accepted blindly with `-update`; reviewers must read snapshot diffs.
- Dynamic values need masking or deterministic dependencies.
- Not suited to asserting business rules; those stay in use-case tests.

## Alternatives Considered
- **Field-by-field assertions** — precise but verbose and duplicated across tests.
- **Comparing against Go structs** — hides the wire format (field names, casing, nulls).

## References
- [net/http/httptest](https://pkg.go.dev/net/http/httptest)
- [net/http/httputil](https://pkg.go.dev/net/http/httputil)
- [httpyac](https://httpyac.github.io/)
