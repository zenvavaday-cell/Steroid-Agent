---
name: data-lineage-tracking
description: Captures table and column lineage across pipelines and models, and uses it for impact analysis and incident response. Use for warehouse governance and debugging.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# Data Lineage Tracking

## Overview

Lineage answers where data came from, how it was transformed, and what depends on it. It is the difference between a five-minute impact assessment and a two-day guessing game when a pipeline breaks or a column changes.

Useful lineage is column-level, versioned, and connected to the pipeline run that produced each table. A diagram drawn once in a wiki is stale immediately. Lineage must be captured automatically from execution.

## When to use

- Assessing the impact of a schema or metric change.
- Debugging a data incident: which upstream run produced the bad values?
- Supporting a data contract or a regulatory audit.
- Deprecating a table or a column safely.
- Tracing a model's training data to its source.
- Investigating PII propagation across the warehouse.

Do not build lineage manually for every query. Capture it from orchestration, SQL parsers, and query logs.

## Workflow

### 1. Define the lineage model

Represent nodes and edges with enough metadata to be useful.

| Node type | Examples |
| --- | --- |
| Dataset | Table, view, topic, file |
| Column | `orders.total_amount` |
| Process | dbt model, Airflow task, Spark job, notebook |
| Run | Execution instance with time and status |
| Consumer | Dashboard, model, API, export |

Edges: `reads`, `writes`, `derives`, `serves`. Record the run ID and timestamp on every edge.

### 2. Capture from orchestration

Most pipelines already know their inputs and outputs. Emit lineage events from dbt, Airflow, Spark, or your orchestrator.

```python
from openlineage.client import OpenLineageClient
from openlineage.client.run import RunEvent, RunState, Run, Job

client = OpenLineageClient(url="http://marquez:5000")

client.emit(RunEvent(
    eventType=RunState.COMPLETE,
    eventTime="2026-12-01T09:15:00Z",
    run=Run(runId="2f1c..."),
    job=Job(namespace="warehouse", name="transform.orders"),
    inputs=[Dataset(namespace="postgres", name="raw.orders")],
    outputs=[Dataset(namespace="warehouse", name="analytics.orders_v2")],
))
```

### 3. Parse SQL for column lineage

Table-level lineage is not enough to answer "who uses `total_amount`?" Parse the SQL with a dialect-aware parser and map output columns to input columns.

```python
import sqlglot

tree = sqlglot.parse_one(sql, dialect="snowflake")
for select in tree.find_all(sqlglot.exp.Select):
    for projection in select.expressions:
        print(projection.sql(), "->", [c.sql() for c in projection.find_all(sqlglot.exp.Column)])
```

Store unresolved expressions as `derived` with the source columns listed.

### 4. Link runs and versions

A dataset node without a version is ambiguous. Attach the producing run, the commit, the contract version, and the row count. When a bad batch appears, lineage should point to the exact run.

### 5. Connect models and dashboards

Register model training inputs and dashboard sources as consumers. This is what turns lineage into impact analysis: a change to `orders.status` can list the churn model, three dashboards, and a finance export.

### 6. Classify sensitive data

Propagate PII tags from source columns through transformations. If `customers.email` is tagged PII, any derived column that preserves it should inherit the tag. Use this to answer subject-access and deletion requests.

### 7. Query lineage for impact

Support both directions:

```sql
-- downstream impact of a column
SELECT consumer_type, consumer_name, path
FROM lineage_paths
WHERE upstream = 'analytics.orders_v2.total_amount'
  AND depth <= 5;

-- upstream sources of a dashboard
SELECT source, transform, run_id
FROM lineage_paths
WHERE downstream = 'dashboard.finance_revenue'
ORDER BY depth;
```

### 8. Keep lineage fresh and test it

Lineage decays when pipelines change. Alert on datasets with no recent lineage events, orphaned consumers, and edges that reference retired tables. Validate that every gold table has at least one upstream and one owner.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Coverage | Every gold dataset has upstream and downstream lineage |
| Granularity | Column-level lineage for critical tables |
| Versioning | Edges link to run IDs and commits |
| Freshness | Lineage updated within one pipeline cycle |
| Sensitivity | PII tags propagate to derived columns |
| Impact query | Downstream lookup returns consumers within seconds |
| Ownership | Every dataset has an owner |
| Audit | Lineage history retained for the required period |

## Gotchas

- Table-level lineage cannot answer which column broke a dashboard.
- Dynamically generated SQL is hard to parse. Capture resolved queries from logs.
- `SELECT *` hides column lineage. Expand it in critical models.
- Lineage captured only at deploy time misses runtime dependencies.
- A stale graph is worse than no graph because it gives false confidence.
- Orphaned datasets with no owner accumulate and never get retired.
- PII tags do not propagate automatically. Test derived columns.
- Cross-account and cross-region pipelines often break the graph.
- Notebooks and ad hoc queries are usually invisible. Capture query history.
- Deletes and retention jobs are lineage events too.
- A graph with every edge is unreadable. Filter by depth and criticality.
- Lineage is metadata and can leak schema details. Restrict access accordingly.

## Output contract

```json
{
  "dataset": "analytics.orders_v2",
  "version": "2.3.0",
  "produced_by": {"job": "transform.orders", "run_id": "2f1c...", "commit": "abc1234"},
  "upstream": [
    {"dataset": "raw.orders", "columns": {"total_amount": "total"}, "depth": 1},
    {"dataset": "raw.customers", "columns": {"customer_id": "id"}, "depth": 1}
  ],
  "downstream": [
    {"consumer": "dashboard.finance_revenue", "type": "dashboard", "depth": 2},
    {"consumer": "model.churn_v4", "type": "model", "depth": 3}
  ],
  "sensitivity": {"pii_columns": ["customer_id"], "propagated": true},
  "freshness": {"last_event": "2026-12-01T09:15:00Z", "lag_minutes": 4},
  "owners": ["data-orders@example.com"]
}
```

## Checklist

- [ ] Lineage model and node types defined.
- [ ] Orchestrator emits run-level lineage.
- [ ] SQL parser captures column-level lineage for critical models.
- [ ] Edges link to run IDs and code versions.
- [ ] Models and dashboards registered as consumers.
- [ ] PII tags propagate and are tested.
- [ ] Impact queries return downstream consumers quickly.
- [ ] Orphan and stale datasets flagged.
- [ ] Lineage history retained.
- [ ] Access to lineage metadata restricted.

## Related skills

- `data-contract-enforcement` for schema change impact.
- `data-quality-profiling` for detecting bad batches.
- `warehouse-schema-design` for model and naming conventions.
- `gdpr-data-subject-request` for tracing personal data across systems.
