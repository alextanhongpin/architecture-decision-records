# ADR golang-062: Zero-Downtime Deployment on Bare Metal

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR golang-005](005-graceful-shutdown.md), [ADR backend-005](../backend/005-use-healthcheck.md)

## Context

Some Go services run on bare-metal or plain VMs without Docker or an orchestrator. Restarting the
process to deploy a new binary drops in-flight requests and refuses new connections for the duration
of the restart. We need zero-downtime deploys with the tools available on a plain Linux host.

The original notes listed three candidates: systemd, `endless` (graceful restart by forking and
passing the listener), and nginx/Traefik in front. `fvbock/endless` is unmaintained; the same
listener hand-off is better provided by systemd socket activation or `cloudflare/tableflip`.

## Decision

Run each service under **systemd**, behind a **reverse proxy (nginx, or Traefik where already
used)**, and deploy by **starting the new version alongside the old one, switching traffic once it is
ready, then gracefully stopping the old one** (blue/green on one host).

Rules:

1. Each version runs as a systemd unit instance on its own port (e.g. `app@8081`, `app@8082`) with
   `Restart=on-failure`, a dedicated user and the binary at an immutable, versioned path
   (`/opt/app/releases/<version>/app`).
2. Deploy sequence:
   1. Install the new release and start the idle instance.
   2. Wait until its `/readyz` returns `200` ([ADR backend-005](../backend/005-use-healthcheck.md)).
   3. Switch the proxy upstream to the new port and reload the proxy (`nginx -s reload` is graceful).
   4. Send `SIGTERM` to the old instance; it stops accepting connections, drains in-flight requests
      within its shutdown timeout and exits ([ADR golang-005](005-graceful-shutdown.md)).
   5. Roll back by switching the upstream back if error rates rise.
3. The service MUST implement graceful shutdown (`http.Server.Shutdown` on `SIGTERM`, readiness
   flipped to failing first) and systemd's `TimeoutStopSec` MUST exceed the drain timeout.
4. Where a second port or proxy is not available, a single instance MAY use systemd socket
   activation or `cloudflare/tableflip` to hand the listening socket to the new process; `endless` is
   not used.
5. Database migrations run as a separate step before the switch and must be backward compatible with
   the running version (expand/contract).
6. Deploys are scripted (one command, idempotent); no manual steps on the host.

## Consequences

### Positive

- No dropped requests during deploys; instant rollback by switching upstreams.
- Uses standard, well-understood tools available on any Linux host.

### Negative / Trade-offs

- Two instances run briefly, doubling memory during deploys.
- Scripts and proxy configuration must be maintained per host.
- Long-lived connections (WebSockets) need a longer drain or client reconnect logic.

## Alternatives Considered

- **In-place restart:** rejected; causes downtime.
- **`endless` graceful restart:** rejected; unmaintained.
- **Containers with an orchestrator:** preferred where available; out of scope for bare-metal hosts.
