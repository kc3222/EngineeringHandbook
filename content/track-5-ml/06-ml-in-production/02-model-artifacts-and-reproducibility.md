---
title: "Model Artifacts & Reproducibility"
description: "A model is code plus data plus configuration — version all three, register what ships, and serialise it in a format you can safely load."
track: 5
chapter: 6
page: 2
readMinutes: 4
---

:::info[Prerequisites]
**Features & Pipelines** (Chapter 5) — shipping the whole pipeline, not just the estimator.
:::

## A model has three inputs

Ordinary software is reproducible from its source. A model isn't: it is the output of
**code** (training script, preprocessing, library versions), **data** (the exact rows and
labels, as of a point in time), and **configuration** (hyperparameters, random seeds, the
feature list). Change any one and you have a different model. To answer "what is serving,
and why does it behave like this?", every production model needs a record of all three.

| Input | Versioned by | Common mistake |
| --- | --- | --- |
| Code | Git commit, plus a locked dependency file or container image digest | Training from an uncommitted notebook; unpinned library versions |
| Data | An immutable snapshot or a query pinned to a timestamp, identified by a hash or version | Training on "the table", which changes underneath you |
| Configuration | A config file committed alongside the code, logged with the run | Hyperparameters passed on the command line and lost |

Library versions belong in the code row for a concrete reason. A model trained under one
version of scikit-learn, XGBoost or PyTorch is not guaranteed to load, or to predict
identically, under another. Pin them in the training environment and the serving
environment to the same versions, ideally by using the same image for both.

## Experiment tracking and the registry

An **experiment tracker** (MLflow, Weights & Biases, and similar) records each training run:
its code version, data version, parameters, metrics and output artifact. It answers "which
run produced the best validation score, and how do I reproduce it?"

A **model registry** sits on top and records which artifacts are *approved*: a named model
with numbered versions and a stage or alias such as `staging` or `production`. Serving loads
"the current production version of `fraud-scorer`", never a file path, and promotion or
rollback becomes a metadata change rather than a redeploy. Each registry entry should link
back to its training run, so the lineage from a prediction back to the data is one hop each
way.

## Serialising a model safely

The convenient formats are not the safe ones:

| Format | Loads in | Risk / limitation |
| --- | --- | --- |
| `pickle` / `joblib` | The same Python and library versions | **Executes arbitrary code on load.** Never load one from an untrusted source |
| `skops` | Python with scikit-learn | Restricts which types may load; designed as a safer pickle for scikit-learn |
| Library-native (XGBoost JSON/UBJSON, LightGBM text, PyTorch `state_dict`) | That library, across versions where it promises compatibility | Weights only; preprocessing must be shipped separately |
| ONNX | Any ONNX runtime, many languages | Not every operator or custom transform converts; verify outputs after export |

Pickle's risk is not theoretical. Unpickling can call any importable function, so loading a
model file is equivalent to running code its author wrote. Treat model files like
executables: load only from your own registry, with access controls on who can write to it.

Whichever format you use, **test the round trip**. Load the saved artifact in the serving
environment and assert that its predictions on a fixed set of inputs match the predictions
the training run logged. That one test catches version mismatches, export bugs and missing
preprocessing.

## Determinism, honestly

Exact bit-for-bit reproducibility is often unattainable. Parallel tree building, GPU
kernels and floating-point reduction order all introduce small run-to-run differences.
What you need is **reproducibility to within noise**: rerunning a training job from its
recorded inputs gives a model whose validation metric falls inside the run-to-run spread you
have measured. Fix the seeds anyway, because it removes the largest sources of variation,
but don't build a process that depends on identical bytes.

## What to take away

- Version code, data and configuration together; a model is the product of all three.
- Pin library versions, and train and serve from the same image where you can.
- Serve from a registry alias, so promotion and rollback are metadata changes.
- Pickle runs code on load; load model files only from a registry you control.
- Test the round trip: the loaded artifact must reproduce the predictions logged at training time.

## References

- [scikit-learn — model persistence](https://scikit-learn.org/stable/model_persistence.html) — pickle, `skops` and ONNX, with the security caveats
- [Python — `pickle` module](https://docs.python.org/3/library/pickle.html), whose documentation warns against unpickling untrusted data
- [MLflow — tracking](https://mlflow.org/docs/latest/ml/tracking/) and [model registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [ONNX](https://onnx.ai/) — the cross-runtime model format
