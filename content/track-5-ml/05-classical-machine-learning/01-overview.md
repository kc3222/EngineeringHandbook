---
title: "Classical Machine Learning"
description: "The models before deep learning, and still the right first answer on tabular data — generalization, linear models, trees and boosting, metrics, and feature pipelines."
track: 5
chapter: 5
page: 1
readMinutes: 3
---

:::info[Prerequisites]
None beyond basic linear algebra and probability. This chapter can be read before the
deep-learning chapters; **Validation Discipline** in Chapter 4 is useful alongside it.
:::

## Why this chapter exists

Most of this track is about neural networks, but a large share of production ML is not.
Fraud scores, churn predictions, ranking features, pricing, demand forecasts and risk models
mostly run on tables of numbers and categories, and on tables, gradient-boosted trees and
regularised linear models are still the strongest *and* the cheapest models available. They
train in seconds, they serve in microseconds, and their failure modes are well understood.

These models are also where the ideas that run through all of ML are easiest to see:

- **Generalisation.** A model is judged on data it hasn't seen. Bias, variance and regularisation are the vocabulary for that.
- **Loss functions.** Every model here minimises something explicit, and the choice of loss decides what "good" means.
- **The metric isn't the loss.** You train on log-loss and report recall at a threshold, and the gap between the two is where product decisions live.
- **Features and pipelines.** On tabular data the representation does most of the work, and most of the bugs.

A neural network changes the model family, not these ideas, so the chapter is also the
quickest way to rebuild intuition before reading the rest of the track.

## What's in here

| Page | What it covers |
| --- | --- |
| Generalization & Regularization | Bias–variance, overfitting, L1/L2, and diagnosing which problem you have |
| Linear & Logistic Regression | Least squares, log-loss, gradient descent, and reading coefficients |
| Trees & Ensembles | CART, random forests, gradient boosting, and why boosted trees win on tables |
| The Rest of the Toolkit | kNN, Naive Bayes, SVMs, k-means and PCA, and when each fits |
| Metrics & Imbalanced Data | Precision/recall, ROC vs PR curves, calibration, class imbalance |
| Features & Pipelines | Scaling, encoding, missing values, and one preprocessing path for training and serving |

## Where this connects

**Validation Discipline** (Chapter 4) is how you should evaluate everything here, and
**What Actually Moves the Score** explains where boosted trees sit among other model
families. **Evaluation & Where CV Models Fail** (Chapter 2) covers thresholds and calibration
from the vision side. **The Training Loop** (Chapter 1) is gradient descent again, applied to
millions of parameters rather than a few dozen.

## References

- Hastie, Tibshirani & Friedman, [*The Elements of Statistical Learning*](https://hastie.su.domains/ElemStatLearn/), 2nd ed. (2009) — the standard reference for everything in this chapter; free PDF from the authors
- James, Witten, Hastie, Tibshirani & Taylor, [*An Introduction to Statistical Learning, with Applications in Python*](https://www.statlearning.com/) (2023) — the gentler companion, also free
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) — the API used in every snippet here, and good prose on each model's practical behaviour
