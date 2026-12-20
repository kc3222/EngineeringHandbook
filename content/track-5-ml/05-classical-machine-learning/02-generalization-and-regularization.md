---
title: "Generalization & Regularization"
description: "Why a model can be perfect on old data and poor on new data, how to spot it, and how to stop it."
track: 5
chapter: 5
page: 2
readMinutes: 5
---

:::info[Prerequisites]
The vocabulary table in this chapter's overview.
:::

## Memorising is not learning

Picture two students preparing for an exam with last year's paper. One learns the method.
The other memorises the answers. On last year's paper the memoriser scores 100%. On this
year's paper, with new questions, they do badly.

Models do the same thing. Doing well on data the model has never seen is called
**generalisation**, and it is the only thing that matters, because you already know the
answers for the old data.

To measure it, hide some data before training:

- The **training set** is what the model learns from.
- The **validation set** is kept aside and used only to check the model.

The error on the validation set is your estimate of how the model will do in real life.

## Seeing it happen

Here we predict flat prices (in thousands) from size. The model is a decision tree, and its
*depth* controls how complicated it may be. The next pages explain trees; for now, treat
depth as a complexity dial.

```python
import numpy as np
from sklearn.tree import DecisionTreeRegressor

rng = np.random.default_rng(1)
size = rng.uniform(30, 150, 200)
price = 50 + 3 * size + 40 * np.sin(size / 15) + rng.normal(0, 20, 200)
X = size.reshape(-1, 1)
X_train, X_val = X[:100], X[100:]
y_train, y_val = price[:100], price[100:]

for depth in (1, 3, None):          # None means no limit
    tree = DecisionTreeRegressor(max_depth=depth, random_state=0)
    tree.fit(X_train, y_train)
    train_error = np.abs(tree.predict(X_train) - y_train).mean()
    val_error = np.abs(tree.predict(X_val) - y_val).mean()
    print(depth, round(train_error, 1), round(val_error, 1))
```

| Depth | Average error on training data | Average error on new data | What happened |
| --- | --- | --- | --- |
| 1 | 38.0 | 37.3 | Too simple: wrong everywhere |
| 3 | 12.8 | **17.4** | About right |
| No limit | 0.0 | 21.3 | Memorised the training data |

The last row is the important one. Its training error is zero, yet it is worse on new data
than the depth-3 tree. It learned the random ups and downs of those 100 flats as if they
were real patterns.

- **Underfitting** is the first row: the model is too simple to capture the pattern.
- **Overfitting** is the last row: the model has learned noise.

## Bias and variance

These are the formal names for the two ways of being wrong. Imagine training the same kind
of model many times, each time on a different sample of flats:

- **Bias**: the models are all wrong *in the same way*. A depth-1 tree can only output two prices, so no sample will make it accurate. High bias goes with underfitting.
- **Variance**: the models *disagree with each other*, because each one latched onto the quirks of its own sample. High variance goes with overfitting.

Making a model more complicated usually lowers bias and raises variance. The **bias–variance
trade-off** is the search for the point in between where error on new data is lowest. For
squared error it can be written exactly:

```text
expected error on new data = bias² + variance + noise
```

Noise is the randomness in the data itself. No model can remove it.

## Which problem do I have?

Compare the two errors:

| Training error | Validation error | Problem | What to try |
| --- | --- | --- | --- |
| High | High, about the same | Underfitting | A more flexible model, better features |
| Low | Much higher | Overfitting | More data, a simpler model, regularisation |
| Low | Low, about the same | Neither | Ship it |

Collecting more data helps with overfitting, because noise is harder to memorise when there
is more of it. It does little for underfitting: a model that is too simple stays too simple.

## Regularisation: making complexity cost something

**Regularisation** is anything that discourages a model from getting more complicated than
the data justifies. Limiting tree depth is one form.

For models that multiply each feature by a learned number, called a **weight**, the usual
form is a penalty for large weights. Training then minimises:

```text
error on the training data  +  alpha × size of the weights
```

You choose `alpha`. At zero there is no penalty. As it grows, the model must keep its weights
small unless a large one really pays for itself. There are two common ways to measure size:

| Name | Size is measured as | Effect |
| --- | --- | --- |
| **L2**, or ridge | Sum of the *squared* weights | All weights shrink, but rarely to exactly zero |
| **L1**, or lasso | Sum of the *absolute* weights | Some weights become exactly zero, so those features are dropped |

Why does only L1 reach zero? Think of the penalty as a tax and ask what the model saves by
shrinking a weight a little:

- With L2, going from 10 to 9 saves 19 (100 − 81), but going from 0.1 to 0 saves only 0.01. Near zero there is almost no reason to continue, so small weights linger.
- With L1, every step of the same size saves the same amount. A useless weight keeps shrinking until it is gone.

**Put features on the same scale first.** A distance in metres needs a weight 1,000 times
smaller than the same distance in kilometres, so without rescaling the penalty punishes
features for their units.

To choose `alpha`, try several values and keep the one with the lowest validation error.
Never use training error for this: it always prefers no penalty at all.

## What to take away

- Only performance on unseen data counts, so always hold some back.
- Underfitting: both errors are high. Overfitting: training error is low, validation error is much higher.
- Bias is being consistently wrong; variance is being overly sensitive to the sample.
- Regularisation makes complexity cost something. L2 shrinks weights; L1 can remove them.
- Choose settings using validation error.

## References

- [scikit-learn — validation and learning curves](https://scikit-learn.org/stable/modules/learning_curve.html) — the underfitting and overfitting picture, plotted
- Tibshirani, [*Regression Shrinkage and Selection via the Lasso*](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x) (1996) — the original L1 paper
