---
title: "Linear & Logistic Regression"
description: "The two simplest useful models: one draws a line to predict a number, the other bends that line to predict a probability."
track: 5
chapter: 5
page: 3
readMinutes: 5
---

:::info[Prerequisites]
**Generalization & Regularization** — what a weight is, and the L2 penalty.
:::

## Linear regression: predicting a number

A linear model multiplies each feature by a weight and adds everything up:

```text
price = 3 × size + 20 × bedrooms + 50        (in thousands)
```

A 60 m² flat with 2 bedrooms is predicted at 3 × 60 + 20 × 2 + 50 = 270 thousand. The
numbers 3 and 20 are the **weights**. The 50 is the **intercept**, or bias: the starting
point before any feature is counted.

Training means finding the weights that make predictions closest to the real prices.
"Closest" is measured by **mean squared error**: take each mistake, square it, and average.

| Real price | Predicted | Mistake | Squared |
| --- | --- | --- | --- |
| 270 | 260 | 10 | 100 |
| 300 | 310 | −10 | 100 |
| 400 | 370 | 30 | 900 |

Squaring stops positive and negative mistakes cancelling out. It also makes big mistakes
count much more: the 30 costs nine times as much as a 10. So one very unusual flat can drag
the whole line toward itself. If your data has such outliers, use **absolute error**, which
doesn't square.

For linear regression, the best weights can be calculated directly with a formula. Most
other models need to search for them.

## Gradient descent: finding the weights by searching

Imagine standing on a hillside in fog, trying to reach the bottom. You feel which way the
ground slopes, take a step downhill, and repeat.

Here, your position is the current set of weights, and the height is the loss. The
**gradient** says which direction is uphill, so you step the opposite way. The size of each
step is the **learning rate**. Too small and it takes forever; too large and you leap over
the valley.

For the two models on this page the valley has a single bottom, so you can't get stuck in
the wrong place. Neural networks are trained by the same idea on a much bumpier landscape.

## Logistic regression: predicting yes or no

Despite the name, logistic regression is for **classification**. Say we want the chance that
a customer cancels. A weighted sum could come out as 7 or −3, which makes no sense as a
probability. So we add one step: squash the sum into the range 0 to 1 with the **sigmoid**
function.

| Weighted sum | −4 | −2 | 0 | 2 | 4 |
| --- | --- | --- | --- | --- | --- |
| Probability after the sigmoid | 0.02 | 0.12 | 0.50 | 0.88 | 0.98 |

Very negative sums become "almost certainly not", very positive sums become "almost
certainly yes", and zero means "could go either way".

### Its loss: log-loss

**Log-loss** punishes confident mistakes. Suppose the customer really did cancel:

| The model said | Loss |
| --- | --- |
| 90% likely to cancel | 0.11 |
| 50% | 0.69 |
| 10% | 2.30 |
| 1% | 4.61 |

Being unsure costs a little. Being sure and wrong costs a lot. That pushes the model to
give honest probabilities.

### The code

Training is gradient descent. The slope turns out to be simple: the mistake
(`predicted − actual`) multiplied by the feature, averaged over all rows.

```python
import numpy as np

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

def fit_logistic(X, y, learning_rate=0.1, steps=5000):
    n_rows, n_features = X.shape
    weights = np.zeros(n_features)
    intercept = 0.0
    for _ in range(steps):
        predicted = sigmoid(X @ weights + intercept)
        mistake = predicted - y                   # y is 0 or 1
        weights -= learning_rate * (X.T @ mistake) / n_rows
        intercept -= learning_rate * mistake.mean()
    return weights, intercept
```

Here `X @ weights` computes the weighted sum for every row at once. In real work, use
scikit-learn's `LogisticRegression`. It trains faster and applies an L2 penalty by default.
The strength of that penalty is `alpha`; versions before 1.10 used `C`, which is 1 divided by
`alpha`, so you will see `C` in older code.

## Reading the weights

A big advantage of these models is that you can look inside them.

- **Linear regression** is direct. A weight of 20 on bedrooms means one more bedroom adds 20 thousand to the prediction, if everything else stays the same.
- **Logistic regression** works in **odds**, meaning the chance of yes divided by the chance of no. A weight of 0.7 means each extra unit multiplies the odds by about 2, because e^0.7 ≈ 2. Starting at 50% (odds of 1), doubling gives odds of 2, which is 67%. Starting at 90% (odds of 9), doubling gives 18, which is only 95%.

Three warnings:

- **Compare weights only after rescaling the features.** Otherwise a weight is large or small just because of its units.
- **Overlapping features confuse the weights.** If you include both size in m² and size in square feet, the model can split the credit between them in any way. Predictions stay fine, but the individual weights become meaningless.
- **A weight is not a cause.** Customers who call support may cancel more often, but blocking their calls won't keep them.

## When to use them

Start here. They train in seconds, are easy to explain, and give you a score that fancier
models must beat. Their weakness is that they only add effects up. They can't discover on
their own that support calls matter *only for new customers*. You would have to create that
combined feature by hand, whereas the trees on the next page find it themselves.

## What to take away

- Linear regression is a weighted sum that predicts a number; it minimises squared error.
- Logistic regression is a weighted sum squashed into a probability; it minimises log-loss.
- Gradient descent repeatedly steps downhill on the loss.
- Weights are readable, with care: rescale first, watch for overlapping features, and don't assume cause.
- Use them as the baseline that other models have to beat.

## References

- [scikit-learn — linear models](https://scikit-learn.org/stable/modules/linear_model.html) — both models, their penalties and their settings
