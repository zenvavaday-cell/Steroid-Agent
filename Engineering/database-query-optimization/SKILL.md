---
name: database-query-optimization
description: Diagnoses slow queries with execution plans, statistics, and indexes, then verifies improvement under load. Use for database performance and scaling work.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Database Query Optimization

## Overview

A slow query is a symptom. The cause may be a missing index, stale statistics, a bad estimate, a lock wait, or an application pattern such as N+1. Read the actual execution plan with real data, compare estimated and actual rows, and change one thing at a time.

Optimize for the workload, not for one query in isolation. An index that speeds a report can slow every insert.

## When to use

- A query or endpoint exceeds its latency target.
- A plan changed after a deployment or data growth.
- A report scans more rows than expected.
- Lock waits or connection pool exhaustion point to the database.
- Planning an index or schema change.

Do not use for a query on a tiny table where the plan is irrelevant. Measure the workload impact first.

## Workflow

### 1. Capture the query and its context

Record the SQL, parameters, frequency, p50/p95 duration, rows returned, and the calling endpoint. Use `pg_stat_statements`, `performance_schema`, or the cloud provider's query insights.

```sql
SELECT query, calls, mean_exec_time, total_exec_time, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

### 2. Get the actual plan

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT o.id, o.total, c.name
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.created_at >= now() - interval '30 days'
  AND o.status = 'open'
ORDER BY o.created_at DESC
LIMIT 100;
```

Use `ANALYZE` so the plan reflects real execution. `EXPLAIN` alone may show a different plan.

### 3. Compare estimates to actual rows

A large discrepancy means stale statistics, correlated columns, or a bad model. Update statistics and consider extended statistics.

```sql
ANALYZE orders;
CREATE STATISTICS orders_status_created ON status, created_at FROM orders;
```

### 4. Inspect the expensive node

| Node | What to check |
| --- | --- |
| Seq Scan | Table size, filter selectivity, missing index |
| Index Scan | Index condition, heap fetches, bloat |
| Bitmap Heap Scan | Recheck condition, lossy pages |
| Nested Loop | Inner side iterations, join key index |
| Hash Join | Hash batches, memory spill |
| Sort | Sort key, work_mem, external merge |
| Aggregate | Group cardinality, memory |

### 5. Design the index

Match the index to the query's filter and order. Column order matters: equality columns first, then range, then sort.

```sql
-- Equality on status, range on created_at, order by created_at
CREATE INDEX CONCURRENTLY idx_orders_status_created
ON orders (status, created_at DESC)
WHERE status = 'open';
```

Use a partial index when the query filters a stable subset. Use a covering index with `INCLUDE` when index-only scans are possible. Avoid indexing every column.

### 6. Rewrite the query

- Make predicates sargable. Avoid `WHERE date(created_at) = ...`; use a range.
- Replace `OFFSET` pagination with keyset pagination.
- Use `EXISTS` instead of `IN` for large subqueries when appropriate.
- Avoid `SELECT *` in hot paths.
- Split a monster query into a materialized intermediate only when the tradeoff is measured.
- Fix N+1 at the ORM or repository layer.

```sql
-- Keyset pagination
SELECT id, created_at
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

### 7. Check locks and concurrency

```sql
SELECT pid, wait_event_type, wait_event, state, query
FROM pg_stat_activity
WHERE state <> 'idle';
```

A query can be fast alone and slow under contention. Check lock waits, connection pool size, and transaction length.

### 8. Verify under realistic load

Run the query with production-like data and concurrency. Compare p50, p95, buffer reads, and write throughput. A read improvement that halves insert throughput is not free.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Plan captured | `EXPLAIN ANALYZE` with buffers and real parameters |
| Estimate quality | Actual rows within an order of magnitude of estimate |
| Latency | p95 meets target under representative load |
| Resource | Buffer reads and temp spills reduced or acceptable |
| Write impact | Insert/update throughput within the agreed budget |
| Safety | Index created concurrently and rollback documented |

## Gotchas

- `EXPLAIN` without `ANALYZE` can show a plan the server never runs.
- Plans are parameter-sensitive. Test with representative values, not only one.
- Stale statistics cause bad estimates and nested loops over millions of rows.
- An index on a low-selectivity column may never be used.
- Column order in a composite index determines whether it helps.
- Too many indexes slow writes and bloat the cache.
- `OFFSET` gets slower as the page number grows. Use keyset pagination.
- A function on an indexed column prevents index use. Rewrite the predicate or add an expression index.
- `COUNT(*)` on a large table is expensive even with an index.
- Connection pool exhaustion looks like database slowness. Check the pool.
- Long transactions hold locks and bloat the table. Keep them short.
- A fast query can still saturate the network by returning too many rows.
- Cached plans in prepared statements can be wrong for skewed parameters. Use plan forcing or re-optimization where supported.

## Output contract

```json
{
  "query_id": "orders-open-30d",
  "before": {"p95_ms": 1840, "plan": "Seq Scan on orders", "buffers": 184000},
  "after": {"p95_ms": 42, "plan": "Index Scan using idx_orders_status_created", "buffers": 320},
  "change": "partial composite index + keyset pagination",
  "write_impact": {"insert_p95_ms_before": 8, "after": 9},
  "verification": {"dataset": "prod clone 2026-11-30", "concurrency": 40},
  "rollback": "DROP INDEX CONCURRENTLY idx_orders_status_created"
}
```

## Checklist

- [ ] Query and workload context captured.
- [ ] Actual plan with buffers collected.
- [ ] Estimates compared to actual rows.
- [ ] Statistics updated and extended stats considered.
- [ ] Expensive node identified.
- [ ] Index designed for filter and order.
- [ ] Query rewritten where appropriate.
- [ ] Locks and pool contention checked.
- [ ] Verified under realistic data and concurrency.
- [ ] Write impact measured and rollback documented.

## Related skills

- `database-schema-migration-generation` for safe index and schema rollout.
- `application-performance-profiling` for CPU hotspots outside the database.
- `distributed-trace-analysis` for the service-level latency path.
- `data-quality-profiling` for data distributions that affect selectivity.
