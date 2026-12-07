# ADR golang-073: Generic HTTP Handler via Request Decoder and Response Writer Interfaces

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-077](077-clean-handler.md) (handler shape, owner), [ADR golang-034](034-handler-interface.md), [ADR golang-074](074-generic-registry.md), [ADR backend-025](../backend/025-json-response.md)

## Context

We wanted one generic handler such as `Handle[Req, Res](fn)` that serves JSON, forms, HTML
(htmx) and other encodings. Go generics have limits here:

- Methods cannot have their own type parameters.
- A generic type can't be stored in a non-generic router without erasing it to
  `http.Handler`.
- Type parameters don't help pick an encoding at runtime from `Content-Type`/`Accept`.

The original stub concluded that, given these limits, we should build the generic part on
reader and writer **interfaces** instead of piling on type parameters.

## Decision

Generics are used only at the **edge** that binds the business function's types
(`func(ctx, Req) (Res, error)`). Decoding and encoding go through two small interfaces,
`Decoder` and `Encoder`. The concrete implementation is chosen at runtime by content type.

```go
type Decoder interface {
	Decode(r *http.Request, dst any) error
}

type Encoder interface {
	Encode(w http.ResponseWriter, r *http.Request, status int, body any) error
	EncodeError(w http.ResponseWriter, r *http.Request, err error)
}

func Handle[Req, Res any](dec Decoder, enc Encoder, fn func(context.Context, Req) (Res, error)) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		var req Req
		if err := dec.Decode(r, &req); err != nil {
			enc.EncodeError(w, r, err)
			return
		}
		res, err := fn(r.Context(), req)
		if err != nil {
			enc.EncodeError(w, r, err)
			return
		}
		_ = enc.Encode(w, r, http.StatusOK, res)
	})
}
```

Rules:

- The business function MUST NOT see `http.Request`/`ResponseWriter`. It receives a decoded
  `Req` and returns `Res, error`.
- `Decoder` implementations handle JSON, form and path/query binding, and run `Valid()` when
  `Req` implements it (ADR golang-066). `Encoder` implementations write the standard envelope
  for JSON (ADR backend-025), or render templates for HTML.
- `EncodeError` maps domain errors to status codes with `errors.Is/As`. This is the only place
  where that mapping happens (ADR golang-018).
- A content-negotiating `Encoder`/`Decoder` MAY dispatch on `Content-Type`/`Accept` to the
  concrete implementations.
- Handlers that don't fit (streaming, file upload, SSE) implement `http.Handler` directly.

## Consequences

### Positive
- One handler adapter covers all encodings. Business functions stay transport-agnostic and
  are unit-testable without HTTP.
- New formats are added by implementing an interface, without changing handler code.

### Negative / Trade-offs
- `Decode(dst any)` loses compile-time checking inside decoders. Decoders rely on
  reflection-based libraries (`encoding/json`, form decoders).
- The status code for success is fixed per adapter. Use a `Created` wrapper or a response type
  that carries a status for non-200 responses.

## Alternatives Considered
- **Fully generic encoder/decoder types (`Decoder[T]`):** they multiply type parameters through
  routers and middleware, and still need runtime dispatch on content type.
- **Hand-written decoding in every handler:** duplicated, and inconsistent error handling.
