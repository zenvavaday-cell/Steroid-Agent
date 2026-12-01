---
name: pricing-strategy-analysis
description: Evaluates pricing models, willingness to pay, competitive anchors, and margin impact. Use for packaging and price-change decisions.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: business-ops
---

# Pricing Strategy Analysis

## Overview

Pricing is a margin decision, a positioning decision, and a customer-selection decision at the same time. A price change affects revenue, churn, acquisition, support load, and competitive response. Analyzing only the revenue line misses most of the effect.

The work is to establish willingness to pay, choose a metric that scales with value, package the offer, model the margin and churn impact, and plan a controlled rollout.

## When to use

- Launching a new product or tier.
- Changing list prices or discount policy.
- Redesigning packaging or the value metric.
- Responding to a competitor's price move.
- Evaluating enterprise or usage-based pricing.
- Preparing a board or investor pricing discussion.

Do not change prices on a hunch or a single competitor's public page. Test and model.

## Workflow

### 1. Define the objective and constraints

State what the change should achieve: revenue, margin, acquisition, retention, or positioning. Record constraints such as contracts, grandfathering, channel agreements, and regulatory rules.

| Objective | Metric | Constraint |
| --- | --- | --- |
| Grow net revenue | NRR | No increase for existing annual contracts |
| Improve margin | Gross margin % | Support cost per account |
| Move upmarket | ACV | Enterprise procurement cycle |

### 2. Segment the customer base

Price to value, not to a single average. Segment by usage, firm size, industry, geography, and willingness to pay.

| Segment | Share | Current ARPU | Value driver | Price sensitivity |
| --- | --- | --- | --- | --- |
| Self-serve SMB | 62% | $49 | Seats | High |
| Mid-market | 28% | $640 | Workflows | Medium |
| Enterprise | 10% | $4,800 | Compliance, SSO | Low |

### 3. Measure willingness to pay

Use multiple methods and triangulate:

- Van Westendorp price sensitivity survey.
- Conjoint analysis for feature and price tradeoffs.
- A/B price tests where legally and ethically appropriate.
- Win/loss interviews and sales-call recordings.
- Competitor and substitute price anchors.

```text
Van Westendorp ranges (SMB):
too cheap: < $19
bargain: $19-$39
acceptable: $39-$79
expensive: $79-$129
too expensive: > $129
```

### 4. Choose the value metric

The value metric should scale with the customer's benefit and be easy to understand and forecast.

| Metric | Good when | Risk |
| --- | --- | --- |
| Seats | Collaboration value scales with users | Discourages adoption |
| Usage (API calls, GB) | Consumption maps to value | Revenue volatility |
| Outcomes (orders, tickets) | Clear ROI | Hard to meter |
| Flat fee | Simple, predictable | Leaves value on the table |

### 5. Design packaging

Create tiers that map to segments and create a natural upgrade path. Use feature gates and limits deliberately, not arbitrarily.

| Tier | Target | Price | Includes | Limit |
| --- | --- | --- | --- | --- |
| Starter | SMB | $39/mo | Core | 5 seats |
| Growth | Mid-market | $399/mo | Automation, SSO | 50 seats |
| Enterprise | Enterprise | Custom | Compliance, SLA | Unlimited |

### 6. Model revenue and margin

Model the change under conservative, base, and aggressive scenarios. Include churn, downgrade, expansion, acquisition, and support cost.

```python
def net_revenue_impact(customers, arpu, price_change, churn_delta, mix_shift):
    new_arpu = arpu * (1 + price_change)
    retained = customers * (1 - churn_delta)
    return retained * new_arpu * (1 + mix_shift) - customers * arpu
```

Show the payback period and the break-even churn increase. A 10% price increase that raises churn by 12% can lose money.

### 7. Plan the rollout

Use a controlled test where possible: one segment, one region, or a holdout. Grandfather existing customers for a defined period. Prepare sales enablement, FAQ, and customer communication.

### 8. Monitor and adjust

Track conversion, churn, expansion, discount rate, and support tickets by cohort. Review after 30, 90, and 180 days. Reverse or adjust if the guardrails break.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Objective | Decision metric and constraints stated |
| Segmentation | Segments defined with value drivers |
| WTP | At least two methods triangulated |
| Metric | Value metric justified |
| Packaging | Tiers map to segments and upgrade path |
| Model | Revenue, margin, and churn scenarios |
| Break-even | Churn tolerance calculated |
| Rollout | Test or holdout with guardrails |
| Monitoring | Cohort metrics reviewed on schedule |

## Gotchas

- A price increase can raise revenue this quarter and destroy retention next year.
- Survey willingness to pay overstates actual purchase behavior.
- Competitor list prices are not transaction prices. Discounts are invisible.
- Grandfathering too long creates a two-tier cost structure and resentment.
- Usage-based pricing can produce bill shock and churn.
- Discount policy is part of pricing. Track it.
- A tier that is too complex slows sales and confuses customers.
- Raising prices without improving value invites churn in competitive markets.
- Channel partners may have price protection clauses.
- Currency and tax changes can erase a price increase.
- A/B price tests can be illegal or unethical for essential goods. Check.
- The model should include support and infrastructure cost, not only revenue.

## Output contract

```json
{
  "decision": "raise Growth tier from $299 to $399",
  "objective": "grow net revenue without increasing SMB churn",
  "segments": [{"name": "mid-market", "share": 0.28, "arpu": 640, "sensitivity": "medium"}],
  "wtp": {"method": ["van_westendorp", "win_loss"], "acceptable_range": [320, 460]},
  "value_metric": "active workflows",
  "scenarios": {
    "conservative": {"revenue_delta_pct": 4.1, "churn_delta_pp": 2.0},
    "base": {"revenue_delta_pct": 9.8, "churn_delta_pp": 1.1},
    "aggressive": {"revenue_delta_pct": 14.2, "churn_delta_pp": 0.4}
  },
  "break_even_churn_pp": 4.6,
  "rollout": {"type": "segment holdout", "duration_days": 90, "grandfather_months": 6},
  "guardrails": ["monthly churn", "discount rate", "support tickets"],
  "owner": "pricing-committee"
}
```

## Checklist

- [ ] Objective and constraints defined.
- [ ] Customer segments and value drivers mapped.
- [ ] Willingness to pay triangulated.
- [ ] Value metric chosen and justified.
- [ ] Packaging and upgrade path designed.
- [ ] Revenue and margin scenarios modeled.
- [ ] Break-even churn calculated.
- [ ] Rollout and guardrails planned.
- [ ] Sales and support enablement prepared.
- [ ] Cohort monitoring scheduled.

## Related skills

- `customer-churn-analysis` for retention impact.
- `budget-variance-analysis` for margin tracking.
- `kpi-dashboard-design` for pricing metrics.
- `sales-pipeline-forecasting` for revenue planning.
