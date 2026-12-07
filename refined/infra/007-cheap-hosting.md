# ADR infra-007: Low-Cost Hosting for Beta Apps

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR docker-003](../docker/003-use-distroless.md)

## Context

As developers, we want the cheapest possible hosting to run beta apps and experiments that
have little or unpredictable traffic. Paying for always-on clusters, managed databases and
egress for each experiment is wasteful. Free tiers and scale-to-zero offerings are good enough
until an app proves itself, as long as we can migrate later.

## Decision

Beta apps use **free tiers and scale-to-zero services**, packaged in a portable way so they
can be moved to our standard platform once they grow.

- **Object storage:** Cloudflare R2 is the default (S3-compatible API, no egress fees). AWS S3
  or DigitalOcean Spaces are acceptable when the app already lives on that cloud.
- **Database:** Supabase free tier (Postgres, currently 500 MB). Several small apps MAY share
  one instance using a separate schema per app. When an app outgrows it, we dump the data
  (`pg_dump`) and restore it into a dedicated database.
- **Backend:** a container image (built per [ADR docker-003](../docker/003-use-distroless.md))
  deployed on a serverless container platform that scales to zero (Google Cloud Run or App
  Engine), or on a small fixed-price VPS (AWS Lightsail, Linode) when a long-running process is
  needed.

Rules:

- Apps access these services only via standard protocols (S3 API, Postgres wire protocol, OCI
  images) and env-var configuration, so they can be migrated without code changes.
- Budget alerts are set on every account; free-tier limits and prices are reviewed when an app
  is promoted, since they change over time.
- Beta apps carry no production SLO and are not paged on.

## Consequences

### Positive

- Near-zero cost for experiments.
- Portability keeps the migration path to production cheap.

### Negative / Trade-offs

- Free tiers have limits (storage, connections, cold starts) and can change without notice.
- Shared database instances couple apps' availability and noisy neighbors.

## Alternatives Considered

- **Our standard Kubernetes platform:** consistent but costly for apps with no traffic.
