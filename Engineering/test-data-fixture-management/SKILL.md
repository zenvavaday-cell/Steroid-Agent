---
name: test-data-fixture-management
description: Designs deterministic, privacy-safe test data and fixtures with seeding, isolation, and refresh rules. Use for integration tests and unstable test environments.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Test Data Fixture Management

## Overview

Flaky tests often fail because the data changed, not because the code changed. Shared databases, auto-increment IDs, wall-clock time, and production snapshots make tests order-dependent and hard to reproduce.

Good fixtures are deterministic, isolated, minimal, and free of real personal data. A test should create the data it needs, assert on stable identifiers, and clean up without relying on another test.

## When to use

- Integration tests share a database or object store.
- Tests fail only when run in a different order or in parallel.
- A fixture contains production data or secrets.
- A schema change breaks dozens of fixtures.
- Tests depend on the current date, random values, or auto-increment IDs.

Do not use for pure unit tests with no external state. Use `automated-unit-test-generation` for those.

## Workflow

### 1. Inventory data dependencies

For each test suite, list the tables, files, queues, and external services it touches. Record the minimum rows and fields required.

| Suite | Tables | Rows | External |
| --- | --- | --- | --- |
| checkout | orders, customers, payments | 3 customers, 5 orders | payment stub |
| reporting | orders, refunds | 100 orders | object store |

### 2. Choose a data strategy

| Strategy | Use when | Tradeoff |
| --- | --- | --- |
| Factories | Need small, varied objects | Code maintenance |
| Static fixtures | Stable reference data | Can drift from schema |
| Seeded database | Integration tests | Slower setup |
| Testcontainers | Real database behavior | Docker dependency |
| Synthetic generator | Large or privacy-sensitive sets | Utility validation needed |
| Anonymized production | Realistic distributions | Re-identification risk |

Prefer factories and synthetic data. Production dumps are a last resort and need a documented masking process.

### 3. Make data deterministic

- Seed random generators.
- Freeze the clock or inject a clock interface.
- Use fixed IDs or UUIDs generated from a seed.
- Sort query results before comparison.
- Avoid auto-increment values in assertions.
- Pin locale, timezone, and currency.

```python
import random
from datetime import datetime, timezone
from uuid import UUID

def seeded_uuid(seed: str, name: str) -> UUID:
    return UUID(bytes=__import__("hashlib").sha256(f"{seed}:{name}".encode()).digest()[:16])

random.seed(42)
FIXED_NOW = datetime(2026, 12, 1, 12, 0, tzinfo=timezone.utc)
```

### 4. Isolate each test

Use one of these, in order of preference:

1. A transaction that rolls back after each test.
2. A unique schema or database per worker.
3. A container per suite with a fresh volume.
4. Unique tenant or prefix keys in a shared store.

Never rely on test order. Tests must pass when run alone or shuffled.

```python
import pytest

@pytest.fixture
def db(conn):
    tx = conn.begin()
    try:
        yield conn
    finally:
        tx.rollback()
```

### 5. Manage the fixture lifecycle

Define who creates, refreshes, and deletes each fixture. Use migrations to build the schema, not a hand-edited dump. Version static fixtures with the code and validate them in CI.

```sql
-- Minimal seed with stable keys
INSERT INTO customers (id, name, country)
VALUES ('cust-001', 'Test Customer', 'US')
ON CONFLICT (id) DO NOTHING;
```

### 6. Protect privacy

- Never copy production PII into a test environment without masking.
- Replace names, emails, phone numbers, and addresses with synthetic values.
- Rotate or remove secrets from fixtures.
- Restrict access to test data stores.
- Log data provenance for audit.

### 7. Validate fixtures

Add a test that loads every fixture and asserts the schema. Run the suite in random order and in parallel. Fail CI if a fixture contains a production hostname, secret pattern, or unmasked email.

### 8. Refresh and retire

Static fixtures drift. Review them when the schema changes. Delete fixtures for removed features. Keep the dataset small enough that setup time stays within the test budget.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Determinism | Same result across runs and machines |
| Isolation | Tests pass alone, shuffled, and in parallel |
| Privacy | No production PII or secrets in fixtures |
| Schema | Fixtures load against the current migration head |
| Speed | Setup fits the suite budget |
| Drift | Fixture validation runs in CI |

## Gotchas

- A shared database makes tests order-dependent even when each test cleans up.
- Truncating tables between tests can break parallel workers. Use schemas or transactions.
- Auto-increment IDs change when tests run in parallel. Do not assert on them.
- `now()` in a query makes the test time-dependent. Inject a clock.
- Random data without a seed produces irreproducible failures.
- Fixtures that include every column break on every schema change. Include only what the test needs.
- Production snapshots can contain PII, secrets, and customer data. Mask or synthesize.
- A fixture that is too large slows every test and hides the relevant rows.
- Cleanup failures leak state into the next run. Use transactions or fresh containers.
- JSON and YAML fixture ordering can change output. Sort keys.
- Local timezone differences change date boundaries. Pin UTC.
- A passing suite on one machine is not proof of determinism. Run it in CI on a clean checkout.

## Output contract

```json
{
  "suite": "checkout-integration",
  "strategy": "factories + transaction rollback",
  "fixtures": [
    {"name": "customer", "rows": 3, "ids": ["cust-001", "cust-002", "cust-003"]},
    {"name": "order", "rows": 5, "ids": ["ord-001", "ord-002"]}
  ],
  "determinism": {"seed": 42, "clock": "2026-12-01T12:00:00Z", "timezone": "UTC"},
  "isolation": "per-test transaction",
  "privacy": {"synthetic": true, "pii_scan": "pass", "secrets_scan": "pass"},
  "validation": {"shuffle": "pass", "parallel": "pass", "schema_head": "pass"}
}
```

## Checklist

- [ ] Data dependencies inventoried.
- [ ] Strategy chosen and documented.
- [ ] Randomness and clock controlled.
- [ ] IDs stable and assertions avoid auto-increment.
- [ ] Tests isolated by transaction, schema, or container.
- [ ] Fixtures versioned with the code.
- [ ] PII and secrets removed or masked.
- [ ] Fixtures validated against schema head.
- [ ] Suite passes shuffled and in parallel.
- [ ] Refresh and retirement process defined.

## Related skills

- `automated-unit-test-generation` for tests without external state.
- `flaky-test-detection` for diagnosing order and timing failures.
- `database-schema-migration-generation` for fixture-compatible schema changes.
- `secrets-scanning-remediation` for scanning fixtures and snapshots.
