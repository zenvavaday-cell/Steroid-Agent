---
name: ml-experiment-tracking
description: Tracks runs, parameters, metrics, artifacts, and environments for reproducible model development. Use for research, model selection, and audit trails.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: data-ai
---

# ML Experiment Tracking

## Overview

An experiment tracker answers three questions: what exactly did we run, what did it produce, and can we reproduce it? A spreadsheet of accuracy numbers answers none of them. Tracking becomes useful when every run records its code version, data version, parameters, environment, metrics, and artifacts under a stable schema.

The goal is not to log everything. It is to log enough that a result can be reproduced, compared fairly, and traced to the model in production.

## When to use

- Training or fine-tuning models with more than a handful of configurations.
- Comparing model families, features, or hyperparameters.
- Preparing a model for promotion to a registry or production.
- Reproducing a result from a paper, a colleague, or a prior quarter.
- Auditing how a deployed model was produced.
- Coordinating experiments across a team or multiple machines.

Do not use for a one-off notebook that will never be reused. Even then, a run record is cheap.

## Workflow

### 1. Define the tracking schema

Decide the required fields before the first run. A useful minimum:

| Category | Fields |
| --- | --- |
| Identity | run_id, experiment, project, owner, timestamp |
| Code | git commit, branch, dirty flag, diff hash |
| Data | dataset name, version or hash, split, row count |
| Config | hyperparameters, seed, framework version |
| Environment | OS, Python, CUDA, container digest, hardware |
| Metrics | train/val/test values with step and split |
| Artifacts | model weights, tokenizer, plots, predictions |
| Status | running, completed, failed, killed |

Store parameters as typed values, not strings. A learning rate logged as `"0.001"` cannot be plotted or compared numerically.

### 2. Capture code and environment automatically

A run that cannot identify its code is not reproducible. Log the commit, whether the working tree was dirty, and the container digest. For notebooks, export a hash of the executed notebook.

```python
import subprocess, hashlib, json

def code_state():
    commit = subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip()
    dirty = bool(subprocess.check_output(["git", "status", "--porcelain"], text=True).strip())
    return {"commit": commit, "dirty": dirty}

def dataset_fingerprint(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            h.update(chunk)
    return h.hexdigest()
```

For large datasets, fingerprint a manifest of file names, sizes, and checksums rather than the bytes.

### 3. Log parameters and metrics consistently

Use one naming convention across the team: `train/loss`, `val/loss`, `test/f1_macro`. Log the step or epoch and the split. Never overwrite a metric name with a different definition.

```python
import mlflow

with mlflow.start_run(run_name="bert-base-lr3e5"):
    mlflow.log_params({"lr": 3e-5, "batch_size": 32, "epochs": 4, "seed": 42})
    mlflow.log_param("git_commit", code_state()["commit"])
    mlflow.log_param("data_hash", dataset_fingerprint("data/train.parquet"))
    for epoch in range(4):
        mlflow.log_metrics({"train/loss": train_loss, "val/loss": val_loss}, step=epoch)
    mlflow.log_artifact("confusion_matrix.png")
    mlflow.pytorch.log_model(model, "model")
```

### 4. Version data and splits

The same code on different data is a different experiment. Record the dataset version, the split definition, and any filtering. If the data is regenerated, create a new version; do not mutate the old one.

### 5. Log artifacts and predictions

Store the model, tokenizer, preprocessing pipeline, and evaluation predictions. Predictions are the most useful debugging artifact because they let you recompute metrics without retraining.

### 6. Organize experiments and runs

Group runs by question, not by date. Use tags for model family, feature set, and hypothesis. A run named `run-2026-12-01-3` is unfindable in a week.

```text
experiment: churn-bert-vs-gbdt
tags: {hypothesis: "text improves recall", owner: "ml-team", stage: "research"}
```

### 7. Compare runs fairly

Before comparing, confirm identical data version, split, metric definition, and evaluation code. A 2-point improvement from a different test split is noise or leakage. Record the comparison as a view or report linked to the run IDs.

### 8. Promote through a registry

A production model should reference a tracked run and a signed artifact. The registry entry needs a stage, an approval, and the evaluation report. Do not copy weights by hand into a deployment bucket.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Reproducibility | A second run from the recorded commit and data hash reproduces the metric within tolerance |
| Completeness | Required schema fields present for every promoted run |
| Data lineage | Dataset version and split recorded |
| Environment | Framework, CUDA, and container versions recorded |
| Artifacts | Model and evaluation predictions retrievable |
| Comparison | Runs compared only when data and metric definitions match |
| Registry | Production model links to a run and an approval |

## Gotchas

- Logging only the final metric loses the learning curve and the failure mode.
- A dirty working tree means the commit does not describe the code that ran. Log the diff or refuse promotion.
- Dataset drift is invisible without a data version. Hash the manifest.
- Metric definitions drift across scripts. Put the evaluation code in one shared module.
- String-typed parameters break plotting and comparison.
- Logging every step of a long training run can overwhelm the tracker. Batch or sample.
- Artifacts in a run store are not a backup. Use durable storage with retention.
- Secrets and tokens can leak into logs and configs. Scrub before logging.
- Deleting a run to clean up breaks the audit trail. Archive instead.
- Comparing runs from different code versions without noting the change is misleading.
- A tracker does not replace a model registry. Promotion needs approval and lineage.
- Seed control is necessary but not sufficient for determinism on GPUs.

## Output contract

```json
{
  "run_id": "r-2026-1201-042",
  "experiment": "churn-bert-vs-gbdt",
  "owner": "ml-team",
  "code": {"commit": "abc1234", "dirty": false},
  "data": {"name": "churn", "version": "v7", "hash": "sha256:9f2c...", "split": "train/val/test"},
  "params": {"lr": 3e-05, "batch_size": 32, "epochs": 4, "seed": 42},
  "environment": {"python": "3.12", "torch": "2.5", "cuda": "12.4", "image": "sha256:71ab..."},
  "metrics": {"val/f1_macro": 0.842, "test/f1_macro": 0.837},
  "artifacts": ["model/", "predictions/test.parquet", "confusion_matrix.png"],
  "status": "completed"
}
```

## Checklist

- [ ] Tracking schema defined and documented.
- [ ] Code commit and dirty state logged.
- [ ] Dataset version and split recorded.
- [ ] Parameters logged with correct types.
- [ ] Environment and hardware recorded.
- [ ] Metrics use shared names and definitions.
- [ ] Model and predictions stored as artifacts.
- [ ] Runs grouped by question and tagged.
- [ ] Comparisons validated for data and code parity.
- [ ] Promoted models link to a run and an approval.

## Related skills

- `model-evaluation-benchmarking` for rigorous comparison and release gates.
- `model-card-generation` for documenting the promoted model.
- `feature-store-engineering` for consistent training-serving features.
- `data-lineage-tracking` for upstream dataset provenance.
