---
title: "Model Artifacts & Reproducibility"
description: "How to know exactly which model is running, rebuild it if you need to, and save it safely."
track: 5
chapter: 6
page: 2
readMinutes: 4
---

:::info[Prerequisites]
**Features & Pipelines** (Chapter 5) — saving the preprocessing together with the model.
:::

## "Which model is this?"

The fraud model starts blocking good customers. Someone asks: which version is running? What
data was it trained on? Can we go back to last month's?

If the answer is a file called `model_final_v2.pkl` on somebody's laptop, you are stuck. This
page is about never being in that position.

The saved model file is called an **artifact**. Being able to make the same model again is
called **reproducibility**.

## A model is like a cake

To bake the same cake twice, you need the same recipe, the same ingredients and the same oven
settings. A model also has three inputs:

| Cake | Model | How to record it |
| --- | --- | --- |
| Recipe | **Code**, including library versions | A Git commit, and a file that fixes the versions |
| Ingredients | **Data** it was trained on | A saved copy that never changes, with a name or date |
| Oven settings | **Configuration**: the settings you chose | A settings file saved with each training run |

Ordinary software needs only the first. With models, people usually forget the second. "I
trained on the payments table" isn't enough, because that table has new rows every minute.
Save a snapshot.

Library versions matter more than you might expect. A model saved with one version of
scikit-learn may fail to load in another, or load and behave differently. Use the same
versions for training and for running, ideally by using the same container image.

### Do you need an identical copy?

Usually not. Training involves randomness: how the data is shuffled, or which rows each tree
sees. Setting a **random seed** removes most of it, but small differences can remain,
especially on GPUs. Aim for a rebuilt model that *scores about the same*, rather than one that
matches byte for byte.

## Two tools that keep the records

**An experiment tracker is a lab notebook.** Each time you train, it records the code version,
data, settings and resulting scores. Later you can ask which run was best and what was
different about it.

**A model registry is a library of approved models.** Each model has a name and numbered
versions, and a label marks the one in use:

```text
fraud-model
  version 7   retired
  version 8   production    <- the live system loads this one
  version 9   being tested
```

The live system asks for "the production version of fraud-model", not for a particular file.
So if version 8 misbehaves, you move the label back to version 7. Undoing a release, called a
**rollback**, takes seconds and no new code.

MLflow is a widely used open-source tool that does both jobs.

## Saving the model safely

In Python, the easy way to save a model is **pickle**, or its relative `joblib`. It has one
serious problem: **opening a pickle file can run any code hidden inside it.** Opening one from
a stranger is like running a program from a stranger.

| Format | Use it when |
| --- | --- |
| `pickle` / `joblib` | You made the file yourself and control where it is stored |
| `skops` | You want a safer option for scikit-learn models; it checks what's inside before loading |
| The library's own format, such as XGBoost's JSON | You only need the model itself; save the preprocessing separately |
| **ONNX** | The model must run outside Python, or on many kinds of system |

### Test the saved copy

Before using a saved model, run one simple check:

1. After training, predict on 100 example payments and save the answers.
2. Load the saved model in the live environment and predict on the same 100.
3. The two sets of answers should match, apart from tiny rounding differences.

This catches wrong library versions, missing preprocessing and faulty conversions, all before
a customer is affected.

## What to take away

- A model comes from code, data and settings. Record all three every time you train.
- An experiment tracker records every attempt; a registry says which version is live.
- Let the live system load by label, so a rollback only means moving the label.
- Never open a pickle file from someone you don't trust.
- Check that the saved model gives the same answers as the original.

## References

- [scikit-learn — model persistence](https://scikit-learn.org/stable/model_persistence.html) — compares the ways to save a model, including the security risks
- MLflow — [tracking](https://mlflow.org/docs/latest/ml/tracking/) and [model registry](https://mlflow.org/docs/latest/ml/model-registry/)
