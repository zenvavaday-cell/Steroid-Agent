---
name: ml-model-monitoring
description: Monitors production models for data drift, concept drift, performance decay, and bias, with alert thresholds and retraining triggers. Use for MLOps and model risk.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# ML Model Monitoring

## Overview

A model that passed offline evaluation can still fail in production. Inputs drift, labels arrive late, upstream pipelines change, and the population shifts. Monitoring detects these changes before they become business losses.

Effective monitoring covers four layers: service health, input data quality, distribution drift, and outcome performance. Each alert needs a threshold, an owner, and a documented action.

## When to use

- A model serves production predictions.
- Labels are delayed and performance cannot be measured immediately.
- A model influences decisions about people, credit, or safety.
- Retraining is periodic and needs an evidence-based trigger.
- An upstream feature source changes.
- Auditing model risk or preparing a model card update.

Do not rely on a single drift score. Drift is not the same as harm.

## Workflow

### 1. Inventory what to monitor

For each model, record the prediction endpoint, feature sources, label source, decision use, owner, and risk tier.

| Layer | Metrics |
| --- | --- |
| Service | Latency, error rate, throughput, timeout rate |
| Input | Null rate, range, schema, cardinality, freshness |
| Drift | PSI, KS, Jensen-Shannon, embedding distance |
| Performance | AUC, precision, recall, calibration, business KPI |
| Fairness | Selection rate, TPR, FPR by protected group |
| Cost | Inference spend, downstream cost |

### 2. Define the reference distribution

Choose a training or a recent stable window as the baseline. Version it. A reference that silently updates every day hides gradual drift.

### 3. Monitor input quality first

Broken features cause most production failures. Check schema, nulls, ranges, and freshness before sophisticated drift metrics.

```python
def input_health(df, spec):
    issues = []
    for col, rules in spec.items():
        if rules.get("required") and df[col].isna().any():
            issues.append(f"{col}: nulls present")
        if "min" in rules and (df[col] < rules["min"]).any():
            issues.append(f"{col}: below min")
        if "max" in rules and (df[col] > rules["max"]).any():
            issues.append(f"{col}: above max")
    return issues
```

### 4. Measure drift

| Metric | Use | Note |
| --- | --- | --- |
| PSI | Binned numeric or categorical | > 0.2 often signals major shift |
| KS | Continuous distributions | Sensitive to sample size |
| Jensen-Shannon | Categorical | Bounded, symmetric |
| Chi-square | Categorical | Needs adequate counts |
| Embedding distance | Text and images | Use a fixed reference encoder |

Drift scores are diagnostics, not decisions. Correlate with performance and business metrics.

```python
import numpy as np

def psi(expected, actual, bins=10):
    breakpoints = np.quantile(expected, np.linspace(0, 1, bins + 1))
    e = np.histogram(expected, breakpoints)[0] / len(expected)
    a = np.histogram(actual, breakpoints)[0] / len(actual)
    e = np.clip(e, 1e-6, None)
    a = np.clip(a, 1e-6, None)
    return float(np.sum((a - e) * np.log(a / e)))
```

### 5. Handle delayed labels

When labels arrive late, monitor proxies: prediction distribution, confidence, approval rates, and downstream outcomes. Backfill true performance when labels land and compare.

### 6. Monitor performance and fairness by slice

Track the metric the model was built for and the business KPI it influences. Break results down by segment and protected group. A stable average can hide a failing subgroup.

### 7. Set thresholds and actions

| Signal | Warning | Critical | Action |
| --- | --- | --- | --- |
| PSI on top feature | 0.1 | 0.25 | Investigate feature source |
| AUC drop | 3 points | 7 points | Review retraining |
| Null rate | 1% | 5% | Page data owner |
| Calibration error | 0.03 | 0.08 | Recalibrate |
| Fairness gap | 5 points | 10 points | Escalate to model risk |

Every alert needs an owner and a runbook. An alert with no action is noise.

### 8. Trigger retraining and document

Retrain on a schedule or when drift plus performance evidence crosses the gate. Version the retrained model, re-run evaluation, and update the model card. Record why the retrain happened.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Coverage | Service, input, drift, performance, and fairness monitored |
| Baseline | Reference window versioned and stable |
| Freshness | Metrics updated within the expected label delay |
| Thresholds | Warning and critical levels with owners |
| Actions | Every alert links to a runbook |
| Slices | Performance and fairness reported by segment |
| Retraining | Trigger and evidence recorded |
| Audit | Monitoring history retained |

## Gotchas

- Drift without performance impact is not automatically a problem.
- A stable average can hide a collapsing subgroup.
- PSI is sensitive to binning and sample size. Fix the method.
- Label delay makes recent performance invisible. Use proxies and backfill.
- Monitoring the model but not the upstream pipeline misses the most common failure.
- Reference windows that update automatically hide slow drift.
- Alert thresholds copied from a blog post do not fit your base rates.
- Fairness metrics need a defined protected group and legal review.
- A model can be accurate and badly calibrated, causing wrong threshold decisions.
- Prediction distribution shifts can be caused by a new marketing channel, not a broken model.
- Retraining on drifted data can bake in the drift. Validate the new data first.
- Monitoring dashboards without on-call ownership are decoration.

## Output contract

```json
{
  "model": "churn-v4",
  "endpoint": "predict/churn",
  "risk_tier": "high",
  "reference_window": "2026-09-01/2026-10-01",
  "window": "2026-12-01",
  "service": {"latency_p95_ms": 84, "error_rate": 0.002},
  "input": {"null_rate": 0.004, "schema": "pass", "freshness_minutes": 12},
  "drift": {"psi_top_feature": 0.18, "js_category": 0.06, "status": "warning"},
  "performance": {"auc": 0.79, "baseline_auc": 0.82, "label_coverage": 0.71},
  "fairness": {"group_a_tpr": 0.74, "group_b_tpr": 0.68, "gap": 0.06},
  "alerts": [{"signal": "psi_top_feature", "level": "warning", "owner": "ml-oncall"}],
  "action": "investigate feature pipeline; retrain if AUC drops below 0.78"
}
```

## Checklist

- [ ] Model inventory with owner, use, and risk tier.
- [ ] Reference distribution versioned.
- [ ] Input quality checks active.
- [ ] Drift metrics defined per feature type.
- [ ] Delayed labels handled with proxies.
- [ ] Performance and business KPI monitored.
- [ ] Fairness monitored by protected group.
- [ ] Thresholds, owners, and runbooks set.
- [ ] Retraining trigger defined and documented.
- [ ] Monitoring history retained for audit.

## Related skills

- `model-evaluation-benchmarking` for offline gates.
- `model-card-generation` for documenting limitations and monitoring.
- `data-quality-profiling` for upstream data checks.
- `transaction-anomaly-flagging` for alert triage patterns.
