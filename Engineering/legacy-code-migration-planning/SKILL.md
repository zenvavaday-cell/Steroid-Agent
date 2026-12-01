---
name: legacy-code-migration-planning
description: Plans incremental strangler migrations with parity tests, seams, cutover gates, and rollback. Use for framework upgrades and platform replacements.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Legacy Code Migration Planning

## Overview

A legacy migration fails when it is a big-bang rewrite with no parity evidence. The safer pattern is a strangler: put a seam in front of the old system, route a small slice to the new system, compare behavior, and expand only when the evidence supports it.

The plan is a sequence of reversible steps, each with a parity test and a cutover gate. The old system stays available until the new one has earned trust.

## When to use

- Replacing a framework, runtime, database, or service.
- Moving a monolith to services or a legacy API to a new contract.
- Migrating a reporting stack or batch pipeline.
- Retiring a vendor platform with a replacement.
- Planning a multi-quarter modernization program.

Do not use for a small dependency upgrade with a compatible API. Use `dependency-vulnerability-auditing` or `automated-refactoring-execution` instead.

## Workflow

### 1. Map the current state

Inventory entry points, data stores, scheduled jobs, integrations, auth, and consumers. Record traffic volume, criticality, owner, and known defects.

| Component | Type | Owner | Traffic | Data | Risk |
| --- | --- | --- | --- | --- | --- |
| `orders-api` | HTTP service | Orders | 4k rpm | Orders DB | High |
| `invoice-job` | Batch | Finance | Nightly | Ledger | High |
| `legacy-ui` | Web | Web | 900 users | Session | Medium |

### 2. Define the target and non-goals

Write the target architecture, the migration scope, and what will not change. A migration that also redesigns the product is two projects with one budget.

### 3. Find seams

A seam is a place where behavior can be intercepted without editing the legacy internals. Good seams: HTTP routes, queue topics, repository interfaces, database views, and feature flags. Bad seams: shared global state and implicit transactions.

Insert an anti-corruption layer so the new model does not inherit legacy quirks.

### 4. Build a parity harness

The harness sends the same input to old and new, then compares normalized output. It must cover happy paths, edge cases, errors, and timing.

```python
def assert_parity(case, legacy, candidate):
    old = normalize(legacy(case))
    new = normalize(candidate(case))
    if old != new:
        raise AssertionError({
            "case": case.id,
            "legacy": old,
            "candidate": new,
            "diff": diff(old, new),
        })
```

Record mismatches by category. A 0.1% mismatch may be acceptable for a recommendation service and unacceptable for a ledger.

### 5. Plan the phases

| Phase | Change | Traffic | Exit gate |
| --- | --- | --- | --- |
| 0 | Build harness and shadow path | 0% | Harness covers top 50 cases |
| 1 | Internal users | 1% | No P1 mismatches for 7 days |
| 2 | Canary tenants | 10% | Error rate and latency within baseline |
| 3 | Majority | 50% | Parity and SLO hold for 14 days |
| 4 | Full cutover | 100% | Rollback tested, old path idle |
| 5 | Decommission | 0% | Data retained, DNS and keys removed |

### 6. Design data migration

Prefer dual writes or change data capture over a one-time copy. Define the source of truth during the transition, backfill in batches, and verify row counts, checksums, and referential integrity.

```sql
-- Backfill in idempotent batches
INSERT INTO new_orders (id, customer_id, total, created_at)
SELECT id, customer_id, total, created_at
FROM old_orders
WHERE id > :last_id
ORDER BY id
LIMIT 1000
ON CONFLICT (id) DO NOTHING;
```

### 7. Define cutover and rollback

Every phase needs a rollback that does not depend on the new system. Test it before the cutover, not after. Keep the old read path warm until the retention window ends.

### 8. Decommission

Remove DNS records, credentials, jobs, dashboards, and infrastructure only after the retention and audit requirements are met. Archive the old data with a documented restore procedure.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Coverage | Parity harness covers critical paths and edge cases |
| Mismatch budget | Mismatches below the agreed threshold |
| Performance | New path meets latency and throughput SLO |
| Data | Row counts and checksums reconcile |
| Rollback | Tested within the phase window |
| Observability | Both paths emit comparable metrics and logs |
| Ownership | Each phase has an owner and a go/no-go review |

## Gotchas

- A big-bang cutover has no safe rollback. Prefer incremental traffic.
- Shared databases create hidden coupling. Two services writing the same table is not a migration.
- Dual writes can diverge. Use an outbox, CDC, or reconciliation job.
- Parity tests that only cover happy paths miss the legacy quirks that customers depend on.
- Normalizing output can hide real differences. Compare both raw and normalized.
- Legacy auth and permissions are often undocumented. Map them before moving endpoints.
- A canary that receives only friendly traffic proves little. Include representative tenants.
- Latency can improve while correctness regresses. Gate on both.
- The old system may be the rollback path for months. Budget for its operating cost.
- Decommissioning too early destroys the evidence you need for an audit.
- A migration plan without a owner per phase stalls at the first conflict.
- Rewriting and migrating at the same time doubles the risk. Separate the two.

## Output contract

```json
{
  "program": "orders-platform-migration",
  "current": ["orders-api", "orders-db", "invoice-job"],
  "target": ["orders-svc", "orders-v2-db"],
  "seams": ["/v1/orders route", "orders queue topic"],
  "phases": [
    {"phase": 1, "traffic": "1%", "exit_gate": "no P1 mismatch for 7 days", "rollback": "route back to legacy"}
  ],
  "parity": {"cases": 412, "mismatches": 3, "accepted": 3, "owner": "orders"},
  "data": {"strategy": "CDC + backfill", "verification": "row count and checksum"},
  "risks": ["legacy auth undocumented", "shared reporting database"],
  "decommission": {"date": "2027-03-31", "retention": "7 years"}
}
```

## Checklist

- [ ] Current-state inventory complete.
- [ ] Target and non-goals written.
- [ ] Seams and anti-corruption layer identified.
- [ ] Parity harness covers critical and edge cases.
- [ ] Mismatch budget agreed with business owners.
- [ ] Data migration strategy and verification defined.
- [ ] Phases have traffic percentages and exit gates.
- [ ] Rollback tested for each phase.
- [ ] Observability covers both paths.
- [ ] Decommission and retention plan approved.

## Related skills

- `automated-refactoring-execution` for behavior-preserving code changes.
- `database-schema-migration-generation` for expand-contract data changes.
- `test-driven-verification-loop` for parity and characterization tests.
- `api-contract-validation` for consumer compatibility during cutover.
