---
name: data-contract-enforcement
description: Defines producer and consumer data contracts and blocks breaking schema or semantic changes. Use for lakehouse and warehouse interface governance.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# Data Contract Enforcement

## Overview

A data contract is an enforceable agreement between a producer and its consumers. It specifies the schema, semantics, freshness, quality thresholds, ownership, and change policy for a dataset. Without enforcement, a contract is documentation that the producer can break silently at 2 a.m.

Enforcement means the producer's pipeline validates the contract before publishing, consumers can rely on the guarantees, and breaking changes require a versioned migration.

## When to use

- A warehouse or lakehouse table has multiple downstream consumers.
- A producer team ships schema changes without notice.
- Metrics disagree because two teams interpret a column differently.
- Onboarding a new data source into a governed platform.
- Defining service levels for freshness and completeness.
- Migrating a dataset to a new version.

Do not use for a private scratch table with one owner. Contracts add process; apply them where there is a real interface.

## Workflow

### 1. Identify the contract boundary

A contract covers one published dataset: a table, topic, view, or API. Name the producer, the consumers, the owner, and the criticality tier.

| Field | Example |
| --- | --- |
| Dataset | `analytics.orders_v2` |
| Producer | Orders platform team |
| Consumers | Finance, growth, ML churn |
| Tier | Gold |
| Refresh | Hourly, by :15 |
| Owner | data-orders@example.com |

### 2. Specify the schema

Define column names, types, nullability, units, and enums. Be explicit about timestamps and time zones, currency, and identifiers.

```yaml
dataset: analytics.orders_v2
version: 2.3.0
columns:
  - name: order_id
    type: string
    nullable: false
    unique: true
  - name: customer_id
    type: string
    nullable: false
  - name: total_amount
    type: decimal(18,2)
    nullable: false
    unit: USD
  - name: status
    type: string
    nullable: false
    enum: [pending, paid, shipped, cancelled, refunded]
  - name: created_at
    type: timestamp
    nullable: false
    timezone: UTC
```

### 3. Define semantics and quality

Schema alone does not capture meaning. Add definitions for ambiguous fields and quality thresholds with severity.

| Check | Rule | Severity |
| --- | --- | --- |
| Uniqueness | `order_id` unique | Critical |
| Completeness | `customer_id` null rate < 0.1% | High |
| Freshness | max `created_at` within 90 minutes | High |
| Volume | row count within 30% of 7-day median | Medium |
| Domain | `status` in enum | Critical |
| Reconciliation | sum(total_amount) matches payments within 0.5% | High |

### 4. Version the contract

Use semantic versioning. Adding a nullable column is a minor change. Renaming, removing, retyping, or changing semantics is major. Publish a changelog and a deprecation window.

```text
2.3.0 add nullable discount_code
2.2.0 add enum value 'partially_refunded'
3.0.0 rename total -> total_amount, drop legacy_currency
```

### 5. Enforce at the producer

Validate before publish, not after. Run schema and quality checks in the producer pipeline and fail the publish on critical violations.

```python
import pandera.pandas as pa

schema = pa.DataFrameSchema({
    "order_id": pa.Column(str, nullable=False, unique=True),
    "customer_id": pa.Column(str, nullable=False),
    "total_amount": pa.Column(float, pa.Check.ge(0)),
    "status": pa.Column(str, pa.Check.isin(["pending", "paid", "shipped", "cancelled", "refunded"])),
    "created_at": pa.Column("datetime64[ns, UTC]", nullable=False),
})

def publish(df):
    schema.validate(df, lazy=True)
    write_table(df)
```

For streaming, validate at the producer and attach the contract version to each record or batch.

### 6. Detect breaking changes in CI

Compare the proposed schema to the registered version. Block merges that remove or retype columns without a major version and a migration plan.

```python
def breaking_changes(old, new):
    breaks = []
    for name, spec in old.items():
        if name not in new:
            breaks.append(f"removed column {name}")
        elif new[name]["type"] != spec["type"]:
            breaks.append(f"retyped {name}: {spec['type']} -> {new[name]['type']}")
        elif spec.get("nullable") is False and new[name].get("nullable") is True:
            breaks.append(f"relaxed nullability {name}")
    return breaks
```

### 7. Give consumers a way to fail fast

Expose the contract version and a validation endpoint or view. Consumers should assert the version they expect and alert on drift, rather than silently reading a changed table.

### 8. Govern changes and incidents

Require a review from a consumer representative for major changes. Track contract violations as incidents with an owner. Review contracts quarterly for unused fields and stale thresholds.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Schema | Types, nullability, units, enums documented |
| Semantics | Ambiguous fields defined |
| Quality | Thresholds have severity and owners |
| Versioning | Semantic version and changelog present |
| Producer check | Pipeline blocks critical violations |
| CI check | Breaking changes fail the build |
| Consumer check | Version assertion or drift alert active |
| Governance | Major changes reviewed by consumers |

## Gotchas

- A contract without a producer-side check is documentation, not enforcement.
- Changing a column's meaning without changing its name is the most dangerous break.
- Nullability changes break joins and models silently.
- Time zone changes shift every daily aggregate.
- Enum additions can break strict consumers; enum removals definitely do.
- Quality thresholds set too tight create alert fatigue and get ignored.
- A contract owned by the consuming team has no authority over the producer.
- Version skew across consumers is normal; support at least two versions during migration.
- Row-level contracts for PII need column-level classification and masking rules.
- Freshness SLAs must account for upstream dependencies, not only the producer job.
- Silent backfills can change history and invalidate models trained on old data.
- A contract that covers every table becomes bureaucracy. Prioritize interfaces.

## Output contract

```json
{
  "dataset": "analytics.orders_v2",
  "version": "2.3.0",
  "producer": "orders-platform",
  "consumers": ["finance", "growth", "ml-churn"],
  "owner": "data-orders@example.com",
  "sla": {"freshness_minutes": 90, "availability": 0.999},
  "schema_hash": "sha256:4c1e...",
  "checks": [
    {"name": "unique_order_id", "severity": "critical", "status": "pass"},
    {"name": "freshness", "severity": "high", "status": "pass"}
  ],
  "change_policy": {"major_requires": "consumer review + 30-day deprecation"},
  "enforcement": {"producer_gate": true, "ci_gate": true, "consumer_assert": true}
}
```

## Checklist

- [ ] Dataset boundary, owner, and consumers identified.
- [ ] Schema documented with types, nullability, units, enums.
- [ ] Semantics defined for ambiguous fields.
- [ ] Quality thresholds have severity and owners.
- [ ] Contract versioned with a changelog.
- [ ] Producer pipeline validates before publish.
- [ ] CI blocks breaking changes.
- [ ] Consumers assert the expected version.
- [ ] Major changes reviewed and deprecated on schedule.
- [ ] Violations tracked as incidents and reviewed quarterly.

## Related skills

- `data-quality-profiling` for baseline metrics and thresholds.
- `data-lineage-tracking` for downstream impact analysis.
- `warehouse-schema-design` for modeling conventions.
- `schema-enforced-json-extraction` for contract-style validation of extracted records.
