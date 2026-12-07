# ADR python-002: Running Python from Go

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** Original `062-running-python.md` (repository root). Related: [ADR docker-003](../docker/003-use-distroless.md), [ADR golang-007](../golang/007-timeouts.md)

## Context

Our services are written in Go, but we want to use Python's machine learning ecosystem
(models, libraries) from them. There is no easy way to run Python inside a Go process. The
options considered in the original note:

- run Python in Docker containers and call them from Go;
- compile Python to a binary and run it alongside the Go service;
- expose the Python code as a gRPC or HTTP server.

The deployment environment supports running containers.

## Decision

Python ML code is packaged as its **own container image** and called from Go over the network
or as a job; we do not embed Python in Go processes.

- **Request/response workloads (online inference):** run the Python code as a long-lived
  **HTTP or gRPC service** (separate deployment or sidecar). The model is loaded once at
  startup; Go calls it with a context deadline ([ADR golang-007](../golang/007-timeouts.md)),
  retries idempotent calls, and propagates `X-Request-ID`/`traceparent`.
- **Batch/offline workloads:** Go starts a **one-off container** (Kubernetes Job, or
  `docker run` in simpler setups) with inputs via object storage or arguments, and reads the
  results when the job completes. This is the original "spin up a container per task" idea,
  limited to work where startup time does not matter.
- The interface is a versioned contract (protobuf or OpenAPI/JSON schema) owned by the Python
  service.
- Images follow our Docker ADRs: multi-stage builds, distroless Python runtime where the
  dependencies allow it ([ADR docker-003](../docker/003-use-distroless.md)), exec-form entrypoint,
  immutable tags.
- The Python service exposes `/livez` and `/readyz` (ready only once the model is loaded).

## Consequences

### Positive

- Each language uses its own ecosystem and tooling; Python dependencies stay isolated.
- The ML service scales independently (e.g. on GPU nodes).

### Negative / Trade-offs

- Network hop and serialization cost per call; one more service to deploy and monitor.
- Per-task containers are too slow for online requests; that path is for batch only.

## Alternatives Considered

- **Spawning a container per request:** simple, but seconds of startup latency per call.
- **Compiling Python to a binary (PyInstaller, Nuitka) and running it as a subprocess:**
  fragile with native ML dependencies, large binaries, and process management inside the Go
  service.
- **Embedding CPython via cgo:** complex builds, GIL, and crashes take down the Go process.
