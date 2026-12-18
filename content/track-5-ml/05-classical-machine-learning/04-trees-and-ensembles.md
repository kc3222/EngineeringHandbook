---
title: "Trees & Ensembles"
description: "How a decision tree splits, why averaging trees cuts variance and boosting them cuts bias, and why boosted trees still win on tabular data."
track: 5
chapter: 5
page: 4
readMinutes: 5
---

:::info[Prerequisites]
**Generalization & Regularization** — bias and variance.
:::

## A single decision tree

A decision tree partitions the feature space with a sequence of yes/no questions such as
`income < 42000` or `country in {FR, DE}`, and predicts a constant in each leaf: the majority
class, or the mean target. The standard algorithm (CART) grows it **greedily**: at each node,
try every feature and every threshold, keep the split that most reduces impurity, and recurse.

| Task | Impurity measure | Leaf prediction |
| --- | --- | --- |
| Classification | Gini impurity `1 − Σ pₖ²`, or entropy `−Σ pₖ log pₖ` | Majority class (or class proportions) |
| Regression | Variance of the target (squared error) | Mean of the target |

Gini and entropy almost always pick the same splits; the choice rarely matters.

Trees have properties no other model family combines:

- **No scaling needed.** A split depends only on the *order* of values, so monotonic transforms of a feature change nothing.
- **Interactions and thresholds for free.** A split on age under a split on income is an interaction the tree found without being told.
- **Mixed types and missing values** are handled naturally by most implementations.

The weakness is **variance**. A fully grown tree memorises the training set, and a small
change in the data can change the first split and therefore the whole tree. Depth limits,
minimum leaf sizes and pruning help, but a single tree is rarely the best model. Trees are
used as building blocks, combined in one of two ways.

## Bagging and random forests: average to cut variance

**Bagging** trains many deep trees, each on a bootstrap sample of the data (drawn with
replacement), and averages their predictions. Each tree is low-bias and high-variance;
averaging keeps the bias and divides down the variance, but only to the extent the trees'
errors are uncorrelated.

A **random forest** decorrelates them further: at every split, each tree may consider only a
random subset of the features (commonly `√d` for classification). That stops one dominant
feature from making every tree identical. Consequences:

- **Hard to overfit by adding trees.** More trees only reduce variance; past a point they stop helping but don't hurt. The number of trees is a compute budget, not a hyperparameter to tune.
- **A free validation estimate.** Each bootstrap sample leaves out roughly a third of the rows (`(1 − 1/n)ⁿ → 1/e ≈ 0.37`), so each row can be scored by the trees that never saw it: the **out-of-bag** estimate.
- **Robust defaults.** A random forest with default settings is a strong, low-effort baseline.

## Boosting: add trees to cut bias

**Gradient boosting** builds trees *sequentially*. Each new tree is small (typically depth
3–8) and is fitted to the errors of the ensemble so far. Formally, it fits the negative
gradient of the loss with respect to the current predictions. For squared error that gradient
is simply the residual, which makes the idea easy to see in code:

```python
import numpy as np
from sklearn.tree import DecisionTreeRegressor

def fit_gbm(X, y, n_rounds=100, lr=0.1, max_depth=3):
    base = y.mean()
    pred = np.full(len(y), base)
    trees = []
    for _ in range(n_rounds):
        residual = y - pred          # negative gradient of squared error
        tree = DecisionTreeRegressor(max_depth=max_depth)
        tree.fit(X, residual)
        pred += lr * tree.predict(X)
        trees.append(tree)
    return base, trees

def predict_gbm(model, X, lr=0.1):
    base, trees = model
    return base + lr * sum(t.predict(X) for t in trees)
```

Swap the loss and only the `residual` line changes. For log-loss it becomes `y − p`, which is
how the same machinery does classification.

Boosting reduces bias, so unlike a random forest **it can and will overfit** as rounds are
added. The controls:

| Knob | Role |
| --- | --- |
| `learning_rate` | Shrinks each tree's contribution. Smaller is better but needs proportionally more rounds |
| Number of rounds | Set by **early stopping** on a validation set, not by hand |
| Tree depth / leaves | Interaction order each tree can express |
| Row and column subsampling | Adds randomness that reduces variance (stochastic gradient boosting) |
| `min_child_weight`, L1/L2 on leaves | Regularise individual leaf values |

The usual recipe: fix a modest learning rate (0.05–0.1), let early stopping choose the number
of rounds, then tune depth and subsampling.

The three widely used implementations differ mainly in engineering. **XGBoost** uses
second-order gradients and an explicitly regularised objective. **LightGBM** bins features
into histograms and grows trees leaf-wise, which is much faster on large data.
**CatBoost** handles categorical features natively with ordered target statistics,
which avoids target leakage. scikit-learn's `HistGradientBoostingClassifier` follows the
histogram approach and supports missing values natively.

## Why boosted trees win on tables

Systematic comparisons keep finding that tree ensembles match or beat deep networks on
typical tabular datasets, with far less tuning. The proposed reasons fit the properties
above. Tabular features are heterogeneous and individually meaningful, targets often depend
on sharp thresholds that trees express directly and smooth networks approximate badly, and
uninformative columns are common, which trees ignore and networks must learn to suppress.

## Feature importance, carefully

Tree libraries report **impurity-based importance** (total impurity reduction per feature),
which is computed on training data and is biased toward high-cardinality and continuous
features. A random ID column can rank highly. Prefer **permutation importance** on held-out
data, which measures how much the validation score drops when a feature is shuffled, or SHAP
values for per-prediction attributions. Both share one caveat: correlated features share
credit, so a feature can look unimportant only because a twin covers for it.

## What to take away

- A tree splits greedily on impurity; it needs no scaling and finds interactions, but alone it has high variance.
- Random forests average decorrelated deep trees to cut variance; adding trees doesn't overfit.
- Boosting fits each small tree to the negative gradient of the loss to cut bias; it does overfit, so use early stopping.
- Gradient-boosted trees are the default first model for tabular data.
- Use permutation importance or SHAP on held-out data, not impurity importance.

## References

- Breiman, [*Random Forests*](https://doi.org/10.1023/A:1010933404324) (Machine Learning, 2001)
- Friedman, [*Greedy Function Approximation: A Gradient Boosting Machine*](https://doi.org/10.1214/aos/1013203451) (Annals of Statistics, 2001)
- Chen & Guestrin, [*XGBoost: A Scalable Tree Boosting System*](https://arxiv.org/abs/1603.02754) (KDD 2016) · Ke et al., [*LightGBM*](https://papers.nips.cc/paper_files/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html) (NeurIPS 2017) · Prokhorenkova et al., [*CatBoost: unbiased boosting with categorical features*](https://arxiv.org/abs/1706.09516) (NeurIPS 2018)
- Grinsztajn, Oyallon & Varoquaux, [*Why do tree-based models still outperform deep learning on typical tabular data?*](https://arxiv.org/abs/2207.08815) (NeurIPS 2022)
- [scikit-learn — ensembles](https://scikit-learn.org/stable/modules/ensemble.html) and [permutation importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
