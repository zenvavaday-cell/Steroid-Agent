---
name: slo-error-budget-management
description: Defines SLIs, SLOs, and error budgets, and turns burn rates into release and reliability actions. Use for SRE reviews, incident policy, and service ownership.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# SLO Error Budget Management

## Overview

An SLO is a promise about user-visible reliability. The error budget is the amount of unreliability the promise allows. Burn rate turns the budget into an actionable signal: how fast are we spending it, and should we stop shipping or invest in reliability?

Good SLOs are few, measured from real user experience, and owned by a service team. A dashboard with 40 SLOs is a dashboard nobody uses.

## When to use

- Defining reliability targets for a new or existing service.
- Setting release and freeze policies.
- Alerting on user-facing degradation instead of raw CPU.
- Reviewing reliability after an incident or a bad quarter.
- Prioritizing reliability work against feature work.

Do not use for internal batch jobs with no user-facing contract unless freshness is the SLO.

## Workflow

### 1. Choose the SLI

An SLI is a ratio of good events to valid events. Define the population, the good condition, and the measurement point.

| Service | SLI | Good | Valid |
| --- | --- | --- | --- |
| Checkout API | Availability | Non-5xx responses | All requests |
| Checkout API | Latency | p95 < 300 ms | All requests |
| Search | Freshness | Index lag < 5 min | All minutes |
| Billing | Correctness | Reconciled invoices | All invoices |

Measure at the user boundary, not inside the service. A load balancer or edge metric is often better than an application counter.

### 2. Set the SLO and window

Choose a target that reflects user expectations and the cost of reliability. Use a rolling window, typically 28 or 30 days.

```text
SLO: 99.9% of checkout requests succeed over 30 days
Error budget: 0.1% of 10,000,000 requests = 10,000 bad requests
```

A 100% target is usually wrong. It leaves no room for change and forces teams to hide incidents.

### 3. Instrument and validate

Emit counters or span metrics with consistent labels. Validate that the denominator includes failures and that retries do not double count.

```promql
sum(rate(http_requests_total{service="checkout",code!~"5.."}[5m]))
/
sum(rate(http_requests_total{service="checkout"}[5m]))
```

### 4. Compute burn rate

Burn rate is the rate of budget consumption relative to the SLO.

```text
burn_rate = error_rate / (1 - SLO)
```

A burn rate of 1 spends the entire 30-day budget in 30 days. A burn rate of 14.4 spends 2% of the budget in one hour.

### 5. Alert on multiwindow burn

Use a fast burn for pages and a slow burn for tickets. A common pattern:

| Window | Burn | Action |
| --- | --- | --- |
| 1h + 5m | 14.4x | Page |
| 6h + 30m | 6x | Page |
| 3d + 6h | 1x | Ticket |
| 30d | budget exhausted | Freeze releases |

```promql
(
  sum(rate(http_requests_total{service="checkout",code=~"5.."}[1h]))
  /
  sum(rate(http_requests_total{service="checkout"}[1h]))
) > (14.4 * 0.001)
```

### 6. Define the policy

Write down what happens at each budget level before you need it.

- Budget healthy: ship normally.
- Budget below 25%: require a reliability review for risky changes.
- Budget exhausted: freeze feature releases until the budget recovers or an exception is approved.
- Incident: burn rate and customer impact determine severity.

### 7. Review monthly

Review SLO attainment, burn events, incident overlap, and exceptions. Adjust targets only with evidence and owner agreement. A target lowered after every bad month is not a target.

## Validation

| Gate | Pass criteria |
| --- | --- |
| SLI definition | Numerator, denominator, and measurement point documented |
| Data quality | No double counting, retries handled, gaps excluded |
| Target | Justified by user expectations and cost |
| Alerts | Multiwindow burn alerts fire in a test |
| Policy | Release and freeze rules approved by engineering and product |
| Ownership | Each SLO has a service owner and a review cadence |

## Gotchas

- An SLO measured from synthetic probes can miss real user failures.
- Retries can inflate the numerator and hide failures. Count the original request.
- Averages hide tail latency. Use a percentile or a threshold SLI.
- A 99.99% target on a low-traffic service creates noisy alerts and little signal.
- Maintenance windows and planned downtime need explicit treatment.
- Error budget policy without executive support is ignored under deadline pressure.
- Too many SLOs dilute ownership. Start with one or two per service.
- A dependency's outage burns your budget. Decide whether to exclude it and document why.
- Changing the measurement point can reset the budget. Version the SLI.
- A burn alert that fires for a single bad tenant may be correct or may need a segmentation review.
- An error budget is not a spending target. Do not deliberately burn it.
- If the budget is never exhausted, the target may be too loose or the service too simple.

## Output contract

```json
{
  "service": "checkout",
  "slo": {
    "name": "availability",
    "target": 0.999,
    "window_days": 30,
    "sli": "non-5xx / all requests at the edge"
  },
  "budget": {"total_events": 10000000, "allowed_bad": 10000, "consumed": 3200, "remaining_pct": 68},
  "burn": {"1h": 2.1, "6h": 1.4, "3d": 0.9},
  "alerts": [
    {"window": "1h", "threshold": 14.4, "action": "page"},
    {"window": "3d", "threshold": 1.0, "action": "ticket"}
  ],
  "policy": {"freeze_below_pct": 0, "review_below_pct": 25},
  "owner": "checkout-team"
}
```

## Checklist

- [ ] User-facing SLI defined with numerator and denominator.
- [ ] Measurement point and data source validated.
- [ ] SLO target and window justified.
- [ ] Error budget calculated.
- [ ] Burn rate queries implemented.
- [ ] Multiwindow alerts tested.
- [ ] Release and freeze policy approved.
- [ ] Owner and review cadence assigned.
- [ ] Monthly review scheduled.
- [ ] Exclusions and maintenance windows documented.

## Related skills

- `incident-postmortem-generation` for learning from budget burn.
- `distributed-trace-analysis` for diagnosing latency SLO misses.
- `agent-observability-tracing` for agent-specific reliability signals.
- `ci-cd-failure-diagnosis` for release-related availability drops.
