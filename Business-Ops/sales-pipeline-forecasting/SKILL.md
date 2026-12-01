---
name: sales-pipeline-forecasting
description: Forecasts pipeline coverage and revenue with stage probabilities, seasonality, and risk adjustments. Use for sales operations and planning.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: business-ops
---

# Sales Pipeline Forecasting

## Overview

A pipeline forecast converts opportunities into an expected revenue number with a range. It is not the sum of the pipeline times a single probability. It is a model of stage conversion, velocity, deal age, seasonality, and rep behavior, with a bias correction based on historical accuracy.

The forecast should be reproducible, explainable, and honest about uncertainty. A single number without a range invites overcommitment.

## When to use

- Weekly or monthly revenue forecasting.
- Quarterly commit and board reporting.
- Capacity and hiring planning.
- Diagnosing why the pipeline is not converting.
- Evaluating a change to the sales process or territories.
- Preparing a scenario plan for a downturn.

Do not use the sales team's self-reported commit as the only forecast. Compare it to a model.

## Workflow

### 1. Define the forecast scope and horizon

Specify the segment, region, product, and period. Separate new business, expansion, and renewals.

```text
scope: new business, North America, mid-market
horizon: quarter ending 2027-03-31
snapshot: 2027-01-15 pipeline
```

### 2. Clean the pipeline

Deduplicate opportunities, remove test records, fix stage definitions, and exclude deals with no activity in 60 days. Confirm amounts, close dates, and owners.

```sql
SELECT stage, count(*) AS deals, sum(amount) AS pipeline
FROM opportunities
WHERE close_date BETWEEN '2027-01-01' AND '2027-03-31'
  AND is_active
  AND last_activity_at >= now() - interval '60 days'
GROUP BY stage
ORDER BY stage;
```

### 3. Calculate historical stage conversion

Use at least four quarters. Compute conversion from each stage to closed-won and the median days in stage.

| Stage | Deals | Won | Conversion | Median days |
| --- | --- | --- | --- | --- |
| Qualified | 420 | 71 | 16.9% | 64 |
| Discovery | 260 | 62 | 23.8% | 42 |
| Proposal | 150 | 54 | 36.0% | 21 |
| Negotiation | 80 | 48 | 60.0% | 11 |

### 4. Apply stage-weighted forecasting

Multiply each open opportunity by its historical conversion rate. Adjust for deal age: a deal sitting in Proposal for 60 days is not behaving like the median.

```python
def stage_forecast(deals, conversion, median_days):
    total = 0.0
    for d in deals:
        base = conversion[d["stage"]]
        aging = d["days_in_stage"] / median_days
        penalty = 1.0 if aging <= 1 else max(0.35, 1 - 0.25 * (aging - 1))
        total += d["amount"] * base * penalty
    return total
```

### 5. Add coverage and velocity checks

Pipeline coverage is pipeline divided by target. Coverage varies by segment and stage mix; 3x is a common heuristic, not a law.

```text
target: $4.0M
weighted pipeline: $3.2M
coverage: 3.4x raw, 0.8x weighted
```

Also check new pipeline created per week, win rate trend, and sales cycle length. A coverage ratio built on stale deals is false comfort.

### 6. Model seasonality and scenarios

Use historical seasonality by month and quarter. Build conservative, base, and upside scenarios with explicit assumptions.

| Scenario | Assumption | Forecast |
| --- | --- | --- |
| Conservative | win rate -10%, slip 20% of late-stage | $3.4M |
| Base | historical conversion, normal slip | $3.9M |
| Upside | win rate +5%, pull forward 10% | $4.4M |

### 7. Compare with the rep commit

Collect rep and manager commits. Compare to the model. Investigate large gaps: optimism, sandbagging, or a changed pipeline.

```python
def bias_adjust(commit, actual_history):
    errors = [a - c for c, a in actual_history]
    return sum(errors) / len(errors)
```

Apply a historical bias correction, but do not use it to override a real change in the pipeline.

### 8. Publish, review, and learn

Publish the forecast with a range, the assumptions, and the top deals that drive the number. Review actual vs forecast each period and update conversion rates. Track forecast accuracy as a metric.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Scope | Segment, region, and period defined |
| Data quality | Deduplicated, stage-valid, active deals only |
| Conversion | At least four quarters of history |
| Aging | Deal age penalty applied |
| Coverage | Raw and weighted coverage reported |
| Scenarios | Conservative, base, upside with assumptions |
| Bias | Commit vs model gap explained |
| Accuracy | Forecast error tracked over time |

## Gotchas

- Summing unweighted pipeline overstates the forecast, especially early stage.
- Stage conversion rates drift with territory, rep, and segment. Segment them.
- A deal can be in the same stage for months and still be counted as healthy.
- End-of-quarter pull-forward inflates the current quarter and starves the next.
- Rep commit is political. Compare to history and to the model.
- A few large deals can dominate the number. Show concentration risk.
- Pipeline coverage built on stale or duplicated deals is false comfort.
- Changing stage definitions mid-year breaks conversion history.
- Seasonality differs by region and product. Do not apply one curve everywhere.
- A forecast without a range hides uncertainty and invites overcommitment.
- Closed-won dates can be revised after the fact. Use the snapshot.
- Renewals and expansion have different dynamics. Forecast them separately.

## Output contract

```json
{
  "scope": "new business, NA mid-market, 2027-Q1",
  "snapshot": "2027-01-15",
  "pipeline": {"raw": 13600000, "weighted": 3200000, "deals": 240},
  "conversion": {"qualified": 0.169, "discovery": 0.238, "proposal": 0.36, "negotiation": 0.60},
  "forecast": {"conservative": 3400000, "base": 3900000, "upside": 4400000},
  "target": 4000000,
  "coverage": {"raw_x": 3.4, "weighted_x": 0.8},
  "top_deals": [{"account": "Acme", "amount": 450000, "stage": "negotiation", "risk": "legal review"}],
  "commit": {"reps": 4100000, "model_gap": 200000, "bias_adjustment": -150000},
  "accuracy": {"last_4q_mape": 0.09}
}
```

## Checklist

- [ ] Scope and horizon defined.
- [ ] Pipeline cleaned and deduplicated.
- [ ] Stage conversion computed from history.
- [ ] Deal-age penalty applied.
- [ ] Coverage reported raw and weighted.
- [ ] Seasonality and scenarios modeled.
- [ ] Rep commit compared and bias-adjusted.
- [ ] Concentration risk disclosed.
- [ ] Range and assumptions published.
- [ ] Forecast accuracy tracked.

## Related skills

- `customer-churn-analysis` for renewal and retention inputs.
- `board-report-preparation` for investor reporting.
- `pricing-strategy-analysis` for deal economics.
- `kpi-dashboard-design` for pipeline metrics.
