---
name: customer-churn-analysis
description: Diagnoses churn drivers with cohorts, survival analysis, and actionable save plays. Use for retention strategy and customer success.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: business-ops
---

# Customer Churn Analysis

## Overview

Churn is a rate, a cohort pattern, and a set of reasons. A single monthly churn number hides whether the problem is acquisition quality, onboarding, product gaps, price, or a specific segment. The useful analysis separates voluntary from involuntary churn, measures survival by cohort, and identifies the drivers that a team can act on.

The output is not a dashboard. It is a prioritized set of interventions with expected impact and an owner.

## When to use

- Churn is rising or above plan.
- Retention differs sharply by cohort, segment, or channel.
- Preparing a board or investor retention discussion.
- Designing a save or win-back program.
- Evaluating the impact of a product or pricing change.
- Setting customer success coverage models.

Do not attribute churn to a single survey answer. Combine behavior, cohort, and interview evidence.

## Workflow

### 1. Define churn precisely

Specify the unit (customer, account, logo, revenue), the event (cancellation, non-renewal, downgrade), and the window. Logo churn and revenue churn are different metrics.

```text
unit: paid account
event: subscription canceled or expired without renewal
window: 30-day grace period
exclusions: fraud, duplicate accounts, internal test accounts
```

### 2. Build the cohort table

Group by signup month, plan, channel, and segment. Track retention at 1, 3, 6, 12, and 24 months.

```sql
SELECT
  date_trunc('month', started_at) AS cohort,
  date_diff('month', started_at, canceled_at) AS tenure_months,
  count(*) AS customers
FROM subscriptions
WHERE canceled_at IS NOT NULL OR status = 'active'
GROUP BY 1, 2
ORDER BY 1, 2;
```

### 3. Measure survival

Use Kaplan-Meier for time-to-churn and Cox regression for driver effects. Censoring matters: active customers have not churned yet.

```python
from lifelines import KaplanMeierFitter

kmf = KaplanMeierFitter()
kmf.fit(durations=df["tenure_months"], event_observed=df["churned"])
print(kmf.survival_function_.head())
print(kmf.median_survival_time_)
```

### 4. Segment the churn

Break down by plan, channel, geography, company size, onboarding completion, feature adoption, and support experience. Look for the worst-performing segment, not only the average.

| Segment | Customers | 12-month retention | Churn reason |
| --- | --- | --- | --- |
| Self-serve, no onboarding call | 1,200 | 54% | Never activated |
| Self-serve, onboarding call | 800 | 78% | Value realized |
| Mid-market, low seats | 300 | 66% | Price per seat |
| Enterprise | 90 | 94% | Contractual |

### 5. Distinguish voluntary and involuntary

Involuntary churn is failed payments, expired cards, and dunning failures. It is often 20-40% of total churn and is cheaper to fix than product churn.

```text
voluntary: 68%
involuntary: 32% (failed payment, card expired, dunning exhausted)
```

### 6. Find leading indicators

Compare churned and retained customers in the 30-60 days before churn: login frequency, feature adoption, support tickets, usage decline, invoice disputes, champion departure.

```python
from sklearn.linear_model import LogisticRegression

features = ["logins_30d", "features_used", "support_tickets", "days_since_login"]
model = LogisticRegression(max_iter=1000).fit(X_train[features], y_train)
for name, coef in zip(features, model.coef_[0]):
    print(name, round(coef, 3))
```

Correlation is not causation. Validate with interviews and, where possible, an intervention test.

### 7. Estimate impact of interventions

For each candidate intervention, estimate the affected population, the expected lift, and the cost. Prioritize by net retained revenue.

```python
def retained_revenue(accounts, arpu, months, lift):
    return accounts * arpu * months * lift
```

### 8. Close the loop

Interview churned customers, review support transcripts, and share findings with product, sales, and success. Assign owners and track the retention metric after each change.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Definition | Unit, event, window, and exclusions documented |
| Cohorts | Retention measured by cohort and segment |
| Survival | Censoring handled correctly |
| Split | Voluntary and involuntary separated |
| Drivers | Leading indicators validated |
| Economics | Intervention impact and cost estimated |
| Ownership | Each action has an owner and a metric |
| Monitoring | Retention tracked after the change |

## Gotchas

- Logo churn can fall while revenue churn rises if small customers leave and large ones downgrade.
- A 30-day grace period changes the churn date. Be consistent.
- Active customers are censored, not retained forever.
- Survivorship bias makes early cohorts look better if weak customers already left.
- Correlation between low usage and churn does not prove that increasing usage prevents it.
- Involuntary churn is often misclassified as voluntary in CRM data.
- A save offer can retain a customer who would have stayed anyway. Measure incrementality.
- Segment sizes matter. A 40% churn rate on 20 accounts is not the top priority.
- Survey respondents are not representative of all churned customers.
- Seasonal churn can look like a trend. Compare year over year.
- Discounting to save a customer can train the base to threaten cancellation.
- A retention fix that raises support cost can be net negative.

## Output contract

```json
{
  "period": "2026-01/2026-11",
  "definition": {"unit": "paid account", "event": "canceled or expired", "window_days": 30},
  "churn": {"logo_rate": 0.021, "revenue_rate": 0.014, "voluntary": 0.68, "involuntary": 0.32},
  "cohorts": [
    {"cohort": "2026-01", "m1": 0.91, "m3": 0.82, "m6": 0.74, "m12": 0.66}
  ],
  "worst_segment": {"name": "self-serve no onboarding", "customers": 1200, "m12": 0.54},
  "drivers": [
    {"indicator": "no onboarding call", "effect": "2.4x churn risk"},
    {"indicator": "support ticket unresolved > 7d", "effect": "1.9x churn risk"}
  ],
  "interventions": [
    {"action": "mandatory onboarding call for new SMB", "accounts": 1200, "expected_lift": 0.12, "owner": "success", "metric": "m3 retention"}
  ],
  "involuntary_actions": ["retry schedule", "pre-dunning email", "card updater"]
}
```

## Checklist

- [ ] Churn definition fixed and documented.
- [ ] Cohort table built.
- [ ] Survival analysis with censoring.
- [ ] Segments compared.
- [ ] Voluntary and involuntary split.
- [ ] Leading indicators identified and validated.
- [ ] Intervention impact and cost estimated.
- [ ] Owners and metrics assigned.
- [ ] Churned customers interviewed.
- [ ] Retention tracked after changes.

## Related skills

- `pricing-strategy-analysis` for price-driven churn.
- `kpi-dashboard-design` for retention reporting.
- `analytics-experiment-design` for testing save offers.
- `sales-pipeline-forecasting` for renewal forecasting.
