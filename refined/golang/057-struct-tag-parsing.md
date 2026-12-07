# ADR golang-057: Struct Tag Parsing

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-010](../backend/010-config.md), [ADR backend-021](../backend/021-validator.md), [ADR golang-066](066-validation-errors.md)

## Context

Struct tags attach metadata to fields (`json`, `db`, `validate`, `env`, plus our own). Hand-written tag
parsing is a recurring source of bugs: ignoring malformed tags, splitting incorrectly on commas,
re-running reflection on every call, unclear errors.

The original ADR proposed an in-house framework covering JSON names, `db` columns, validation rules
and environment-based config loading. Reviewing it showed why we should not own that much:
the `default` tag it relied on was never parsed (only `config, env, flag, doc` were read), the config
package called an unexported helper from another package, `json:"-"` was not handled, the validation
rule splitter disagreed with the parameter splitter on commas, and it duplicated what
`go-playground/validator` (already used by [ADR backend-010](../backend/010-config.md)) and the
standard library do.

## Decision

**Use established libraries for standard tags, and write custom tag parsing only for our own
metadata, following the standard library's conventions, with caching and explicit errors.**

Rules:

1. Standard tags are handled by their owners: `encoding/json` for `json`, the database library for
   `db`, `go-playground/validator/v10` for `validate`
   ([ADR backend-010](../backend/010-config.md), [ADR backend-021](../backend/021-validator.md)),
   and the config loader defined in backend-010 for `env`/`default`. We do not re-implement them.
2. Custom tags MUST follow the `encoding/json` format: `name,opt1,opt2`; `-` means "skip this field";
   empty name means "use the default derived from the field name".
3. Read tags with `reflect.StructTag.Lookup` (distinguishes "absent" from "empty"), never by parsing
   the raw tag string.
4. Parse once per type: cache the parsed field metadata in a `sync.Map` keyed by `reflect.Type`
   (and tag key).
5. Malformed tags MUST produce an error naming the struct, field and tag (fail at startup or in a
   test), never be silently ignored.
6. Skip unexported fields; handle embedded structs explicitly (document whether they are flattened).
7. Every custom tag has a table-driven test covering absent, empty, `-`, options and malformed
   values, and a test that runs the parser over all registered types at startup.

```go
package tags

type Field struct {
    Index   []int
    Name    string
    Options map[string]bool
}

type cacheKey struct {
    t   reflect.Type
    key string
}

var cache sync.Map // cacheKey -> []Field

// Parse returns the fields of struct type t that carry tag key, using json-style syntax.
func Parse(t reflect.Type, key string) ([]Field, error) {
    if t.Kind() == reflect.Pointer {
        t = t.Elem()
    }
    if t.Kind() != reflect.Struct {
        return nil, fmt.Errorf("tags: %s is not a struct", t)
    }
    ck := cacheKey{t, key}
    if v, ok := cache.Load(ck); ok {
        return v.([]Field), nil
    }

    var fields []Field
    for i := range t.NumField() {
        sf := t.Field(i)
        if !sf.IsExported() {
            continue
        }
        raw, ok := sf.Tag.Lookup(key)
        if !ok || raw == "-" {
            continue
        }
        name, opts, _ := strings.Cut(raw, ",")
        if strings.ContainsAny(name, " \t") {
            return nil, fmt.Errorf("tags: %s.%s: invalid %s tag %q", t.Name(), sf.Name, key, raw)
        }
        if name == "" {
            name = sf.Name
        }
        f := Field{Index: sf.Index, Name: name, Options: map[string]bool{}}
        for _, o := range strings.Split(opts, ",") {
            if o = strings.TrimSpace(o); o != "" {
                f.Options[o] = true
            }
        }
        fields = append(fields, f)
    }
    cache.Store(ck, fields)
    return fields, nil
}
```

## Consequences

### Positive

- Far less in-house reflection code; standard behavior for standard tags.
- Custom tags look and behave like `json` tags, so they are familiar.
- Malformed tags fail loudly and early; reflection cost is paid once per type.

### Negative / Trade-offs

- Dependency on third-party libraries for validation and config.
- Library tag dialects differ slightly (validator uses `,` between rules and `|` for alternatives);
  developers must know each library's syntax.
- Reflection remains slower than generated code for very hot paths.

## Alternatives Considered

- **In-house framework for all tags (original proposal):** rejected for the bugs and duplication
  described above.
- **Code generation instead of reflection:** viable for hot paths; not the default.

## References

- [`reflect.StructTag`](https://pkg.go.dev/reflect#StructTag)
- [go-playground/validator](https://github.com/go-playground/validator)
