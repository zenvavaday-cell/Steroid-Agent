---
name: analytics-experiment-design
description: Designs A/B and switchback experiments with power, randomization, guardrails, and valid analysis plans. Use for product and marketing measurement.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# Analytics Experiment Design

## Overview

An experiment is a causal claim, and the design determines whether the claim is valid. Most failed experiments are not analysis failures; they are design failures: an underpowered sample, a contaminated control group, a metric that can be gamed, or a stopping rule chosen after peeking.

Design before launch: unit, assignment, metric, power, duration, guardrails, and analysis plan. Then run the test and report the pre-registered result.

## When to use

- Testing a product change, pricing change, or recommendation model.
- Measuring a marketing campaign or channel effect.
- Running a switchback test where user-level randomization is impossible.
- Validating a result that will drive a significant investment.
- Designing a holdout or geo test.

Do not use an experiment for a question that requires a long-term effect or a small population. Use quasi-experimental methods and state the assumptions.

## Workflow

### 1. Write the hypothesis and decision

State the change, the expected effect, the mechanism, and the decision the result will drive. A hypothesis without a decision produces analysis without a purpose.

```text
change: add a progress bar to onboarding
hypothesis: completion rises because uncertainty falls
decision: ship if completion rises >= 2 pp without harming activation quality
```

### 2. Choose the randomization unit

| Unit | Use when | Risk |
| --- | --- | --- |
| User | Most product tests | Spillover through sharing |
| Session | Short-term UI effects | Within-user contamination |
| Account / tenant | B2B features | Few clusters, low power |
| Geo / market | Marketing, pricing | Regional shocks |
| Time (switchback) | Marketplace, supply | Carryover between periods |
| Cluster | Network effects | Design effect reduces power |

Randomize at the level where the treatment is applied. Randomizing at a finer level than the treatment creates contamination.

### 3. Define metrics before launch

| Type | Example | Role |
| --- | --- | --- |
| Primary | 7-day retention | Decision metric |
| Secondary | Activation, revenue | Mechanism and tradeoffs |
| Guardrail | Latency, crash rate, refund rate | Must not regress |
| Diagnostic | Clicks, page views | Debugging only |

One primary metric. Multiple primary metrics multiply false positives unless you correct for them.

### 4. Compute power

Use the minimum detectable effect that matters, not the effect you hope for. Power depends on baseline rate, variance, alpha, power, and sample size.

```python
from math import ceil, sqrt
from statistics import NormalDist

def sample_per_arm(p1, mde, alpha=0.05, power=0.8):
    p2 = p1 + mde
    z_a = NormalDist().inv_cdf(1 - alpha / 2)
    z_b = NormalDist().inv_cdf(power)
    p_bar = (p1 + p2) / 2
    n = ((z_a * sqrt(2 * p_bar * (1 - p_bar)) + z_b * sqrt(p1 * (1 - p1) + p2 * (1 - p2))) ** 2) / (mde ** 2)
    return ceil(n)
```

For a ratio metric, use the delta method or simulation. For clustered designs, inflate by the design effect.

### 5. Set the duration and stopping rule

Run for at least one full business cycle, typically one to two weeks, and long enough to reach the planned sample. Do not stop early on a significant result. Pre-register the analysis date.

If sequential testing is needed, use a method designed for it (group sequential, always-valid inference) rather than repeated naive tests.

### 6. Check randomization and sample ratio

Before analysis, verify the assignment ratio and covariate balance. A sample ratio mismatch often means a logging or assignment bug.

```python
from scipy.stats import chisquare

def srm_check(n_control, n_treatment, expected=0.5):
    total = n_control + n_treatment
    stat, p = chisquare([n_control, n_treatment], [total * expected, total * (1 - expected)])
    return {"p_value": p, "mismatch": p < 0.001}
```

### 7. Analyze with the pre-registered method

Estimate the effect with a confidence interval, not only a p-value. Use regression adjustment for covariates when pre-specified. For ratios, use the delta method or bootstrap. Report absolute and relative effects.

```python
import numpy as np

def diff_ci(control, treatment, alpha=0.05, n_boot=5000, seed=42):
    rng = np.random.default_rng(seed)
    diffs = []
    for _ in range(n_boot):
        c = rng.choice(control, len(control), replace=True)
        t = rng.choice(treatment, len(treatment), replace=True)
        diffs.append(t.mean() - c.mean())
    return float(np.mean(diffs)), float(np.quantile(diffs, alpha / 2)), float(np.quantile(diffs, 1 - alpha / 2))
```

### 8. Check validity and guardrails

- Sample ratio mismatch.
- Covariate balance.
- Novelty and primacy effects.
- Interference and spillover.
- Multiple comparisons.
- Guardrail regressions.
- Segment heterogeneity with a pre-specified list.

Report the result even when it is null. A null result with a tight interval is informative.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Hypothesis | Change, mechanism, and decision stated |
| Unit | Randomization matches treatment level |
| Metrics | One primary, guardrails defined, diagnostics separated |
| Power | Sample and duration support the MDE |
| Stopping | Rule pre-registered |
| SRM | Assignment ratio checked |
| Balance | Covariates balanced |
| Analysis | Pre-registered estimator and intervals |
| Guardrails | No significant regression |

## Gotchas

- Peeking and stopping on significance inflates false positives.
- A underpowered test that finds nothing does not prove no effect.
- Randomizing users but treating at the account level contaminates control.
- Sample ratio mismatch usually means a bug, not a real effect.
- Multiple primary metrics require correction.
- Novelty effects fade; a two-day lift may not persist.
- Network effects violate independence. Use clusters or switchbacks.
- Metric definitions can change mid-test. Freeze them.
- Segment hunting after a null result produces false discoveries.
- A statistically significant lift can be too small to matter.
- Guardrail regressions can outweigh a primary win.
- Logging delays and bot traffic distort assignment counts.
- Interference from shared inventory or pricing breaks the counterfactual.

## Output contract

```json
{
  "experiment": "onboarding-progress-bar",
  "hypothesis": "progress bar raises 7-day completion",
  "unit": "user",
  "assignment": {"control": 0.5, "treatment": 0.5, "hash": "user_id"},
  "metrics": {
    "primary": "7d_completion",
    "guardrails": ["crash_rate", "support_contacts", "p95_latency"]
  },
  "power": {"baseline": 0.32, "mde_pp": 2.0, "alpha": 0.05, "power": 0.8, "n_per_arm": 12400},
  "duration": {"start": "2026-12-02", "end": "2026-12-16", "business_cycles": 2},
  "stopping_rule": "analyze at planned end date or 100% sample, whichever is later",
  "analysis": {"estimator": "difference in proportions", "ci": "bootstrap 95%", "segments": ["platform", "new_user"]},
  "result": {"lift_pp": 2.6, "ci95": [1.1, 4.0], "guardrails": "pass", "srm_p": 0.42}
}
```

## Checklist

- [ ] Hypothesis and decision written.
- [ ] Randomization unit matches treatment level.
- [ ] One primary metric and guardrails defined.
- [ ] Power calculated for a meaningful MDE.
- [ ] Duration covers a full business cycle.
- [ ] Stopping rule pre-registered.
- [ ] SRM and covariate balance checked.
- [ ] Analysis estimator and intervals pre-specified.
- [ ] Guardrails evaluated.
- [ ] Result reported with intervals, including nulls.

## Related skills

- `causal-inference-analysis` for observational and quasi-experimental designs.
- `product-metrics-instrumentation` for event tracking quality.
- `kpi-dashboard-design` for metric definitions.
- `model-evaluation-benchmarking` for offline evaluation gates.
