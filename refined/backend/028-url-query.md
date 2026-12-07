# ADR backend-028: URL Query Parameters for Filtering, Sorting and Pagination

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Related: [ADR backend-025](025-json-response.md) (pagination envelope), [ADR backend-001](001-use-camel-case-for-rest-response.md) (field casing), [ADR backend-021](021-validator.md) (validation), [ADR backend-032](032-nested-router.md) (routing)

## Context

Collection endpoints need filtering, sorting and pagination. Without a convention every endpoint
invents its own parameters, clients cannot reuse code, and hand-built SQL from query strings is a
classic injection vector.

The original ADR proposed suffix operators (`price_gte=100`) but its implementation interpolated
client-supplied field names straight into `WHERE` and `ORDER BY` clauses, relied on a blacklist of
"dangerous" substrings (`'`, `--`, `union select`) for protection, used `?` placeholders against
Postgres, offered a `_regex` operator (ReDoS risk), defaulted to page/offset pagination with
`snake_case` response fields (`total_pages`, `has_next`) — contradicting the cursor-first,
`camelCase` envelope of backend-025 — and was written against Gin.

## Decision

Collection endpoints accept a fixed grammar of query parameters. Every filterable and sortable
field is declared per endpoint in an **allow-list** that maps the public (`camelCase`) name to a
SQL column and type. Values are always bound as parameters; identifiers come only from the
allow-list.

### Grammar

| Purpose | Syntax | Example |
|---|---|---|
| Equality | `<field>=<value>` | `status=active` |
| Comparison | `<field>_<op>=<value>`, `op` ∈ `ne, gt, gte, lt, lte` | `price_gte=100&price_lt=500` |
| Set membership | `<field>_in=<a,b,c>`, `<field>_nin=…` | `category_in=books,games` |
| Text | `<field>_contains=`, `<field>_startsWith=` (case-insensitive) | `name_contains=phone` |
| Sorting | `sort=<field>[,<field>…]`, prefix `-` for descending | `sort=-createdAt,name` |
| Cursor pagination (default) | `limit=<n>&cursor=<opaque>` | `limit=50&cursor=eyJpZCI6…` |
| Offset pagination (admin only) | `limit=<n>&page=<n>` (1-based) | `page=2&limit=20` |

Rules:

1. **Field names** in parameters are the same `camelCase` names used in JSON responses
   (`createdAt_gte`, not `created_at_gte`). Dates are RFC 3339 or `YYYY-MM-DD`.
2. **Allow-list only.** Unknown parameters, fields or operators not allowed for a field return
   `400 VALIDATION_FAILED` with the offending parameter in `details.validationErrors`
   (backend-021, backend-025). They are never silently ignored.
3. **No injection surface.** Column names and sort directions are taken from the allow-list;
   values are bound (`$1, $2, …`). There is no string blacklist; it is neither needed nor sufficient.
4. **Limits.** `limit` defaults to 20, maximum 100. `_in` lists accept at most 100 values. Text
   operators require a minimum length of 2 and are only allowed on indexed columns.
5. **No regex operator** and no free-form `or` expressions. Endpoints that need complex search use
   a dedicated search endpoint/engine.
6. **Sorting** always appends the primary key as a final tiebreaker so ordering and cursors are
   stable. Default sort is declared per endpoint.
7. **Cursor pagination** encodes the sort-key values of the last returned row (keyset pagination),
   base64url-encoded JSON, opaque to clients. A cursor is only valid with the same filters and sort;
   a mismatch returns `400`. Responses use `pagination.nextCursor` / `hasNextPage` (backend-025).
8. **Offset pagination** is permitted only for bounded admin/back-office lists. It may return
   `pagination.totalCount`.
9. Repeated parameters (`?status=a&status=b`) are rejected; use `_in`.

### Implementation sketch

