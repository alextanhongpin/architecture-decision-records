# ADR golang-077: Clean HTTP Handlers

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-073](073-generic-handler.md), [ADR golang-034](034-handler-interface.md), [ADR golang-018](018-errors-management.md), [ADR backend-025](../backend/025-json-response.md)

## Context

HTTP handlers tend to repeat the same steps: decode, validate, call the use case, encode, and
map errors. The original note was only code. It explored two patterns:

1. A handler that embeds an encoder/decoder (`endec`) and has `ServeHTTP` call
   `h.Error(w, r, h.do(w, r))`.
2. A generic `HandlerFunc[In, Out]` and an embeddable `BaseHandler[T]` (a base-controller
   pattern).

The snippets didn't compile: they used undefined `r`/`req` variables and a `ServeHTTP` without
parameters. The note concluded that the error-returning variant was "a bit redundant" and
that error details should be hidden. It also concluded that **both** forms should be
supported: implement a function, or embed and override `ServeHTTP`.

## Decision

Handlers are written as **typed functions** `func(ctx, Req) (Res, error)`, adapted to
`http.Handler` by the generic adapter from ADR golang-073. For the few handlers that need
direct HTTP access, the same `Decoder`/`Encoder` helpers are embedded in a struct that
implements `ServeHTTP` itself. Errors are mapped centrally. Internal details are never exposed.

Rules:

- **Default form:** a use-case function wrapped with `Handle(dec, enc, fn)`. The function has
  no HTTP types in its signature.
- **Custom form:** a struct that embeds the shared `Codec` (Decoder + Encoder) and implements
  `ServeHTTP`, for streaming, uploads, redirects or custom status codes. It still uses
  `Decode`, `Encode` and `EncodeError` from the codec.
- Request types MAY implement `Valid() error`. The decoder calls it after decoding
  (ADR golang-066).
- `EncodeError` is the only place where errors become HTTP status codes, using `errors.Is/As`
  on domain errors (ADR golang-018). Unknown errors become `500 INTERNAL_ERROR` with a generic
  message. The cause is logged once with `request_id`, and never echoed to the client.
- Responses use the standard envelope (ADR backend-025).

```go
type Codec struct {
	Decoder
	Encoder
}

// Default: typed function + adapter.
mux.Handle("POST /users", Handle(codec, codec, users.Register))

// Custom: embed the codec and own ServeHTTP.
type ExportHandler struct {
	Codec
	Exports interface {
		Stream(ctx context.Context, req ExportRequest, w io.Writer) error
	}
}

func (h *ExportHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	var req ExportRequest
	if err := h.Decode(r, &req); err != nil {
		h.EncodeError(w, r, err)
		return
	}
	w.Header().Set("Content-Type", "text/csv")
	if err := h.Exports.Stream(r.Context(), req, w); err != nil {
		slog.ErrorContext(r.Context(), "export failed", "error", err) // headers already sent
	}
}
```

## Consequences

### Positive
- Most handlers are one line of wiring around a pure, testable function.
- Error mapping and encoding are consistent across all endpoints.
- There is an escape hatch for HTTP-specific cases without abandoning the shared helpers.

### Negative / Trade-offs
- There are two handler forms to know. The rule is: use the function form unless HTTP access is
  required.
- Once a streaming handler has started writing, it can't change the status code on error.

## Alternatives Considered
- **Base controller with inheritance-style overrides only:** couples handlers to a base type
  and hides control flow.
- **Error-returning `do(w, r) error` methods:** still expose HTTP types to business code.
