---
name: model-evaluation-benchmarking
description: Evaluates models with task metrics, slices, robustness checks, baselines, and uncertainty. Use for model selection and release decisions.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# Model Evaluation Benchmarking

## Overview

A single accuracy number is a marketing claim, not an evaluation. A defensible benchmark states the task, the data, the metric, the baseline, the uncertainty, and the slices where the model fails. It also tests robustness and checks for contamination.

The decision is rarely "which model is best on average." It is "which model is acceptable for this use case, on the populations we care about, with risks we can monitor."

## When to use

- Choosing between model families, checkpoints, or prompts.
- Deciding whether a new model beats the incumbent.
- Preparing a release gate or a model card.
- Reporting results to stakeholders or in a paper.
- Investigating a production regression against offline metrics.
- Evaluating a vendor model against your own data.

Do not use a public leaderboard score as evidence for a private use case. Re-evaluate on your distribution.

## Workflow

### 1. Write the evaluation question

State the decision, the population, and the cost of errors. "Is model B better?" is not answerable. "For loan triage, does model B reduce missed defaults without increasing false declines for thin-file applicants?" is.

### 2. Fix the test set before modeling

Create a held-out set that reflects the deployment distribution. Lock it, version it, and do not use it for tuning. Keep a separate development set.

| Split | Purpose | Rule |
| --- | --- | --- |
| Train | Fit parameters | May be augmented |
| Dev | Tune and select | Used repeatedly |
| Test | Final estimate | Used once per model family |
| Challenge | Stress and edge cases | Reported separately |

### 3. Choose metrics that match costs

| Task | Primary | Secondary |
| --- | --- | --- |
| Binary classification | Recall at fixed precision | PR-AUC, calibration |
| Ranking | nDCG@k | Recall@k, MRR |
| Generation | Task rubric + groundedness | Latency, cost |
| Regression | MAE | RMSE, quantile error |
| Detection | Recall at fixed FPR | mAP, latency |

Report the confusion matrix or the full curve, not only the headline.

### 4. Establish baselines

Every result needs a reference: majority class, a simple heuristic, the incumbent model, and a human baseline where available. A model that beats nothing is not evidence of progress.

### 5. Quantify uncertainty

Bootstrap the test set to get confidence intervals. Report paired differences when comparing two models on the same examples.

```python
import numpy as np

def bootstrap_ci(y_true, y_pred, metric, n=2000, alpha=0.05, seed=42):
    rng = np.random.default_rng(seed)
    idx = np.arange(len(y_true))
    scores = []
    for _ in range(n):
        sample = rng.choice(idx, size=len(idx), replace=True)
        scores.append(metric(y_true[sample], y_pred[sample]))
    lo, hi = np.quantile(scores, [alpha / 2, 1 - alpha / 2])
    return float(np.mean(scores)), float(lo), float(hi)
```

A 0.3-point difference with overlapping intervals is not a win.

### 6. Slice the results

Break metrics down by segment, language, device, length, class, and geography. Report the worst slice, not only the average.

```python
for name, mask in slices.items():
    print(name, metric(y_true[mask], y_pred[mask]), mask.sum())
```

Small slices need wider intervals. Suppress or flag slices below a minimum count.

### 7. Test robustness and contamination

- Perturb inputs: typos, casing, paraphrase, noise, missing fields.
- Test distribution shift: newer data, different geography, different device.
- Check for train/test contamination with n-gram overlap or near-duplicate detection.
- Test adversarial or policy-violating inputs where relevant.
- Measure calibration, not only discrimination.

```python
def ngram_overlap(train_texts, test_texts, n=13):
    def grams(t):
        words = t.split()
        return {" ".join(words[i:i+n]) for i in range(len(words) - n + 1)}
    train = set().union(*(grams(t) for t in train_texts))
    return sum(1 for t in test_texts if grams(t) & train) / len(test_texts)
```

### 8. Set gates and write the decision

Define thresholds in advance, including a non-inferiority margin for slices. Record the decision, the evidence, the owner, and the monitoring plan. If the model ships, monitor the same metrics on production samples.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Question | Decision and error costs stated |
| Test set | Held out, versioned, uncontaminated |
| Baselines | Naive, incumbent, and human references included |
| Uncertainty | Confidence intervals reported |
| Slices | Worst-case segments reported with counts |
| Robustness | Perturbation and shift results included |
| Calibration | Reliability checked for probabilistic outputs |
| Decision | Gate thresholds and owner recorded |

## Gotchas

- Tuning on the test set turns the estimate into a training score.
- A public benchmark can be contaminated in pre-training data. Test on private data.
- Accuracy hides class imbalance. Use precision, recall, and PR-AUC.
- Averages hide a failing subgroup. Always slice.
- Overlapping confidence intervals mean the ranking is not established.
- A model can be more accurate and worse calibrated. Check both.
- Offline metrics may not predict online behavior. Plan an online test.
- LLM judges need calibration against human labels and a position-bias check.
- Cherry-picked examples are not evidence. Report the distribution.
- Test-set leakage through near-duplicates inflates scores.
- Latency and cost are part of model quality in production.
- A model that wins on average can lose on the business-critical slice.

## Output contract

```json
{
  "decision": "promote model B for loan triage",
  "test_set": {"name": "loan-2026q4", "rows": 48000, "version": "v3", "contamination_check": "pass"},
  "metrics": {
    "model_b": {"recall_at_precision_0.9": 0.71, "ci95": [0.69, 0.73], "pr_auc": 0.64},
    "incumbent": {"recall_at_precision_0.9": 0.66, "ci95": [0.64, 0.68], "pr_auc": 0.61}
  },
  "slices": {"thin_file": {"recall": 0.58, "n": 3200}, "established": {"recall": 0.76, "n": 44800}},
  "robustness": {"typo_recall_drop": 0.03, "shift_recall_drop": 0.06},
  "calibration": {"ece": 0.021},
  "gate": {"passed": true, "margin": 0.05, "owner": "model-risk"},
  "monitoring": ["monthly slice review", "drift alert on input distribution"]
}
```

## Checklist

- [ ] Evaluation question and error costs written.
- [ ] Test set held out, versioned, and uncontaminated.
- [ ] Metrics match the decision.
- [ ] Baselines included.
- [ ] Confidence intervals computed.
- [ ] Slices reported with counts.
- [ ] Robustness and shift tested.
- [ ] Calibration checked.
- [ ] LLM judge calibrated where used.
- [ ] Gates set in advance and decision recorded.

## Related skills

- `ml-experiment-tracking` for run provenance and comparisons.
- `model-card-generation` for documenting limitations.
- `ml-model-monitoring` for post-deployment evaluation.
- `confidence-threshold-output-gating` for routing low-confidence outputs.
