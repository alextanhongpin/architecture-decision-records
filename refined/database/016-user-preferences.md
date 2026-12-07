# ADR database-016: User Preferences Storage

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-001](../backend/001-use-camel-case-for-rest-response.md), [ADR backend-025](../backend/025-json-response.md), [ADR backend-035](../backend/035-redis-naming.md), [ADR database-012](012-redis-convention.md), [ADR database-014](014-version.md)

## Context

Users need control over personalization: theme, language, timezone, notification channels and
frequencies, privacy switches, and behavioral flags such as "tutorial completed" or "don't show
this popup again". The kinds of preferences behave differently:

| Category | Examples | Access pattern |
|---|---|---|
| `ui` | theme, language, timezone, compact layout | Read on almost every request, rarely written |
| `notifications` | email/push enabled, email frequency per topic | Read by senders, written occasionally |
| `privacy` | profile public, data sharing | Read on access checks, rarely written |
| `behavioral` | tutorial completed, popup dismissed | Write-once flags, occasional reads |

Requirements: fast reads for hot settings, new preferences without schema migrations, typed
values with validation, sensible defaults for missing values, and a change history for support
and compliance.

The original draft had several inconsistencies. The core-preference list used `ui.theme`, but
the seeded default was a boolean `ui.dark_theme`. The JSONB update stored values as JSON
*strings* (`jsonb_build_object($2, $3)` with text `$3`). The `UNIQUE (user_id, category, key,
is_active)` constraint allowed only one inactive row. Responses used `snake_case` without the
standard envelope. The Redis key `user_preferences:<id>` ignored the naming convention. The
handler trusted `X-Forwarded-For` blindly and read the user ID from an untyped context key.
This version resolves them.

## Decision

We use a **hybrid model**: a small, fixed set of **core preferences** lives in a
`users.preferences` JSONB column. All other preferences live in a **`user_preferences`
key/value table** with JSONB values. Both are validated against a **defaults registry** and
cached as one document per user in **Redis**. Every change is appended to a
**`user_preference_history`** table in the same transaction.

### Rules

- **Keys**
  - A preference is identified by `<category>.<key>`, for example `ui.theme` or
    `behavioral.welcomePopupDismissed`.
  - Categories are lowercase. Keys are `lowerCamelCase`, so the same identifiers appear unchanged in
    storage and in REST responses ([ADR backend-001](../backend/001-use-camel-case-for-rest-response.md)).
- **Core set**
  - The core set is fixed in code: `ui.theme`, `ui.language`, `ui.timezone`, `ui.compactLayout`,
    `behavioral.tutorialCompleted`, `behavioral.welcomePopupDismissed`.
  - Adding a key to the core set is a code change reviewed like a schema change, because the key
    is then read on every request.
- **Defaults**
  - Every preference MUST have a row in `preference_defaults` with its data type, default value
    and optional JSON Schema.
  - Writes for unknown keys MUST be rejected with `PREFERENCE_UNKNOWN` (`422`). Values that fail
    validation are rejected with `PREFERENCE_INVALID`.
- **Missing vs. set**
  - A missing row means "use the default". Resetting a preference deletes the row (or removes
    the JSONB key). We never keep `is_active` flags.
- **Writes**
  - A write MUST update the value, insert a history row and bump `preferences_updated_at` in one
    transaction.
  - The Redis entry is deleted *after* commit. Deleting it on write keeps the logic simple, and
    the next read repopulates the cache.
- **Cache**
  - Key `<env>:<service>:user_prefs:<user_id>`, TTL 1 hour, value = the fully resolved document
    with defaults applied.
  - A Redis failure falls back to the database and is not an error for the caller.
- **History and privacy**
  - History rows MAY include IP address and user agent for security investigations.
  - These are personal data: history is retained for 13 months, and rows are deleted with the
    user account.
- **Trust boundaries**
  - The user ID comes from the authenticated principal in the request context (typed context
    key).
  - The client IP comes from the edge middleware that strips untrusted `X-Forwarded-For`
    hops, never from raw headers in the handler.

### Schema

