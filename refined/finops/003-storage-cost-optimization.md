# ADR finops-003: Cloud Storage Cost Optimization

- **Status:** Accepted
- **Date:** 2026-12-06
- **Supersedes / Related:** [ADR finops-001](001-rationality.md), [ADR finops-005](005-multicloud-cost-management.md), [ADR database-020](../database/020-storage.md), [ADR backend-013](../backend/013-logging.md)

## Context

Object storage grows silently: logs, backups, exports and duplicates accumulate in the
most expensive tier, and nobody knows which data is still read. We need lifecycle
management, tiering by access pattern, cleanup of waste, and visibility per owner.

The original ADR contained several errors: a hard-coded 2024 price table with the Glacier
Instant Retrieval and Glacier Flexible Retrieval prices swapped; lifecycle rules that
transitioned objects to Standard-IA after 1 or 7 days (S3 requires at least 30 days in
Standard before an IA transition); a recommender that sent *more* frequently accessed data
to Glacier Flexible Retrieval and rarer data to Glacier Instant Retrieval (backwards); use
of the deprecated Reduced Redundancy class; deduplication by ETag (not a content hash for
multipart or KMS-encrypted objects) followed by auto-approved deletes; storage-class
changes via `CopyObject` (fails above 5 GB and resets object age); and an alert threshold
of `cost/bytes > 0.000025`, which is off by a factor of ~10⁹ from the "$0.025/GB" it claimed.

## Decision

Every bucket has an **owner, a data classification and a lifecycle policy**. Tiering is
done by **lifecycle rules or Intelligent-Tiering**, chosen per prefix from measured access
patterns using a break-even formula; per-object rewrites are not used for tiering.
Deletions of data are policy-driven (retention) or human-approved; never automatic based on
heuristics.

### Rules

- Every bucket **MUST** have tags `team`, `service`, `env`, `data_class`
  (`ephemeral | operational | backup | archive | regulated`) and a lifecycle
  configuration; buckets without them fail policy checks.
- Every bucket **MUST** abort incomplete multipart uploads after 7 days and expire
  noncurrent versions according to its data class.
- Retention (expiration) is set by the data class and legal requirements, owned by the data
  owner — not derived from access patterns.
- Access patterns are measured with storage analytics (S3 Storage Lens / Storage Class
  Analysis, server access logs or CloudTrail data events), per prefix, over ≥ 30 days
  (90 for archive decisions).
- **Unknown or changing access patterns → Intelligent-Tiering** (for objects ≥ 128 KB);
  predictable patterns → explicit lifecycle transitions.
- Transitions respect provider constraints: ≥ 30 days in Standard before Standard-IA /
  One Zone-IA; minimum storage durations (IA 30 days, Glacier Instant Retrieval and
  Flexible Retrieval 90 days, Deep Archive 180 days) are included in the break-even.
- One Zone-IA only for data that can be regenerated.
- Small objects (< 128 KB) stay in Standard or are packed into larger archives before
  tiering, because per-object request and metadata overheads dominate.
- Duplicate detection uses a content hash we compute (SHA-256 stored as object metadata or
  in an inventory table), not the ETag. Duplicate removal produces a report; deletion
  requires owner approval and versioning-protected buckets keep a recovery window.
- Prices are read from the provider price list or the billing export at analysis time,
  never hard-coded.

### Tier selection

| Access pattern (per object, measured) | Tier | Retrieval |
|---|---|---|
| ≥ 1 read/month or unpredictable | Standard or Intelligent-Tiering | ms |
| < 1 read/month, needs ms access | Standard-IA (after 30 days) | ms, per-GB fee |
| ≈ quarterly or less, needs ms access | Glacier Instant Retrieval | ms, higher per-GB fee |
| ≈ yearly, can wait minutes–hours | Glacier Flexible Retrieval | minutes–hours |
| Compliance archive, rarely or never read | Glacier Deep Archive | hours |

### Break-even formula

Moving data from tier A (hot) to tier B (cooler) saves money per month when:

```
S × (pA − pB)  >  R × rB + Δrequests
```

where `S` is stored GB, `pA`, `pB` are storage prices per GB-month, `R` is GB retrieved per
month and `rB` the retrieval price per GB in tier B. Objects deleted before tier B's minimum
duration are billed for the full minimum.

**Illustrative example** (hypothetical prices, recorded 2026-12-06): hot $0.020/GB-month,
infrequent-access $0.010/GB-month plus $0.01/GB retrieval; 10,240 GB stored, 20%
(2,048 GB) read per month.

