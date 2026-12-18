---
title: "Metrics & Imbalanced Data"
description: "Precision, recall, ROC and PR curves, calibration, and what to do — and not do — when the positive class is rare."
track: 5
chapter: 5
page: 6
readMinutes: 5
---

:::info[Prerequisites]
**Linear & Logistic Regression** — predicted probabilities and log-loss. **Evaluation &
Where CV Models Fail** (Chapter 2) covers thresholds from the vision side.
:::

## Accuracy hides the interesting errors

With 1% positives, a model that always predicts "negative" is 99% accurate and useless.
Classification metrics start from the **confusion matrix** at a chosen threshold:

| | Predicted positive | Predicted negative |
| --- | --- | --- |
| **Actually positive** | True positive (TP) | False negative (FN) |
| **Actually negative** | False positive (FP) | True negative (TN) |

| Metric | Formula | Question it answers |
| --- | --- | --- |
| Precision | TP / (TP + FP) | Of the alerts raised, how many were real? |
| Recall (sensitivity, TPR) | TP / (TP + FN) | Of the real positives, how many were caught? |
| False positive rate | FP / (FP + TN) | Of the negatives, how many were wrongly flagged? |
| F1 | Harmonic mean of precision and recall | A single number when both matter equally |

Precision and recall trade off through the threshold, and **the threshold is a product
decision**: it should come from the relative cost of a missed fraud versus a blocked
legitimate customer, not from the default 0.5. Pick it on validation data, against the
metric the business actually pays for.

## Threshold-free metrics: ROC versus PR

Curves sweep the threshold and summarise every operating point at once.

**ROC-AUC** plots TPR against FPR. Its area has a clean meaning: the probability that a random
positive is scored above a random negative. That makes it a pure **ranking** metric:

```python
import numpy as np

def auc_by_ranking(y, scores):
    pos, neg = scores[y == 1], scores[y == 0]
    wins = (pos[:, None] > neg[None, :]).sum()
    ties = (pos[:, None] == neg[None, :]).sum()
    return (wins + 0.5 * ties) / (len(pos) * len(neg))
```

That definition explains both of ROC-AUC's properties. It is unaffected by class prevalence,
and that is also its weakness on rare positives. FPR divides by the (huge) number of negatives,
so at 0.1% prevalence a model that raises about ten false alarms for every real catch can still
post an AUC above 0.95.

**PR-AUC** (usually computed as **average precision**) plots precision against recall. Precision
divides by the number of predicted positives, so false alarms show up directly. Its baseline is
the positive rate, so 0.10 means something very different at 1% prevalence than at 30%. When
positives are rare and what you care about is the quality of the top of the ranking, which
covers fraud, defects, search and alerting, PR-AUC is the more informative summary.

| | ROC-AUC | PR-AUC / average precision |
| --- | --- | --- |
| Random baseline | 0.5 | The positive rate |
| Sensitive to prevalence | No | Yes |
| Sees false alarms when negatives dominate | Barely | Clearly |
| Comparable across datasets | Yes | Only at similar prevalence |

## Calibration

A model is **calibrated** if, among predictions of 0.8, about 80% are positive. Ranking metrics
can't see calibration: any monotonic distortion of the scores leaves AUC unchanged. It matters
whenever a probability is consumed as a probability, for example in expected-cost
calculations, ranking by expected value, or combining several models' outputs.

- **Check it** with a reliability diagram (predicted probability bucketed against observed rate), and score it with log-loss or the Brier score, both of which reward calibration as well as ranking.
- **Typical behaviour:** logistic regression is usually well calibrated. Naive Bayes is pushed to the extremes, random forests are pulled away from them, SVMs produce margins rather than probabilities, and boosted trees vary.
- **Fix it** after training with Platt scaling (a logistic fit on the scores) or isotonic regression (a monotone step function, which needs more data). scikit-learn's `CalibratedClassifierCV` fits either on held-out folds. Never calibrate on the data the model was trained on.

## Imbalanced classes

Imbalance is mostly an evaluation problem, not a modelling one. In order:

1. **Fix the metric first.** Use precision/recall, PR-AUC, or a cost-weighted metric, and stratify the cross-validation folds so every fold has positives.
2. **Move the threshold.** A model trained on imbalanced data with a proper loss still ranks well. Its scores are just low, so choosing the threshold from the precision–recall curve is often all that's needed.
3. **Reweight the loss.** `class_weight="balanced"` or a per-sample weight makes errors on the rare class cost more. It is cheap and doesn't discard or invent data.
4. **Resample, cautiously.** Undersampling the majority class speeds training on huge datasets. Oversampling, including synthetic methods such as SMOTE, tends to help weak learners more than strong ones, and studies of boosted trees often find it adds little over tuning the threshold.

Reweighting and resampling both **distort the predicted probabilities**: a model trained at
50/50 predicts as if positives were common. If the output is used as a probability,
recalibrate on data with the true class balance. Resample only the training folds, never the
validation set, or the metric describes a world you won't be deployed in.

## Regression metrics, briefly

| Metric | Optimum it rewards | Notes |
| --- | --- | --- |
| RMSE | The conditional mean | Squares errors, so dominated by the largest ones |
| MAE | The conditional median | Robust to outliers; less sensitive to a few large misses |
| MAPE | — | Undefined at zero, and penalises over-forecasts more than under-forecasts |
| R² | — | Variance explained relative to predicting the mean; can be negative on held-out data |

The metric implies a loss. If the business is scored on MAE, training on squared error
optimises for the wrong central value.

## What to take away

- Accuracy is uninformative under imbalance; start from the confusion matrix.
- The threshold is a cost decision made on validation data, not 0.5.
- ROC-AUC is the probability a positive outranks a negative. It ignores prevalence, so it flatters models on rare positives; prefer PR-AUC there.
- Calibration is separate from ranking. Check it with a reliability diagram and fix it on held-out data.
- For imbalance: fix the metric, move the threshold, reweight, and only then resample, and recalibrate if you did.

## References

- [scikit-learn — model evaluation metrics](https://scikit-learn.org/stable/modules/model_evaluation.html) and [probability calibration](https://scikit-learn.org/stable/modules/calibration.html)
- Fawcett, [*An introduction to ROC analysis*](https://doi.org/10.1016/j.patrec.2005.10.010) (Pattern Recognition Letters, 2006)
- Saito & Rehmsmeier, [*The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets*](https://doi.org/10.1371/journal.pone.0118432) (PLOS ONE, 2015)
- Niculescu-Mizil & Caruana, [*Predicting Good Probabilities with Supervised Learning*](https://doi.org/10.1145/1102351.1102430) (ICML 2005)
- Elor & Averbuch-Elor, [*To SMOTE, or not to SMOTE?*](https://arxiv.org/abs/2201.08528) (2022)