```sql
ALTER TABLE users
    ADD COLUMN preferences            JSONB NOT NULL DEFAULT '{}',
    ADD COLUMN preferences_updated_at TIMESTAMPTZ NOT NULL DEFAULT now();
-- No GIN index by default: core preferences are read by primary key.
-- Add expression indexes only for a proven query, e.g. (preferences->>'language').

CREATE TABLE preference_defaults (
    category       TEXT NOT NULL,
    key            TEXT NOT NULL,
    data_type      TEXT NOT NULL CHECK (data_type IN ('boolean', 'string', 'number', 'object')),
    default_value  JSONB NOT NULL,
    json_schema    JSONB,               -- optional extra validation
    description    TEXT NOT NULL,
    PRIMARY KEY (category, key)
);

CREATE TABLE user_preferences (
    user_id     BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category    TEXT NOT NULL,
    key         TEXT NOT NULL,
    value       JSONB NOT NULL,
    source      TEXT NOT NULL DEFAULT 'user' CHECK (source IN ('user', 'admin', 'system', 'import')),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, category, key),
    FOREIGN KEY (category, key) REFERENCES preference_defaults (category, key)
);

CREATE TABLE user_preference_history (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id      BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category     TEXT NOT NULL,
    key          TEXT NOT NULL,
    old_value    JSONB,                 -- NULL = was default
    new_value    JSONB,                 -- NULL = reset to default
    source       TEXT NOT NULL,
    changed_by   BIGINT,                -- admin user id when source = 'admin'
    ip_address   INET,
    user_agent   TEXT,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_user_preference_history_user ON user_preference_history (user_id, created_at DESC);

INSERT INTO preference_defaults (category, key, data_type, default_value, description) VALUES
 ('ui',            'theme',                   'string',  '"light"', 'UI theme: light | dark | system'),
 ('ui',            'language',                'string',  '"en"',    'UI language (BCP 47)'),
 ('ui',            'timezone',                'string',  '"UTC"',   'IANA timezone'),
 ('ui',            'compactLayout',           'boolean', 'false',   'Use compact layout'),
 ('ui',            'dashboardLayout',         'object',  '{"widgets": ["recent", "stats", "activity"], "columns": 2}', 'Dashboard layout'),
 ('notifications', 'emailEnabled',            'boolean', 'true',    'Email notifications'),
 ('notifications', 'pushEnabled',             'boolean', 'true',    'Push notifications'),
 ('notifications', 'emailFrequency',          'object',  '{"newsletters": "weekly", "updates": "daily", "marketing": "never"}', 'Email frequency per topic'),
 ('privacy',       'profilePublic',           'boolean', 'false',   'Profile publicly visible'),
 ('behavioral',    'tutorialCompleted',       'boolean', 'false',   'Tutorial completed'),
 ('behavioral',    'welcomePopupDismissed',   'boolean', 'false',   'Welcome popup dismissed');
```

Core preferences are stored in `users.preferences` as `{"ui": {"theme": "dark"}, "behavioral":
{...}}`. They still need their `preference_defaults` row for type and default, but they have no
`user_preferences` row.

### Service (essential code)

```go
package preferences

var coreKeys = map[string]bool{
	"ui.theme": true, "ui.language": true, "ui.timezone": true, "ui.compactLayout": true,
	"behavioral.tutorialCompleted": true, "behavioral.welcomePopupDismissed": true,
}

var (
	ErrUnknownPreference = errors.New("unknown preference")
	ErrInvalidPreference = errors.New("invalid preference value")
)

type Change struct {
	Category, Key string
	Value         json.RawMessage // nil = reset to default
	Source        string
	IP, UserAgent string
}

func (s *Service) Set(ctx context.Context, userID int64, c Change) error {
	def, ok := s.defaults.Lookup(c.Category, c.Key)
	if !ok {
		return fmt.Errorf("%s.%s: %w", c.Category, c.Key, ErrUnknownPreference)
	}
	if c.Value != nil {
		if err := def.Validate(c.Value); err != nil {
			return fmt.Errorf("%s.%s: %w: %w", c.Category, c.Key, ErrInvalidPreference, err)
		}
	}

	err := s.tx.WithTx(ctx, func(tx *sql.Tx) error {
		old, err := s.current(ctx, tx, userID, c.Category, c.Key) // SELECT ... FOR UPDATE
		if err != nil {
			return err
		}
		if coreKeys[c.Category+"."+c.Key] {
			err = s.setCore(ctx, tx, userID, c)
		} else {
			err = s.setExtended(ctx, tx, userID, c)
		}
		if err != nil {
			return err
		}
		return s.appendHistory(ctx, tx, userID, c, old)
	})
	if err != nil {
		return err
	}
	s.cache.Invalidate(ctx, userID) // after commit; failure only logged at warn
	return nil
}

const setCoreSQL = `
UPDATE users
SET preferences = jsonb_set(
        preferences,
        ARRAY[$2::text],
        coalesce(preferences -> $2, '{}'::jsonb) || jsonb_build_object($3::text, $4::jsonb)),
    preferences_updated_at = now()
