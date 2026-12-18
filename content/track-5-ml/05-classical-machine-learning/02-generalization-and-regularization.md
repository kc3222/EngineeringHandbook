---
title: "Generalization & Regularization"
description: "Bias, variance, and the knobs that trade one for the other — plus how to tell from a learning curve which problem you actually have."
track: 5
chapter: 5
page: 2
readMinutes: 5
---

:::info[Prerequisites]
None. **Validation Discipline** (Chapter 4) covers *how* to split data; this page covers
what the numbers on either side of the split are telling you.
:::

## The goal is the error you can't see

A model is fitted on a training set and judged on data it has never seen. The training error
is always optimistic, because the model chose its parameters to make that exact number
small. What matters is the **generalisation error**: the expected loss on fresh draws from
the same distribution. You estimate it with held-out data, and every decision in this
chapter is ultimately about making that held-out number low and trustworthy.

## Bias and variance

For squared error, the expected test error at a point splits exactly into three parts:

```text
E[(y - f̂(x))²] = Bias[f̂(x)]² + Var[f̂(x)] + σ²
```

- **Bias** is how far the *average* model (over many training sets) sits from the truth. A straight line fitted to a curve is biased no matter how much data you give it.
- **Variance** is how much the fitted model moves when the training set changes. A deep, unpruned tree changes shape with every resample.
- **σ²** is irreducible noise. No model removes it, and a model that beats it on training data has memorised the noise.

The decomposition is exact only for squared loss, but the intuition carries over to
classification. Flexible models have low bias and high variance; constrained models the
reverse. Most of the hyperparameters in classical ML set where a model sits on that
trade-off:

| Knob | More flexible (↓ bias, ↑ variance) | More constrained (↑ bias, ↓ variance) |
| --- | --- | --- |
| Penalty strength (`alpha`; SVM `C` is its inverse) | Smaller `alpha`, larger `C` | Larger `alpha`, smaller `C` |
| Tree depth, `min_samples_leaf` | Deeper, smaller leaves | Shallower, larger leaves |
| kNN `k` | Small `k` | Large `k` |
| Boosting rounds | More rounds | Fewer rounds / early stopping |
| Features | More features, interactions | Fewer features |

Two levers reduce variance without adding bias: **more data**, and **averaging** many
high-variance models (bagging and random forests, on the next-but-one page).

## Regularisation

Regularisation adds a penalty on model complexity to the training loss, so the optimiser has
to pay for every unit of flexibility it uses. For linear models the penalty is on the size of
the weights:

| Penalty | Term added to the loss | Effect | Name |
| --- | --- | --- | --- |
| L2 | `alpha * Σ wᵢ²` | Shrinks all weights smoothly toward zero; spreads weight across correlated features | Ridge |
| L1 | `alpha * Σ abs(wᵢ)` | Drives some weights *exactly* to zero, so it selects features | Lasso |
| Both | A mix of the two | Sparse, but stable when features are correlated | Elastic net |

L1 produces exact zeros because its penalty has a corner at zero: the gradient of `|w|` does
not shrink as `w` approaches zero, so small weights are pushed all the way there. L2's
gradient `2w` vanishes near zero, so weights get small but never vanish.

Two practical consequences:

- **Scale features before penalising them.** The penalty treats every weight the same, so a feature measured in metres is penalised differently from the same feature in millimetres. Standardise first.
- **Regularisation is not only a penalty term.** Early stopping, tree depth limits, dropout, data augmentation and ensembling all constrain the effective complexity of the model, and they are tuned the same way: by validation error, never training error.

## Diagnosing which problem you have

A **learning curve** plots training and validation error against training-set size, and its
shape tells you what to do next:

| What you see | Diagnosis | What helps | What doesn't |
| --- | --- | --- | --- |
| Both errors high and close together | High bias (underfitting) | More flexible model, more or better features, less regularisation | More data |
| Training error low, validation error much higher | High variance (overfitting) | More data, more regularisation, simpler model, bagging | More features |
| Gap closing as data grows | Variance problem that data is fixing | Get more data | — |

```python
import numpy as np
from sklearn.datasets import make_regression
from sklearn.linear_model import Ridge
from sklearn.model_selection import validation_curve

X, y = make_regression(n_samples=80, n_features=60, n_informative=10,
                       noise=30.0, random_state=0)
alphas = np.logspace(-2, 4, 7)
train, val = validation_curve(Ridge(), X, y, param_name="alpha",
                              param_range=alphas, cv=5,
                              scoring="neg_mean_squared_error")
for a, t, v in zip(alphas, -train.mean(1), -val.mean(1)):
    print(f"alpha={a:>8.2f}  train={t:8.1f}  val={v:8.1f}")
```

With 60 features and only 80 rows, small `alpha` fits the training folds almost perfectly
and validates badly; large `alpha` drives both errors up together. Validation error bottoms
out in between. The best `alpha` is the bottom of the validation curve, not
the training one. `validation_curve` sweeps a hyperparameter; `learning_curve` sweeps the
training-set size and produces the diagnostic table above.

## A note on very large models

Heavily over-parameterised models, such as large neural networks and very large boosted
ensembles, can fit training data perfectly and still generalise well, a phenomenon studied
as *double descent*. That doesn't overturn the trade-off. It shows that parameter count is a
poor measure of effective complexity once optimisation and implicit regularisation are in
play. For the models in this chapter, the classical picture holds and is the right one to
reason with.

## What to take away

- Training error is optimistic by construction; only held-out error estimates generalisation.
- Bias is systematic error from too rigid a model; variance is sensitivity to the particular training set.
- L2 shrinks weights, L1 zeros them. Standardise features before applying either.
- Read the learning curve before acting. More data fixes variance and does nothing for bias.
- Tune every regularisation knob on validation error, never training error.

## References

- Hastie, Tibshirani & Friedman, [*The Elements of Statistical Learning*](https://hastie.su.domains/ElemStatLearn/), 2nd ed. — §7.3 (bias–variance decomposition) and §3.4 (ridge, lasso)
- [scikit-learn — validation and learning curves](https://scikit-learn.org/stable/modules/learning_curve.html)
- Tibshirani, [*Regression Shrinkage and Selection via the Lasso*](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x) (JRSS B, 1996)
- Belkin et al., [*Reconciling modern machine-learning practice and the classical bias–variance trade-off*](https://doi.org/10.1073/pnas.1903070116) (PNAS, 2019) — double descent
