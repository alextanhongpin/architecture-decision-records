# ADR infra-004: Zero-Configuration Instrumentation with eBPF

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR infra-002](002-alerts.md), [ADR infra-001](001-logging.md)

## Context

SLO-based alerting ([ADR infra-002](002-alerts.md)) needs RED metrics (rate, errors, duration)
for every service. Instrumenting each service with an SDK takes effort, is uneven across
languages, and is often missing in legacy or third-party services. eBPF-based
auto-instrumentation tools (Grafana Beyla, now continued as OpenTelemetry eBPF Instrumentation)
observe HTTP/gRPC traffic at the kernel level and emit metrics and traces without any code or
configuration change in the application.

## Decision

We deploy **eBPF auto-instrumentation** cluster-wide as the baseline source of RED metrics and
basic traces for all services, and keep **OpenTelemetry SDK** instrumentation for
application-specific telemetry.

- The eBPF agent runs as a DaemonSet and exports OpenTelemetry metrics/traces to our collector.
- Every HTTP/gRPC service therefore gets request rate, error rate and latency histograms by
  route and status from day one, named with the same `service` name used in logs.
- Services SHOULD still use the OpenTelemetry SDK for business spans, custom metrics and
  reliable context propagation (W3C `traceparent`) across asynchronous boundaries such as
  queues.
- Where both exist for a service, SLO alerts use one source consistently (SDK metrics if
  present, eBPF otherwise) to avoid double counting.

## Consequences

### Positive

- Immediate, uniform RED coverage, including for services we cannot or do not want to modify.
- Lower instrumentation effort for new services.

### Negative / Trade-offs

- Requires privileged agents and a recent Linux kernel on nodes.
- Limited visibility into application internals and encrypted or unusual protocols; trace
  propagation across async boundaries is incomplete without SDKs.

## Alternatives Considered

- **SDK-only instrumentation:** richest data but slow to roll out and uneven.
- **Service mesh telemetry:** similar coverage, but adds a sidecar/mesh we do not otherwise need.

## References

- Grafana Beyla tutorial: https://grafana.com/docs/grafana-cloud/monitor-applications/beyla/tutorial/