- Hot: 10,240 × 0.020 = **$204.80/month**
- IA: 10,240 × 0.010 + 2,048 × 0.01 = 102.40 + 20.48 = **$122.88/month**
- Saving: **$81.92/month (40%)**. IA stops paying off once monthly reads exceed
  10,240 × (0.020 − 0.010) / 0.01 = 10,240 GB, i.e. 100% of the data per month (before
  request fees).

```go
package storagecost

type TierPrice struct {
	StoragePerGBMonth float64
	RetrievalPerGB    float64
	MinDays           int
}

// MonthlyCost returns storage plus retrieval cost for one month.
func MonthlyCost(storedGB, retrievedGB float64, p TierPrice) float64 {
	return storedGB*p.StoragePerGBMonth + retrievedGB*p.RetrievalPerGB
}

// WorthTransition reports whether moving data to the cooler tier saves money,
// given the expected lifetime in the cooler tier (to account for minimum duration).
func WorthTransition(storedGB, retrievedGBPerMonth float64, hot, cool TierPrice, lifetimeDays int) bool {
	months := float64(lifetimeDays) / 30
	billedMonths := months
	if lifetimeDays < cool.MinDays {
		billedMonths = float64(cool.MinDays) / 30
	}
	hotCost := MonthlyCost(storedGB, retrievedGBPerMonth, hot) * months
	coolCost := storedGB*cool.StoragePerGBMonth*billedMonths + retrievedGBPerMonth*cool.RetrievalPerGB*months
	return coolCost < hotCost
}
```

### Lifecycle templates (S3, Terraform)

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "logs" {
  bucket = aws_s3_bucket.logs.id

  rule {
    id     = "operational-logs"
    status = "Enabled"
    filter { prefix = "logs/" }

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    transition {
      days          = 90
      storage_class = "GLACIER_IR"
    }
    expiration { days = 400 } # retention set by data_class=operational

    abort_incomplete_multipart_upload { days_after_initiation = 7 }
    noncurrent_version_expiration { noncurrent_days = 30 }
  }

  rule {
    id     = "unpredictable-exports"
    status = "Enabled"
    filter { prefix = "exports/" }
    transition {
      days          = 0
      storage_class = "INTELLIGENT_TIERING"
    }
    abort_incomplete_multipart_upload { days_after_initiation = 7 }
  }
}
```

| Data class | Default lifecycle |
|---|---|
| ephemeral | Expire after 7–30 days; no transitions |
| operational (logs, exports) | IA at 30 days, Glacier IR at 90, expire per retention (see backend-013) |
| backup | Glacier Flexible Retrieval at 30 days, Deep Archive at 180, expire per backup policy |
| archive / regulated | Deep Archive; expiration and object lock per legal requirement |

### Visibility and alerts

Storage cost per bucket and class comes from the billing export (cost and usage report /
FOCUS data, see [ADR finops-005](005-multicloud-cost-management.md)) and Storage Lens.
Alerts:

- daily storage cost per bucket up > 20% week over week and > $50/day absolute;
- bucket without lifecycle configuration or required tags (daily policy scan);
- > 1 TB in Standard with no reads in 30 days (candidate for tiering review);
- incomplete multipart uploads older than 7 days.

Effective price per GB is computed as `cost_usd / (bytes / 2^30)`; alerts compare it with
the expected tier price from the price list.

### Automation

A weekly job produces a report per owner (tiering candidates with break-even, duplicates,
missing policies) and opens a pull request with lifecycle changes to the infrastructure
repo. Applying lifecycle changes is done through Terraform review; there is no
auto-approve path for deletions.

## Consequences

### Positive

- Storage cost tracks the value of the data; waste (incomplete uploads, stale versions)
  is removed by default.
- Tiering decisions are explainable with a formula and measured access data.
- No risky per-object rewrites or heuristic deletions.

### Negative / Trade-offs

- Archived data has retrieval latency and per-GB fees; mis-tiering costs money.
- Access analytics (logs, CloudTrail data events, Storage Lens advanced) have their own
  cost.
- Owners must classify data, which takes initial effort.

## Alternatives Considered

- **Intelligent-Tiering everywhere:** simplest, but monitoring fees on many objects and
  no deep-archive behaviour by default for backups.
- **Per-object ML recommendations with CopyObject:** high request cost, resets object age,
  fails for large objects; rejected.

## References

- AWS S3 storage classes and lifecycle transition constraints
- Google Cloud Storage classes; Azure Blob access tiers (equivalent concepts apply)
