---
title: "Trees & Ensembles"
description: "A decision tree plays twenty questions with your data. Combine hundreds of them and you get the strongest models for tables."
track: 5
chapter: 5
page: 4
readMinutes: 5
---

:::info[Prerequisites]
**Generalization & Regularization** — overfitting, bias and variance.
:::

## One tree: twenty questions

A **decision tree** predicts by asking yes/no questions, one after another:

```text
Subscribed for less than 6 months?
├─ yes: More than 3 support calls?
│       ├─ yes: will cancel
│       └─ no:  will stay
└─ no:  will stay
```

This tree found that support calls matter only for *new* customers. A linear model can't
find that kind of combination by itself.

### How it picks the questions

The tree tries every possible question and keeps the one that separates the answers best. A
good question produces groups that are nearly all "cancel" or nearly all "stay".

The usual score is **Gini impurity**. A group of one kind scores 0, and a 50/50 group scores
0.5, the worst possible for two classes. The formula is 1 minus the sum of each class's
share, squared.

Take 10 customers, 5 of whom cancelled, so impurity is 0.5. Ask whether they made more than
3 support calls:

| Group | Cancelled | Stayed | Impurity |
| --- | --- | --- | --- |
| Yes (4 people) | 4 | 0 | 0 |
| No (6 people) | 1 | 5 | 1 − (1/6)² − (5/6)² = 0.28 |

Averaged by group size, impurity is now 0.17, down from 0.5: a good question. The tree then
repeats the process inside each group. For predicting numbers, it looks instead for groups
whose values are close together.

### Good and bad

- **Good:** easy to explain, finds combinations, and needs no rescaling. Asking "is income above 40,000?" works the same in any currency.
- **Bad:** it overfits easily. Let it keep asking and it ends up with one customer per group, which is memorising.

The fix is not a better tree but *many* trees. A model made of several models is called an
**ensemble**, and there are two main recipes.

## Recipe 1: random forest, a vote among independent trees

Ask one person to guess the number of sweets in a jar and they may be far off. Average 500
independent guesses and you usually get close, because the errors cancel.

A **random forest** trains hundreds of deep trees and averages their answers, or takes a
vote. For errors to cancel, the trees must differ, so it adds randomness in two ways:

- Each tree sees a random sample of the rows. This is called **bagging**.
- At each question, a tree may consider only a random few of the features.

Each tree overfits in its own way, and averaging washes most of that out. In the language of
the earlier page, a forest reduces **variance**. Adding more trees doesn't cause
overfitting; it only takes longer.

## Recipe 2: gradient boosting, each tree fixes the last one's mistakes

Boosting builds small trees **one after another**:

1. Start with a simple guess for everyone, such as the average price.
2. Work out how wrong each prediction is.
3. Train a small tree to predict *those mistakes*.
4. Add a fraction of its answer to the prediction. Go back to step 2.

Follow one flat that really costs 300. The first guess is the average, 250, so the mistake is
50. The first small tree predicts a mistake of 40. We add only a tenth of that, and the
prediction becomes 254. The next tree works on the 46 that is left, and so on.

```python
import numpy as np
from sklearn.tree import DecisionTreeRegressor

def fit_boosting(X, y, n_trees=100, learning_rate=0.1):
    start = y.mean()
    prediction = np.full(len(y), start)
    trees = []
    for _ in range(n_trees):
        mistake = y - prediction
        tree = DecisionTreeRegressor(max_depth=3).fit(X, mistake)
        prediction += learning_rate * tree.predict(X)
        trees.append(tree)
    return start, trees

def predict_boosting(start, trees, X, learning_rate=0.1):
    return start + learning_rate * sum(t.predict(X) for t in trees)
```

The fraction, 0.1 here, is the **learning rate**. Small steps need more trees but usually
give a better final model. It is called *gradient* boosting because the mistake is the
downhill direction of the squared-error loss: gradient descent again, with each step taken by
a tree.

Boosting mainly reduces **bias**, since each tree corrects what the model still gets wrong.
Unlike a forest, it **can overfit** with too many trees, because eventually it starts
correcting noise. The standard protection is **early stopping**: watch the validation error
and stop adding trees when it no longer improves.

## Comparing the two

| | Random forest | Gradient boosting |
| --- | --- | --- |
| Trees are built | Independently | One after another |
| Each tree is | Deep | Small |
| Mainly reduces | Variance | Bias |
| Too many trees | Harmless, just slower | Overfits; use early stopping |
| Effort to tune | Low | Moderate |
| Usual accuracy | Good | Often the best on tables |

In practice you use a library. **XGBoost**, **LightGBM** and **CatBoost** are the well-known
boosting ones. All three are strong: LightGBM is known for speed on large data, and CatBoost
for handling text categories well. scikit-learn has its own, `HistGradientBoostingClassifier`.

## Which features mattered?

Tree libraries can report **feature importance**, but the default version can mislead. It
favours columns with many distinct values, so even a random customer ID can look important.

**Permutation importance** is safer. Shuffle one column in the validation data and see how
much worse the model gets. If nothing changes, the model wasn't relying on it. Be careful
when two columns carry the same information: shuffling one may look harmless because the
other covers for it.

## What to take away

- A tree asks the yes/no questions that best separate the answers. One tree alone overfits.
- A random forest averages many independent trees, which reduces variance.
- Gradient boosting adds small trees that each fix the remaining mistakes, which reduces bias. Use early stopping.
- For data in tables, gradient boosting is usually the model to beat.
- Prefer permutation importance to the built-in importance scores.

## References

- [scikit-learn — decision trees](https://scikit-learn.org/stable/modules/tree.html), [ensembles](https://scikit-learn.org/stable/modules/ensemble.html) and [permutation importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- Chen & Guestrin, [*XGBoost: A Scalable Tree Boosting System*](https://arxiv.org/abs/1603.02754) (2016)
- Grinsztajn, Oyallon & Varoquaux, [*Why do tree-based models still outperform deep learning on typical tabular data?*](https://arxiv.org/abs/2207.08815) (2022)
