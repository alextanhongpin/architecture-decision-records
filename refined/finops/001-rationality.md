# ADR finops-001: FinOps Rationality and a Cost-Conscious Culture

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR finops-003](003-storage-cost-optimization.md), [ADR finops-004](004-infrastructure-rightsizing.md), [ADR finops-005](005-multicloud-cost-management.md), [ADR backend-013](../backend/013-logging.md)

## Context

When cloud bills grow, the first instinct is to switch provider or negotiate discounts.
That changes the unit price, not the behaviour that drives consumption, so savings erode.
The analogy: a tenant leaves the lights on 24/7; finding a cheaper electricity provider
helps once, while a timer helps every night. We lack behavioural feedback (who spends
what) and automated controls (schedules, policies, alerts) that make savings sustainable.

The original ADR also had arithmetic and API problems: the scheduling example assumed
8 working hours while the schedule ran 09:00–18:00 (9 hours) and used 4 weeks per month;
the Lambda handler parsed `event.Detail` although an EventBridge rule with a constant
`Input` delivers that JSON as the whole payload; the OPA policy used pre-1.0 Rego syntax;
tags included a `CreatedAt = now()` value that causes perpetual Terraform diffs; and
success metrics contradicted the right-sizing ADR (">70% average utilization").

## Decision

We practise FinOps through **automation over manual intervention**, **allocation and
accountability** (every cost has an owner), **visibility with alerts**, and
**commitment discounts applied only after right-sizing**. Provider negotiation is the last
step, not the first.

### Rules

- **Tagging (MUST):** every resource carries `env` (`prod|staging|dev`), `team`,
  `service`, `cost_center`; resources without them are blocked by policy in CI (Terraform
  plan check) and reported daily. Tag values are team identifiers, not personal emails.
  Creation timestamps come from the provider's metadata, not tags.
- **Non-production schedules (MUST):** dev and staging compute runs on a schedule
  (default 09:00–18:00 local time, Mon–Fri) unless a resource is tagged
  `schedule=always-on` with a justification. Production is never scheduled by this
  mechanism.
- **Budgets and alerts (MUST):** each team has monthly budgets per environment with
  alerts at 50%, 80% and 100% of budget and on forecasted overrun; daily anomaly
  detection on spend per service.
- **Policy as code (SHOULD):** expensive resources (e.g. ≥ 32 vCPU instances, GPU
  instances) require an approval tag and justification; enforced with OPA in CI.
- **Commitments (SHOULD):** buy Savings Plans / reserved capacity only for the stable
  baseline observed after right-sizing ([ADR finops-004](004-infrastructure-rightsizing.md)),
  covering at most the 12-month minimum of steady usage.
- **Showback (MUST):** monthly cost reports per team and service; unit costs
  (cost per request, per active user) are reviewed in team retros.
- Prices change; analyses use current provider price lists, never hard-coded rates.

### Scheduling savings

```
scheduled hours/month = hours per day × working days per week × 52 / 12
savings               = (730 − scheduled hours) / 730
```

Example: 9 hours × 5 days × 52/12 = 195 hours/month. For a resource costing $1.00/hour,
24/7 costs $730/month, scheduled costs $195, saving **$535/month (73%)**. Weekend-only
shutdown saves 2/7 ≈ 29%.

```go
package finops

const hoursPerMonth = 730.0 // 8,760 hours / 12

func ScheduledHoursPerMonth(hoursPerDay, daysPerWeek float64) float64 {
	return hoursPerDay * daysPerWeek * 52 / 12
}

func ScheduleSavings(hourlyRate, hoursPerDay, daysPerWeek float64) (current, scheduled, savings float64) {
	current = hourlyRate * hoursPerMonth
	scheduled = hourlyRate * ScheduledHoursPerMonth(hoursPerDay, daysPerWeek)
	return current, scheduled, current - scheduled
}
```

### Scheduler (AWS example)

EventBridge Scheduler invokes a Lambda with a constant JSON input; the Lambda receives that
JSON directly as its event.

```yaml
Resources:
  StopStaging:
    Type: AWS::Scheduler::Schedule
    Properties:
      ScheduleExpression: "cron(0 18 ? * MON-FRI *)"
      ScheduleExpressionTimezone: Europe/Berlin   # schedules are in local time, not UTC
      FlexibleTimeWindow: { Mode: "OFF" }
      Target:
        Arn: !GetAtt SchedulerFunction.Arn
        RoleArn: !GetAtt SchedulerRole.Arn
        Input: '{"action":"stop","env":"staging"}'
  StartStaging:
    Type: AWS::Scheduler::Schedule
    Properties:
      ScheduleExpression: "cron(0 9 ? * MON-FRI *)"
      ScheduleExpressionTimezone: Europe/Berlin
      FlexibleTimeWindow: { Mode: "OFF" }
      Target:
        Arn: !GetAtt SchedulerFunction.Arn
        RoleArn: !GetAtt SchedulerRole.Arn
        Input: '{"action":"start","env":"staging"}'
```

