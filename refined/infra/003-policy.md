# ADR infra-003: Policy as Code with Open Policy Agent

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR docker-002](../docker/002-use-scratch-vs-alpine.md), [ADR docker-004](../docker/004-version-tag.md)

## Context

Our standards for workloads (non-root containers, resource limits, immutable image tags,
required ownership labels) are written down in ADRs but enforced only in code review. Reviews
miss things, and manual cluster changes bypass reviews entirely. Policy management in
Kubernetes is moving towards declarative policy-as-code enforced at admission time, so that
violations are rejected before they reach the cluster.

## Decision

We manage infrastructure policies as code with **Open Policy Agent (OPA)**, enforced in
Kubernetes through **OPA Gatekeeper** admission control and in CI through **conftest** against
rendered manifests.

Rules:

- Policies are written in Rego, stored in a dedicated repository, reviewed in PRs and tested
  with `opa test`.
- New policies are rolled out in `dryrun`/`warn` mode first, then switched to `deny` once
  existing violations are fixed.
- CI runs the same policies with conftest on Helm/Kustomize output, so developers get feedback
  before deployment.
- Exceptions are explicit, namespaced and time-limited (an annotation referencing a ticket),
  never a silent disable.

Baseline policies:

- Containers run as non-root, with a read-only root filesystem where possible, and no
  privileged mode or host namespaces.
- Every container sets CPU/memory requests and memory limits.
- Images come from approved registries and use immutable version tags; `latest` or tagless
  images are denied ([ADR docker-004](../docker/004-version-tag.md)).
- Workloads carry `app`, `team` and `env` labels (used for log routing and alert ownership, see
  [ADR infra-001](001-logging.md)).
- Liveness/readiness probes are defined (`/livez`, `/readyz`).

Example (Gatekeeper constraint template excerpt):

```rego
package k8sdisallowlatest

violation[{"msg": msg}] {
  container := input.review.object.spec.containers[_]
  endswith(container.image, ":latest")
  msg := sprintf("container %v uses the 'latest' tag", [container.name])
}

violation[{"msg": msg}] {
  container := input.review.object.spec.containers[_]
  not contains(container.image, ":")
  not contains(container.image, "@sha256:")
  msg := sprintf("container %v has no image tag", [container.name])
}
```

## Consequences

### Positive

- Standards are enforced consistently and automatically, including for manual changes.
- Policies are versioned, reviewed and tested like any other code.
- The same policy language can later cover Terraform plans and API authorization.

### Negative / Trade-offs

- Rego has a learning curve.
- Admission webhooks are in the critical path of deployments; Gatekeeper must be highly
  available, and failure policy must be chosen carefully.

## Alternatives Considered

- **Kyverno:** YAML-native policies, easier to start with, but Kubernetes-only; OPA gives one
  language across Kubernetes, CI and services.
- **Kubernetes ValidatingAdmissionPolicy (CEL):** built in and lightweight; suitable for simple
  rules, may replace some Gatekeeper constraints over time.
- **Code review only:** inconsistent and bypassed by manual changes.

## References

- CNCF, "Policy management in Kubernetes is changing": https://www.cncf.io/blog/2023/09/14/policy-management-in-kubernetes-is-changing/
