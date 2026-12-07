# ADR test-005: Asserting Log Output in Tests

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR backend-013](../backend/013-logging.md), [ADR golang-025](../golang/025-use-circular-buffer-logs.md)

## Context

Logs are part of a service's observable behavior, but they are rarely tested. Capturing logs in
tests lets us trace the sequence of events, see which log lines add value (and which are
noise), and verify that errors are logged once, with the expected keys
([ADR backend-013](../backend/013-logging.md)). The same applies to errors and their chains.

## Decision

Tests inject a `*slog.Logger` writing JSON to an in-memory buffer, then **parse the output line
by line and partially match** each entry against the expected keys.

```go
func TestRegister_logs(t *testing.T) {
	var buf bytes.Buffer
	logger := slog.New(slog.NewJSONHandler(&buf, nil))

	uc := NewRegisterUseCase(repo, logger)
	_, _ = uc.Register(ctx, input)

	want := []map[string]any{
		{"level": "INFO", "msg": "user registered", "user_id": "u-1"},
	}
	got := parseJSONLines(t, &buf)
	if len(got) != len(want) {
		t.Fatalf("want %d log lines, got %d:\n%s", len(want), len(got), buf.String())
	}
	for i := range want {
		for k, v := range want[i] {
			if got[i][k] != v {
				t.Errorf("line %d: %s = %v, want %v", i, k, got[i][k], v)
			}
		}
	}
}

func parseJSONLines(t *testing.T, r io.Reader) []map[string]any {
	t.Helper()
	var out []map[string]any
	sc := bufio.NewScanner(r)
	for sc.Scan() {
		var m map[string]any
		if err := json.Unmarshal(sc.Bytes(), &m); err != nil {
			t.Fatalf("invalid log line %q: %v", sc.Text(), err)
		}
		out = append(out, m)
	}
	return out
}
```

Rules:

- Loggers are injected, never global, so tests can capture them.
- Match partially: ignore `time` and other dynamic keys.
- For long-running components, a bounded ring buffer handler can keep only the last N entries
  ([ADR golang-025](../golang/025-use-circular-buffer-logs.md)).
- Log snapshots MAY be used for complex flows ([ADR test-001](001-use-test-snapshot.md)).

## Consequences

### Positive

- Log quality is reviewed and regressions (missing `request_id`, duplicate error logs) caught.

### Negative / Trade-offs

- Tests become sensitive to log wording; assert only the lines that matter.