```go
package main

import (
	"context"
	"fmt"
	"log/slog"

	"github.com/aws/aws-lambda-go/lambda"
	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/ec2"
	"github.com/aws/aws-sdk-go-v2/service/ec2/types"
)

type ScheduleEvent struct {
	Action string `json:"action"` // start | stop
	Env    string `json:"env"`    // staging | dev
}

func handle(ctx context.Context, ev ScheduleEvent) error {
	if ev.Env == "prod" {
		return fmt.Errorf("refusing to schedule production")
	}
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return fmt.Errorf("load aws config: %w", err)
	}
	client := ec2.NewFromConfig(cfg)

	out, err := client.DescribeInstances(ctx, &ec2.DescribeInstancesInput{
		Filters: []types.Filter{
			{Name: aws.String("tag:env"), Values: []string{ev.Env}},
			{Name: aws.String("tag:schedule"), Values: []string{"office-hours"}},
		},
	})
	if err != nil {
		return fmt.Errorf("describe instances: %w", err)
	}
	var ids []string
	for _, r := range out.Reservations {
		for _, i := range r.Instances {
			ids = append(ids, aws.ToString(i.InstanceId))
		}
	}
	if len(ids) == 0 {
		return nil
	}
	switch ev.Action {
	case "stop":
		_, err = client.StopInstances(ctx, &ec2.StopInstancesInput{InstanceIds: ids})
	case "start":
		_, err = client.StartInstances(ctx, &ec2.StartInstancesInput{InstanceIds: ids})
	default:
		return fmt.Errorf("unknown action %q", ev.Action)
	}
	if err != nil {
		return fmt.Errorf("%s instances: %w", ev.Action, err)
	}
	slog.InfoContext(ctx, "schedule applied", "action", ev.Action, "env", ev.Env, "instance_count", len(ids))
	return nil
}

func main() { lambda.Start(handle) }
```

(Pagination of `DescribeInstances` is omitted for brevity; use `ec2.NewDescribeInstancesPaginator`.)

### Policy as code (OPA, Rego v1)

```rego
package costpolicy

import rego.v1

default allow := false

expensive if input.vcpus >= 32
expensive if startswith(input.instance_type, "p")   # GPU families
expensive if startswith(input.instance_type, "g")

allow if not expensive

allow if {
	expensive
	input.tags.approval == "approved"
	input.tags.justification != ""
}
```

The policy runs against `terraform show -json` output in CI (e.g. with `conftest`).

### Visibility

- Daily cost per `team`, `service`, `env` is loaded from the provider's cost export
  (see [ADR finops-005](005-multicloud-cost-management.md)) into the warehouse and shown
  on a FinOps dashboard; Prometheus gauges such as `cloud_daily_cost_usd{team,service,env}`
  are optional mirrors for alerting.
- A weekly job opens a pull request with right-sizing and cleanup recommendations
  ([ADR finops-004](004-infrastructure-rightsizing.md)); owners accept or reject them.
- Log volume and retention are a frequent hidden cost; follow
  [ADR backend-013](../backend/013-logging.md) for levels and retention.

### Rollout

1. Weeks 1–2: tagging standard and CI enforcement.
2. Weeks 3–4: non-production schedules.
3. Weeks 5–6: budgets, alerts, anomaly detection.
4. Weeks 7–8: right-sizing recommendations.
5. Weeks 9–10: policy enforcement.
6. Weeks 11–12: training and showback reviews.

### Success metrics

- 100% of resources tagged; untagged spend < 2%.
- Scheduled non-production compute spend reduced by ≥ 60% (the schedule alone yields
  ~73%; exceptions reduce it). Overall non-production spend reduced by 20–30%.
- Utilization within the target bands of [ADR finops-004](004-infrastructure-rightsizing.md)
  (CPU p95 40–70%, memory p95 ≤ 80%).
- Cost anomalies detected within 24 hours.
- Every team reviews its showback report monthly.

## Consequences

### Positive

- Savings persist because they come from defaults and automation, not one-off efforts.
- Clear ownership makes cost a normal engineering metric.
- Policies stop expensive mistakes before they reach the bill.

### Negative / Trade-offs

- Initial investment in tagging, policies and automation.
- Scheduled environments are unavailable off-hours; teams in other timezones need
  exceptions.
- Automated actions can disrupt work if tags are wrong; production is excluded and
  actions are logged.

## Alternatives Considered

- **Switch provider / renegotiate first:** one-time unit-price gain without behaviour
  change; done only after the controls above.
- **Manual reminders to shut down resources:** unreliable.

## References

- FinOps Foundation framework: https://www.finops.org/framework/
- AWS Well-Architected cost optimization pillar
