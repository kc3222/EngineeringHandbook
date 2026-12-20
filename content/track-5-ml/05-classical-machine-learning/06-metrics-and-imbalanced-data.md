---
title: "Metrics & Imbalanced Data"
description: "Why 99% accuracy can be worthless, and the handful of numbers that tell you whether a model is actually useful."
track: 5
chapter: 5
page: 6
readMinutes: 5
---

:::info[Prerequisites]
**Linear & Logistic Regression** — a classifier outputs a probability.
:::

## The 99% accurate model that does nothing

An online shop has 1,000 payments, and 10 are fraud. A "model" that always says *not fraud*
is right 990 times out of 1,000. It is 99% accurate and catches nothing.

When one class is rare, the data is **imbalanced**, and accuracy stops being useful. You need
to look at the *kinds* of mistake.

## Four possible outcomes

Suppose a real model flags 20 payments, and 8 of those are fraud:

| | Flagged as fraud | Not flagged |
| --- | --- | --- |
| **Really fraud** (10) | 8 — true positives | 2 — false negatives (missed) |
| **Really fine** (990) | 12 — false positives (false alarms) | 978 — true negatives |

This is a **confusion matrix**. Two questions matter most:

- **Precision:** when it flags something, how often is it right? 8 of 20, or **40%**.
- **Recall:** of all the real fraud, how much did it catch? 8 of 10, or **80%**.

This model's accuracy is 98.6%, *lower* than the useless one's. Precision and recall show
that it is far better.

**F1** combines the two into one number, here 0.53. It is low if either one is low.

## You choose the trade-off

The model gives each payment a probability, and you decide how high is high enough to flag.
That cut-off is the **threshold**.

- **Lower it**, and you flag more: more fraud caught (recall up), more false alarms (precision usually down).
- **Raise it**, and you flag less: fewer false alarms, more missed fraud.

0.5 is only a default. The right threshold depends on what each mistake costs. If missing a
fraud costs far more than checking a good customer, set it low. Choose it on validation data.

## Judging the model without picking a threshold

### ROC-AUC: does it rank things in the right order?

Take one random fraud and one random normal payment. **ROC-AUC** is the chance that the model
gives the fraud the higher score. 1.0 is perfect and 0.5 is coin-flipping.

```python
def auc(fraud_scores, normal_scores):
    wins = 0
    for f in fraud_scores:
        for n in normal_scores:
            if f > n:
                wins += 1
            elif f == n:
                wins += 0.5
    return wins / (len(fraud_scores) * len(normal_scores))

print(auc([0.9, 0.6], [0.7, 0.3, 0.1]))   # 5 wins out of 6 = 0.83
```

The name comes from a chart, the ROC curve, which plots recall against the **false positive
rate** (the share of normal payments wrongly flagged) at every threshold. AUC is the *area
under the curve*, and it equals the ranking chance above.

### PR-AUC: better when the thing you want is rare

ROC-AUC can look great while the model is annoying to use. Suppose there are 10 frauds among
10,000 payments, and the model wrongly flags just 1% of the normal ones. That sounds tiny,
but it is about 100 false alarms for at most 10 real frauds.

**PR-AUC** is the area under the precision–recall curve. Precision counts those false alarms
directly, so PR-AUC shows the problem. Random guessing scores 0.5 on ROC-AUC, but on PR-AUC
it scores only the share of positives, which here is 0.001. So judge a PR-AUC against that
baseline, not against 0.5.

## Can you believe the probability?

When a forecast says "80% chance of rain", it should rain on about 80% of such days. A model
like that is **calibrated**.

Ranking and calibration are different things. Halve every score and the order stays the
same, so ROC-AUC doesn't change, but the probabilities are now wrong.

It matters when you use the number itself, for example to compute an expected loss as
probability × amount. To check, group predictions near 10%, 20% and so on, and compare each
group with what really happened. If they don't match, you can train a small correction on
held-out data; scikit-learn's `CalibratedClassifierCV` does this.

## What to do about rare classes

Try these in order, and stop when the result is good enough:

1. **Use the right metric.** Precision, recall or PR-AUC, never accuracy.
2. **Move the threshold.** A model trained on rare events gives low scores, but often ranks them well. This alone may solve it.
3. **Weight the classes.** Tell training that missing a fraud counts more, for example with `class_weight="balanced"`.
4. **Resample.** Show the model fewer normal examples, or repeat the rare ones. Do this only to the training data, never to the validation data, which must look like real life.

Steps 3 and 4 make the model think fraud is more common than it is, so its probabilities come
out too high. Recalibrate if you need them.

## When the answer is a number

| Metric | Meaning | Notice |
| --- | --- | --- |
| **MAE** | Average size of the mistake | Easy to explain; treats all mistakes evenly |
| **RMSE** | Square the mistakes, average, take the root | Large mistakes count much more |
| **R²** | Share of the variation explained | 1 is perfect; 0 is no better than always guessing the average |

## What to take away

- Accuracy misleads when one class is rare.
- Precision: how many alarms are real. Recall: how much of the real thing you caught.
- The threshold is your decision, based on what each mistake costs.
- ROC-AUC measures ranking; prefer PR-AUC when positives are rare.
- For rare classes, fix the metric and threshold before touching the data.

## References

- [scikit-learn — metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) and [probability calibration](https://scikit-learn.org/stable/modules/calibration.html)
- Saito & Rehmsmeier, [*The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets*](https://doi.org/10.1371/journal.pone.0118432) (2015)
