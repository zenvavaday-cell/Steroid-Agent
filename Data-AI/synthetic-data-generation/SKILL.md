---
name: synthetic-data-generation
description: Generates privacy-safe synthetic datasets with utility, fidelity, and leakage validation. Use for scarce or sensitive data and test fixtures.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# Synthetic Data Generation

## Overview

Synthetic data is generated data that preserves the statistical structure needed for a task without exposing real records. It is useful when real data is scarce, sensitive, or expensive, and when test fixtures need realistic shapes. It is not automatically private, and it is not automatically useful.

The discipline is to define the purpose, choose a method, train on a protected source, evaluate utility and fidelity against held-out real data, and test for membership and attribute leakage.

## When to use

- Training or testing when real data contains PII, PHI, or financial records.
- Augmenting rare classes or edge cases.
- Creating realistic test fixtures for integration tests.
- Sharing a dataset with a vendor or a partner.
- Simulating scenarios that do not exist in historical data.
- Prototyping before access to production data is approved.

Do not use synthetic data as a substitute for domain validation, and do not assume it is anonymous without testing.

## Workflow

### 1. Define the purpose and the consumers

State the task, the required columns, the target distribution, and the decisions the data will support. A generator tuned for dashboards may be useless for model training.

| Question | Example |
| --- | --- |
| Purpose | Train a fraud classifier |
| Consumers | Risk ML team |
| Required | 40 features, label, 18 months |
| Constraints | No real account numbers, no re-identification |
| Success | Utility within 5% of real, leakage near zero |

### 2. Classify and minimize the source

Identify direct identifiers, quasi-identifiers, and sensitive attributes. Remove or generalize what the purpose does not need. Generate from a minimized, access-controlled source.

### 3. Choose a generation method

| Method | Best for | Limits |
| --- | --- | --- |
| Statistical sampling | Tabular marginals, simple dependencies | Misses complex interactions |
| Copula / Gaussian copula | Mixed numeric tabular | Linear dependence assumptions |
| CTGAN / TVAE | Complex tabular | Training cost, mode collapse |
| Sequential models | Time series and sequences | Long-range structure |
| LLM generation | Text, dialogue, labels | Factual drift, leakage |
| Agent simulation | Behavior and scenarios | Calibration |
| Differential privacy | Formal privacy guarantee | Utility loss, epsilon budget |

Match the method to the data type and the privacy requirement. A GAN without a privacy mechanism does not provide a formal guarantee.

### 4. Fit and generate

Hold out a real evaluation set before training the generator. Train on the remainder, generate a candidate set, and keep the generator version and seed.

```python
from sdv.single_table import CTGANSynthesizer

synth = CTGANSynthesizer(metadata, epochs=300, verbose=True)
synth.fit(train_real)
synthetic = synth.sample(num_rows=len(train_real))
synth.save("models/ctgan-v3.pkl")
```

### 5. Evaluate fidelity

Compare distributions column by column: means, quantiles, null rates, cardinality, and correlations. Use a standardized difference and a two-sample test where appropriate.

```python
def smd(real, syn):
    return (syn.mean() - real.mean()) / (((real.var() + syn.var()) / 2) ** 0.5)
```

A standardized mean difference above 0.1 on a key feature deserves investigation.

### 6. Evaluate utility

Train the downstream model on synthetic data and test on real held-out data. Compare to the same model trained on real data. Utility is the metric that matters; fidelity is a proxy.

```text
real-trained:      AUC 0.81
synthetic-trained: AUC 0.78
mixed-trained:     AUC 0.82
```

### 7. Test privacy and leakage

- Exact-match rate: how many synthetic rows duplicate a real row?
- Nearest-neighbor distance: are synthetic rows too close to real rows?
- Membership inference: can an attacker tell whether a record was in the training set?
- Attribute inference: can a sensitive attribute be predicted from the rest?
- Rare-value leakage: do unique identifiers or outlier combinations survive?

```python
def exact_match_rate(real, syn, key_cols):
    real_keys = set(map(tuple, real[key_cols].itertuples(index=False, name=None)))
    syn_keys = list(map(tuple, syn[key_cols].itertuples(index=False, name=None)))
    return sum(k in real_keys for k in syn_keys) / len(syn_keys)
```

If the purpose does not require identifiers, do not generate them.

### 8. Document and gate

Record the source, method, seed, version, evaluation results, and known limitations. Set acceptance thresholds before generation. Re-evaluate when the source distribution changes.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Purpose | Task, consumers, and success criteria defined |
| Minimization | Unneeded identifiers removed |
| Fidelity | Key distributions within agreed tolerance |
| Utility | Downstream metric within the agreed gap of real |
| Privacy | Exact-match and nearest-neighbor tests pass |
| Leakage | Membership and attribute inference near baseline |
| Documentation | Method, seed, version, and limits recorded |
| Governance | Use approved for the stated purpose only |

## Gotchas

- Synthetic does not mean anonymous. GANs can memorize rare records.
- Evaluating only column marginals misses broken correlations.
- Utility on the generator's own test split overstates performance. Use a held-out real set.
- Mode collapse produces realistic but repetitive data.
- Rare classes and outliers are often lost or overrepresented.
- Time-series generators can break temporal ordering and seasonality.
- LLM-generated text can contain fabricated facts and real names.
- A privacy epsilon without a threat model is not meaningful.
- Mixing synthetic and real data can improve utility but complicates provenance.
- Test fixtures need referential integrity across tables, not independent columns.
- A generator trained on biased data reproduces the bias. Measure slice-level fidelity.
- Reusing the same synthetic set for training and evaluation leaks.
- Synthetic data can drift from production after a source change. Version and refresh.

## Output contract

```json
{
  "dataset": "fraud-synthetic-v3",
  "purpose": "train fraud classifier",
  "source": {"name": "fraud-2024-2026", "access": "restricted", "rows": 1200000},
  "method": {"type": "CTGAN", "seed": 42, "epochs": 300},
  "fidelity": {"max_smd_key_features": 0.07, "correlation_delta_mean": 0.04},
  "utility": {"real_auc": 0.81, "synthetic_auc": 0.78, "mixed_auc": 0.82},
  "privacy": {"exact_match_rate": 0.0, "nn_distance_p05": 0.41, "membership_auc": 0.51},
  "limitations": ["underrepresents 2026 chargeback pattern"],
  "approved_use": "model training only; not for customer communications"
}
```

## Checklist

- [ ] Purpose, consumers, and success criteria defined.
- [ ] Source minimized and access controlled.
- [ ] Method matches data type and privacy need.
- [ ] Real evaluation set held out before generator training.
- [ ] Fidelity evaluated on key distributions and correlations.
- [ ] Utility measured against a real-trained baseline.
- [ ] Exact-match and nearest-neighbor leakage tested.
- [ ] Membership and attribute inference tested.
- [ ] Method, seed, and version documented.
- [ ] Approved use and limitations recorded.

## Related skills

- `data-quality-profiling` for source profiling and thresholds.
- `test-data-fixture-management` for deterministic fixtures.
- `model-evaluation-benchmarking` for utility evaluation.
- `privacy-policy-gap-analysis` for data-use constraints.
