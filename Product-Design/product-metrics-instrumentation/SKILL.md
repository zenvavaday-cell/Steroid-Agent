---
name: product-metrics-instrumentation
description: Defines events, funnels, and guardrail metrics with a tracking plan and validation. Use for analytics implementation and experiment readiness.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: product-design
---

# Product Metrics Instrumentation

## Overview

Instrumentation is the contract between product behavior and analytics. If events are missing, misnamed, duplicated, or fired at the wrong time, every downstream metric, experiment, and dashboard is wrong. The work is to define a tracking plan, implement it consistently, and validate it before anyone trusts the numbers.

A tracking plan is a reviewed artifact, not a spreadsheet that lives in a developer's head.

## When to use

- Launching a new feature or flow that needs measurement.
- Preparing an A/B test or a funnel analysis.
- Rebuilding an analytics stack or migrating vendors.
- Investigating why a metric does not match expectations.
- Adding guardrail metrics for reliability or cost.
- Onboarding a new product team to analytics conventions.

Do not instrument "everything" without a question. Events without consumers become maintenance debt.

## Workflow

### 1. Start from decisions

For each metric, name the decision it supports and the owner. If there is no decision, do not add the event.

| Metric | Decision | Owner |
| --- | --- | --- |
| Activation rate | Improve onboarding | Product |
| Checkout conversion | Reduce drop-off | Checkout |
| Support contacts | Improve self-serve | Support |

### 2. Write the tracking plan

Define every event, property, type, allowed values, trigger, and owner. Specify the identity model and the sources.

```yaml
events:
  - name: checkout_started
    description: User enters the checkout flow
    trigger: screen view after cart confirm
    properties:
      cart_value: {type: number, required: true}
      currency: {type: string, enum: [USD, EUR, GBP]}
      item_count: {type: integer, required: true}
    identity: user_id, anonymous_id
    owner: checkout
```

Use a naming convention: `object_action` in past tense (`order_completed`), snake_case, no version numbers in the name.

### 3. Define the identity model

Decide how anonymous and authenticated identities merge. A user who starts anonymously and signs in must not appear as two users in the funnel.

```text
anonymous_id: cookie or device ID
user_id: authenticated ID
merge: on sign-in, alias anonymous_id to user_id
```

Document the reset behavior for logout and shared devices.

### 4. Define funnels and guardrails

Write the exact event sequence, the window, and the filters. Guardrails catch harm: latency, error rate, support contacts, refunds, unsubscribes.

```sql
-- Activation funnel within 7 days of signup
WITH signups AS (
  SELECT user_id, min(ts) AS signup_at
  FROM events WHERE name = 'account_created' GROUP BY 1
)
SELECT
  count(DISTINCT s.user_id) AS signups,
  count(DISTINCT CASE WHEN e.name = 'project_created' THEN e.user_id END) AS activated
FROM signups s
LEFT JOIN events e
  ON e.user_id = s.user_id
 AND e.ts BETWEEN s.signup_at AND s.signup_at + interval '7 days'
 AND e.name = 'project_created';
```

### 5. Implement consistently

Use a typed SDK wrapper, not raw calls scattered across the codebase. Centralize event names and property schemas so typos fail the build.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CheckoutStarted:
    cart_value: float
    currency: str
    item_count: int
    name = "checkout_started"

def track(event):
    validate(event)
    client.capture(distinct_id=current_user_id, event=event.name, properties=event.__dict__)
```

### 6. Validate before launch

- Unit tests assert each event fires with required properties.
- Staging traffic confirms the sequence.
- Compare client and server events for the same action.
- Check deduplication and retry behavior.
- Verify identity merge and logout reset.
- Confirm timestamps and time zones.

```python
def test_checkout_started_requires_cart_value():
    with pytest.raises(ValidationError):
        track(CheckoutStarted(cart_value=None, currency="USD", item_count=1))
```

### 7. Monitor data quality

Track event volume, schema violations, null rates, duplicate rates, and pipeline latency. Alert on a drop or a spike. A silent instrumentation break can invalidate weeks of experiments.

### 8. Document and govern

Publish the tracking plan, keep it versioned, and require review for changes. Deprecate events with a migration plan. Record the owner and the consumers for every event.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Decision link | Each metric supports a named decision |
| Schema | Events and properties typed and validated |
| Naming | Consistent convention across the product |
| Identity | Anonymous-to-user merge and reset tested |
| Funnels | Sequence, window, and filters documented |
| Tests | Unit and staging validation pass |
| Monitoring | Volume and schema alerts active |
| Governance | Tracking plan versioned and reviewed |

## Gotchas

- An event fired on page load measures impressions, not intent.
- Client-side events can be lost to ad blockers and offline states. Mirror critical events server-side.
- Identity merge errors make funnels look broken and inflate new-user counts.
- Event names with versions (`signup_v2`) fragment history. Use one name and version the properties.
- Tracking everything creates schema debt and slows the app.
- A funnel without a time window mixes cohorts and overstates conversion.
- Retries can double count purchases and revenue. Deduplicate by event ID.
- Time zone mismatches shift daily boundaries and break comparisons.
- Bot traffic inflates top-of-funnel events. Filter known bots.
- A property that is sometimes a string and sometimes a number breaks aggregation.
- Removing an event breaks dashboards silently. Deprecate with a notice.
- Instrumentation changes need the same review as code changes.

## Output contract

```json
{
  "feature": "checkout-v2",
  "owner": "checkout",
  "identity": {"anonymous": "anonymous_id", "user": "user_id", "merge": "alias on sign-in", "reset": "logout clears anonymous_id"},
  "events": [
    {
      "name": "checkout_started",
      "trigger": "screen view after cart confirm",
      "properties": {"cart_value": "number", "currency": "enum", "item_count": "integer"},
      "required": ["cart_value", "currency", "item_count"],
      "consumers": ["funnel_checkout", "experiment_checkout_v2"]
    }
  ],
  "funnel": {"steps": ["cart_viewed", "checkout_started", "payment_submitted", "order_completed"], "window_days": 1},
  "guardrails": ["payment_error_rate", "p95_latency", "support_contacts"],
  "validation": {"unit_tests": "pass", "staging": "pass", "dedupe": "pass", "identity_merge": "pass"},
  "monitoring": {"volume_alert": "-30% day over day", "schema_alert": true}
}
```

## Checklist

- [ ] Metrics linked to decisions and owners.
- [ ] Tracking plan written with types and enums.
- [ ] Naming convention applied.
- [ ] Identity merge and reset defined and tested.
- [ ] Funnels specify sequence, window, and filters.
- [ ] Guardrail metrics defined.
- [ ] Typed SDK wrapper used.
- [ ] Unit and staging validation pass.
- [ ] Volume and schema monitoring active.
- [ ] Tracking plan versioned and reviewed.

## Related skills

- `analytics-experiment-design` for using the metrics in tests.
- `kpi-dashboard-design` for metric definitions and layout.
- `data-contract-enforcement` for analytics pipeline contracts.
- `usability-test-analysis` for qualitative validation.