WHERE id = $1`

const resetCoreSQL = `
UPDATE users
SET preferences = preferences #- ARRAY[$2::text, $3::text],
    preferences_updated_at = now()
WHERE id = $1`

const upsertExtendedSQL = `
INSERT INTO user_preferences (user_id, category, key, value, source)
VALUES ($1, $2, $3, $4::jsonb, $5)
ON CONFLICT (user_id, category, key)
DO UPDATE SET value = EXCLUDED.value, source = EXCLUDED.source, updated_at = now()`

const resetExtendedSQL = `DELETE FROM user_preferences WHERE user_id = $1 AND category = $2 AND key = $3`
```

`Get` reads the cached document. On a miss, it loads `users.preferences` and all
`user_preferences` rows, overlays them on the defaults, stores the result for one hour and
returns it.

Convenience helpers stay thin wrappers over `Set`/`Get`, for example
`DismissPopup(ctx, userID, "welcome")` sets `behavioral.welcomePopupDismissed = true`. A new
popup needs a new `preference_defaults` row, so the set of popups stays discoverable.

### API

`GET /v1/me/preferences` returns the resolved document in the standard envelope
([ADR backend-025](../backend/025-json-response.md)):

```json
{
  "data": {
    "ui": { "theme": "dark", "language": "en", "timezone": "Europe/Berlin", "compactLayout": false,
            "dashboardLayout": { "widgets": ["recent", "stats", "activity"], "columns": 2 } },
    "notifications": { "emailEnabled": true, "pushEnabled": false,
                       "emailFrequency": { "newsletters": "weekly", "updates": "daily", "marketing": "never" } },
    "privacy": { "profilePublic": false },
    "behavioral": { "tutorialCompleted": true, "welcomePopupDismissed": false }
  },
  "meta": { "requestId": "1d3c..." }
}
```

`PATCH /v1/me/preferences` accepts the same shape (partial). A `null` value resets that key
to its default. The patch is applied all-or-nothing in one transaction. Validation failures return
`422` with `error.code` `PREFERENCE_UNKNOWN` or `PREFERENCE_INVALID` and the offending keys in
`error.details`.

## Consequences

### Positive

- Hot settings cost one primary-key read (usually zero with the cache). New preferences need
  only a `preference_defaults` row, no migration.
- Defaults and validation live in one place; missing values resolve consistently.
- A complete, transactional change history supports support cases and compliance requests.
- One identifier scheme from storage to API, so there is no case mapping layer.

### Negative / Trade-offs

- Two storage locations; the core set must be kept small and deliberate.
- JSONB values give up column-level type checking, which we make up for with application
  validation and the defaults foreign key.
- Cache invalidation after commit leaves a brief window where another instance can serve the
  previous document (at most until the next read after deletion).
- History with IP/user agent is personal data and needs retention handling.

## Alternatives Considered

- **Everything in `users.preferences`:** simplest, but the row grows without limit, and
  per-key history and concurrent writes are harder. Rejected beyond the core set.
- **Typed value columns (`value_text`, `value_number`, ...):** more column-level typing, but
  awkward queries and nullable sprawl. JSONB plus a registry is simpler.
- **Event sourcing of preference changes:** complete history, but needs a projection for every
  read. The history table gives the auditing benefit at much lower cost.
