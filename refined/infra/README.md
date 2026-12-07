# Infrastructure ADRs

Decisions about the platform our services run on: logging, alerting, policies,
instrumentation, resilience testing and hosting. See [CONVENTIONS](../CONVENTIONS.md).

| ADR | Title | Original |
|---|---|---|
| [infra-001](001-logging.md) | Log Shipping, Indexing and Retention | `infra/001-logging.md` |
| [infra-002](002-alerts.md) | Alerting Strategy | `infra/002-alerts.md` |
| [infra-003](003-policy.md) | Policy as Code with Open Policy Agent | `infra/003-policy.md` |
| [infra-004](004-configurationless-instrumentation.md) | Zero-Configuration Instrumentation with eBPF | `infra/004-configurationless-instrumentation.md` |
| [infra-005](005-error-tags.md) | Error Codes and Tags in Logs | `infra/005-error-tags.md` |
| [infra-006](006-chaos-monkey.md) | Chaos Engineering and Load Testing | `infra/006-chaos-monkey.md` |
| [infra-007](007-cheap-hosting.md) | Low-Cost Hosting for Beta Apps | `infra/007-cheap-hosting.md` |

## Topics not yet covered by an ADR

- Secret management: storing and rotating secrets; managing user access via PRs.
- CI/CD pipeline setup.
- Deployment strategies and canary releases.

Cross-service log correlation and per-service namespaces, listed in the original README, are
covered by [infra-001](001-logging.md).
