# ADR docker-001: Use Exec Form for CMD and ENTRYPOINT

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR docker-002](002-use-scratch-vs-alpine.md), [ADR docker-003](003-use-distroless.md), [ADR golang-005](../golang/005-use-graceful-shutdown.md)

## Context

Dockerfile instructions `CMD`, `ENTRYPOINT` and `RUN` accept two forms:

```dockerfile
# Shell form: runs as /bin/sh -c "/app"
CMD /app

# Exec form: runs /app directly
CMD ["/app"]
```

With the shell form, PID 1 in the container is `/bin/sh`, and the application is its child.
When Docker or Kubernetes stops a container it sends `SIGTERM` to PID 1. `sh` does not forward
signals to its children, so the application never sees `SIGTERM`, cannot shut down gracefully,
and is killed with `SIGKILL` after the grace period (in-flight requests are dropped).

```text
$ docker ps
IMAGE        COMMAND
app:0.0.2    "/bin/sh -c /go/bin/…"   <- shell form
app:0.0.3    "/go/bin/app"             <- exec form
```

The shell form also requires a shell in the image, which our distroless and scratch base
images do not have ([ADR docker-002](002-use-scratch-vs-alpine.md)).

## Decision

`CMD` and `ENTRYPOINT` MUST use the **exec form** (JSON array), so the application runs as
PID 1 and receives signals directly.

Rules:

- Use exec form for `CMD` and `ENTRYPOINT`, always. Use double quotes; a malformed JSON array
  silently falls back to shell form.
- Exec form performs no variable expansion. Configuration is read by the application from
  environment variables at startup ([ADR backend-010](../backend/010-config.md)) instead of
  being interpolated into the command line.
- Shell features (`&&`, pipes, redirects) are fine in `RUN` during the build stage, where
  signal handling does not matter.
- If startup logic genuinely requires a script (only possible on images with a shell), the
  script MUST end with `exec "$@"` (or `exec /app ...`) so the application replaces the shell
  as PID 1.
- Applications MUST handle `SIGTERM` and shut down gracefully within the termination grace
  period ([ADR golang-005](../golang/005-use-graceful-shutdown.md)).
- Do not redirect output to files; write logs to stdout/stderr ([ADR infra-001](../infra/001-logging.md)).

Example:

```dockerfile
FROM golang:1.23 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/server /server
ENTRYPOINT ["/server"]
```

Graceful shutdown in Go:

```go
package main

import (
	"context"
	"errors"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	srv := &http.Server{
		Addr:              ":8080",
		Handler:           http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) { w.Write([]byte("ok")) }),
		ReadHeaderTimeout: 5 * time.Second,
	}

	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	go func() {
		if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			slog.Error("server failed", "error", err)
			os.Exit(1)
		}
	}()

	<-ctx.Done()
	slog.Info("shutting down")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		slog.Error("forced shutdown", "error", err)
	}
}
```

Verify with `docker stop <container>`: the logs must show the shutdown message, and the stop
must complete well before the 10-second default timeout.

## Consequences

### Positive

- Graceful termination: in-flight requests complete and resources are released.
- No extra shell process; works on images without a shell.

### Negative / Trade-offs

- No variable expansion or shell features in `CMD`/`ENTRYPOINT`; configuration must be read by
  the application.

## Alternatives Considered

- **Shell form:** convenient for variable expansion, but breaks signal handling.
- **Init process (`tini`, `docker run --init`):** forwards signals and reaps zombies; useful for
  applications that spawn child processes, but not needed for single-process services in
  exec form.

## References

- Dockerfile reference, CMD/ENTRYPOINT: https://docs.docker.com/reference/dockerfile/
