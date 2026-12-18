---
title: "Linear & Logistic Regression"
description: "Least squares, log-loss and the gradient that drives both — plus what a coefficient does and doesn't tell you."
track: 5
chapter: 5
page: 3
readMinutes: 5
---

:::info[Prerequisites]
**Generalization & Regularization** — ridge and lasso penalties.
:::

## Linear regression

The model is a weighted sum, `ŷ = Xw + b`, fitted by minimising mean squared error. The loss
is a convex quadratic in `w`, so there is one minimum and it has a closed form, the
**normal equations**:

```text
w = (XᵀX)⁻¹ Xᵀy
```

Nobody computes that inverse in practice. Libraries solve the least-squares problem with a
QR or SVD decomposition, which stays numerically stable when `XᵀX` is close to singular,
as it is whenever two features are nearly collinear. Adding an L2 penalty replaces `XᵀX` with
`XᵀX + αI`, which is always invertible. That is one way to see why ridge stabilises a model
with correlated features. For very large or streaming data, the same loss is minimised by
stochastic gradient descent instead.

Squared error has one property to remember: it is the loss whose optimum is the
**conditional mean**. That makes it sensitive to outliers, because one point 10 units away
costs as much as a hundred points 1 unit away. Absolute error (optimum: the median) or the
Huber loss (squared near zero, linear in the tails) are the usual alternatives when the
target has heavy tails.

## Logistic regression

For binary classification the same linear score `z = Xw + b` is passed through the sigmoid,
`p = 1 / (1 + e⁻ᶻ)`, to give a probability. The model is fitted by minimising **log-loss**
(binary cross-entropy), the negative log-likelihood of the labels:

```text
L(w) = -(1/n) Σ [ yᵢ log pᵢ + (1 - yᵢ) log(1 - pᵢ) ]
```

Log-loss is convex in `w`, so gradient-based solvers find the global optimum, but there is no
closed form. Its gradient has the same shape as linear regression's, prediction minus target
times the input:

```text
∇L(w) = (1/n) Xᵀ(p - y)
```

That is short enough to implement directly, and doing so is a common interview exercise:

```python
import numpy as np

def fit_logistic(X, y, lr=0.1, epochs=5000, l2=0.0):
    n, d = X.shape
    w, b = np.zeros(d), 0.0
    for _ in range(epochs):
        p = 1.0 / (1.0 + np.exp(-(X @ w + b)))
        grad_w = X.T @ (p - y) / n + l2 * w
        grad_b = np.mean(p - y)
        w -= lr * grad_w
        b -= lr * grad_b
    return w, b
```

The bias is left out of the penalty by convention. Shrinking the intercept would pull every
prediction toward 50% regardless of the base rate.

Two failure modes come up often. On **perfectly separable** data the unpenalised optimum is
at infinity: the weights grow without bound to push every `p` toward exactly 0 or 1. This
is one reason libraries regularise by default. scikit-learn's `LogisticRegression` applies an
L2 penalty of strength `alpha=1.0`. Before version 1.10 that was set through `C`, the
*inverse* strength, which older code and tutorials still use. And computing
`log(sigmoid(z))` naively overflows for large `|z|`. Production code uses a fused, stable
log-loss (as `BCEWithLogitsLoss` does in PyTorch) rather than composing the two.

For more than two classes, **softmax regression** (multinomial logistic regression) replaces
the sigmoid with a softmax over one score per class and minimises cross-entropy. It is
exactly the final layer of most neural classifiers.

## Reading coefficients

A linear model's appeal is that each weight means something, but only under conditions:

- **Linear regression:** `wⱼ` is the change in the prediction per unit increase in feature `j`, *holding every other feature fixed*.
- **Logistic regression:** `wⱼ` is the change in **log-odds** per unit of feature `j`, so `exp(wⱼ)` is a multiplicative change in the odds. It is not a change in probability; that depends on where on the sigmoid you start.
- **Magnitudes are only comparable after standardisation.** A large weight on a feature measured in small units says nothing about importance.
- **Correlated features make individual weights unstable.** Two near-duplicate features can split their combined effect in any proportion, flip signs across resamples, and still give identical predictions. Ridge stabilises them; lasso picks one fairly arbitrarily.
- **Coefficients are associations, not causal effects.** "Holding other features fixed" is a statement about the model, not an intervention you could make in the world.

## Getting non-linearity from a linear model

"Linear" means linear in the *weights*, not the inputs. Polynomial terms, interactions,
splines, log transforms and one-hot encoded buckets all let a linear model fit curved
relationships while keeping a convex loss and readable weights. The cost is that you choose
the shape by hand, which is the work tree models do for themselves.

## When to reach for them

| Strengths | Weaknesses |
| --- | --- |
| Fast to train and serve, tiny to store | Can't find interactions or thresholds you didn't engineer |
| Well-calibrated probabilities out of the box (logistic) | Sensitive to feature scale and outliers |
| Interpretable weights; easy to audit and explain | Correlated features make weights unstable |
| Strong on high-dimensional sparse data (text, one-hot) | Usually beaten by boosted trees on dense tabular data |

A regularised logistic regression is the right first baseline for almost any classification
problem. It takes minutes, it tells you how much signal is linear, and every later model has
to beat it by enough to justify its extra cost.

## What to take away

- Linear regression minimises squared error and has a closed form; solve it with QR or SVD, never an explicit inverse.
- Logistic regression minimises log-loss, which is convex with gradient `Xᵀ(p − y) / n`.
- Separable data sends unregularised weights to infinity; libraries default to an L2 penalty for that reason.
- Logistic weights are changes in log-odds. Compare magnitudes only after standardising, and distrust them under collinearity.
- A regularised logistic regression is the baseline every other classifier has to beat.

## References

- Hastie, Tibshirani & Friedman, [*The Elements of Statistical Learning*](https://hastie.su.domains/ElemStatLearn/), 2nd ed. — §3.2 (least squares), §4.4 (logistic regression)
- [scikit-learn — linear models](https://scikit-learn.org/stable/modules/linear_model.html), including solver choice and the `alpha` / deprecated `C` parameters of `LogisticRegression`
- [PyTorch — `BCEWithLogitsLoss`](https://docs.pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html) — why sigmoid and log-loss are fused
