# ADR golang-088: Working With Forms

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Merges golang-094 (forms and clean architecture notes). Related: [ADR golang-066](066-validation-errors.md), [ADR golang-038](038-use-strict-layering.md), [ADR golang-040](040-mapper-layer.md), [ADR golang-010](010-domain-layer.md)

## Context

Server-rendered apps that use htmx render forms in many places, not only on a dedicated page:
inline edit rows in a list, delete buttons, modals. After a submit, the server often has to
re-render the *same* form with the submitted values, a new action URL, or validation errors.
Without a convention, handlers, templates and business logic get tangled.

The two original notes covered:

- **golang-088:** keep HTML in template files rather than embedding it in Go code, define a
  CRUD lifecycle for forms, and use a generic base form `Form[T]` that holds `Data T` rather
  than being embedded (embedding can cause field conflicts).
- **golang-094:** where forms sit in a clean architecture: `CreateUserForm`; services may
  populate form data; business logic belongs to entities (or to a service when several
  entities are involved); use cases chain domain logic; repositories don't define their own
  types but implement what the domain needs; updates may be commands instead of load–modify;
  polymorphism (e.g. RAG indexing of different source types) via interfaces instead of
  switches.

## Decision

Forms are **presentation types** parsed and rendered in the handler layer. They are built on
a generic `Form[T]`, and their HTML lives in template files. A parsed and validated form is
mapped to a **use-case command**. Business rules live in entities and services, never in
forms or repositories.

### Templates
- HTML MUST live in template files (`html/template`, loaded from disk in development for hot
  reload and embedded with `embed.FS` in release builds). We don't build HTML strings in Go
  code.
- Each form has one partial template. It is used both for the full-page render and for htmx
  swaps.

### Base form
```go
type Form[T any] struct {
	Title  string
	Method string            // "post", "put", "delete"
	Action string            // target URL, may contain the entity ID
	Data   T                 // field values, held (not embedded) to avoid name clashes
	Errors map[string]string // field path → message (ADR golang-066), "" key for form-level
}
```

### Lifecycle per entity
- **New:** `NewUserForm()` returns an empty form with its action URL (and a reference ID if the
  client must generate one).
- **Parse:** `ParseUserForm(r)` decodes `r.PostForm` into `UserFormData`, validates it, and
  fills `Errors`. On errors the handler re-renders the partial with status `422`.
- **Edit:** `EditUserForm(u domain.User)` populates `Data` from the entity, server-side
  (ADR golang-040 mapping).
- **Delete:** usually just a URL and method on a button (`hx-delete`). No form type is needed.

### Layering (from golang-094)
- Forms (e.g. `CreateUserForm`) belong to the handler/presentation layer. After validation,
  they map to a use-case **command** (`usecase.CreateUser`). Use cases never receive forms.
- Data a form needs for rendering (select options, defaults) comes from a query service. It
  is not loaded inside the template.
- Business rules belong to **entities**. Rules spanning several entities belong to a **domain
  service**. A **use case** orchestrates entities, services and repositories for one action.
- Repositories implement interfaces declared by the domain/use case and work with domain
  types. They MUST NOT export their own model types for other layers to import
  (ADR golang-038).
- Updates SHOULD be expressed as commands (`UPDATE … WHERE id = $1`). Load–modify–save is used
  only when an entity invariant has to be checked against the current state.
- Variant behavior uses **interfaces**, not type switches spread through the code:

```go
type Source interface {
	Validate() error
	Load(ctx context.Context) ([]byte, error) // remote: download, local: read file
	Clean(data []byte) []byte
	Chunk(data []byte) []Chunk
}

func (uc *IndexSource) Do(ctx context.Context, src Source) error {
	if err := src.Validate(); err != nil {
		return err
	}
	data, err := src.Load(ctx)
	if err != nil {
		return fmt.Errorf("loading source: %w", err)
	}
	chunks := src.Chunk(src.Clean(data))
	embedded, err := uc.Embedder.Embed(ctx, chunks)
	if err != nil {
		return fmt.Errorf("embedding: %w", err)
	}
	return uc.Chunks.Save(ctx, embedded)
}
```

## Consequences

### Positive
- One way to render, re-render and validate forms anywhere on a page.
- Business logic stays testable without HTTP or templates.
- Template files keep editor support and hot reload.

### Negative / Trade-offs
- There are more types per feature: form data, command and entity, plus mappings between them.
- Field paths in `Errors` must match the template input names.

## Alternatives Considered
- **HTML embedded in Go code (templ strings, builders):** mixes concerns and loses template
  tooling.
- **Embedding `Form` into each form struct:** field name collisions (e.g. `Title`).
- **Passing forms straight into use cases:** couples business logic to presentation.