```go
package listquery

type FieldType int

const (
	String FieldType = iota
	Number
	Time
)

type Field struct {
	Column   string
	Type     FieldType
	Ops      []string // allowed: "eq","ne","gt","gte","lt","lte","in","nin","contains","startsWith"
	Sortable bool
}

type Spec struct {
	Fields      map[string]Field // public name -> definition
	DefaultSort []SortKey
	PK          string // tiebreaker column, e.g. "id"
}

type SortKey struct {
	Column string
	Desc   bool
}

type Query struct {
	Where  []string
	Args   []any
	Order  []SortKey
	Limit  int
	Cursor string
}

var reserved = map[string]bool{"sort": true, "limit": true, "cursor": true, "page": true}

func Parse(spec Spec, values url.Values) (Query, validate.Errors) {
	var (
		q    = Query{Limit: 20}
		errs validate.Errors
	)
	for key, vals := range values {
		if reserved[key] {
			continue
		}
		if len(vals) != 1 {
			errs.Add(key, "must be given once")
			continue
		}
		name, op := splitOp(key) // "price_gte" -> ("price", "gte"); "status" -> ("status", "eq")
		f, ok := spec.Fields[name]
		if !ok || !slices.Contains(f.Ops, op) {
			errs.Add(key, "unsupported filter")
			continue
		}
		cond, args, err := condition(f, op, vals[0], len(q.Args)+1)
		if err != nil {
			errs.Add(key, err.Error())
			continue
		}
		q.Where, q.Args = append(q.Where, cond), append(q.Args, args...)
	}
	q.Order = parseSort(spec, values.Get("sort"), &errs)
	q.Limit = parseLimit(values.Get("limit"), &errs)
	q.Cursor = values.Get("cursor")
	return q, errs
}

// condition builds SQL using only the allow-listed column and positional placeholders.
func condition(f Field, op, raw string, n int) (string, []any, error) {
	v, err := convert(f.Type, raw) // typed parse: number, time, string
	if err != nil {
		return "", nil, err
	}
	ph := fmt.Sprintf("$%d", n)
	switch op {
	case "eq":
		return f.Column + " = " + ph, []any{v}, nil
	case "ne":
		return f.Column + " <> " + ph, []any{v}, nil
	case "gt", "gte", "lt", "lte":
		return f.Column + " " + map[string]string{"gt": ">", "gte": ">=", "lt": "<", "lte": "<="}[op] + " " + ph, []any{v}, nil
	case "in", "nin":
		items := strings.Split(raw, ",")
		if len(items) > 100 {
			return "", nil, errors.New("at most 100 values")
		}
		not := map[string]string{"in": "", "nin": "NOT "}[op]
		return f.Column + " " + not + "IN (SELECT unnest(" + ph + "::text[]))", []any{items}, nil
	case "contains":
		return f.Column + " ILIKE '%' || " + ph + " || '%'", []any{escapeLike(raw)}, nil
	case "startsWith":
		return f.Column + " ILIKE " + ph + " || '%'", []any{escapeLike(raw)}, nil
	}
	return "", nil, fmt.Errorf("unsupported operator %q", op)
}
```

Endpoint declaration and handler:

```go
var productSpec = listquery.Spec{
	Fields: map[string]listquery.Field{
		"name":      {Column: "name", Type: listquery.String, Ops: []string{"eq", "contains", "startsWith"}, Sortable: true},
		"price":     {Column: "price_cents", Type: listquery.Number, Ops: []string{"eq", "gt", "gte", "lt", "lte"}, Sortable: true},
		"category":  {Column: "category", Type: listquery.String, Ops: []string{"eq", "in", "nin"}},
		"createdAt": {Column: "created_at", Type: listquery.Time, Ops: []string{"gte", "lt"}, Sortable: true},
	},
	DefaultSort: []listquery.SortKey{{Column: "created_at", Desc: true}},
	PK:          "id",
}

func (h *ProductHandler) List(w http.ResponseWriter, r *http.Request) {
	q, errs := listquery.Parse(productSpec, r.URL.Query())
	if !errs.Empty() {
		response.ValidationFailed(w, r, errs)
		return
	}
	page, err := h.products.List(r.Context(), q)
	if err != nil {
		slog.ErrorContext(r.Context(), "list products", "error", err)
		response.Fail(w, r, http.StatusInternalServerError, "INTERNAL_ERROR", "An internal error occurred", nil)
		return
	}
	response.List(w, r, page.Items, response.Pagination{
		NextCursor: page.NextCursor, HasNextPage: page.NextCursor != "",
	})
}
```

Example requests:

```
GET /products?category_in=books,games&price_gte=1000&sort=-createdAt&limit=50
GET /products?name_contains=phone&cursor=eyJjcmVhdGVkQXQiOiIyMDI2LTAxLTE1VDEwOjMwOjAwWiIsImlkIjo0Mn0
GET /admin/users?status=suspended&page=3&limit=20
```

## Consequences

### Positive

- One grammar across all collection endpoints; shared client helpers.
- Injection is impossible by construction (allow-listed identifiers, bound values).
- Keyset pagination is fast on deep pages and stable under concurrent inserts.
- Explicit errors for unsupported filters prevent clients from silently getting unfiltered data.

### Negative / Trade-offs

- Each endpoint must declare its spec (a few lines, but deliberate).
- No arbitrary boolean logic; complex search needs a separate endpoint.
- Cursor pagination cannot jump to page N.

## Alternatives Considered

- **Bracket syntax** (`price[gte]=100`) — equally expressive, but needs custom parsing on every
  client and is awkward in some HTTP tooling. Rejected in favor of the existing suffix style.
- **OData / RSQL filter expressions** — powerful but large attack and cost surface. Rejected.
- **GraphQL for flexible querying** — a different API style; out of scope here.
- **String blacklists against injection** (original) — bypassable and unnecessary. Rejected.
