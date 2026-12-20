---
title: "Features & Pipelines"
description: "Getting messy columns ready for a model, and the one mistake that makes a model look better than it is."
track: 5
chapter: 5
page: 7
readMinutes: 5
---

:::info[Prerequisites]
**Generalization & Regularization** — training and validation sets.
:::

## Models want clean numbers

Real tables have text, blanks, and columns on wildly different scales. Most models want
neat numbers. Turning one into the other is called **preprocessing**, and there are three
common jobs.

### 1. Put numbers on the same scale

Age runs from 18 to 80, and income to 100,000 or more. **Standardising** subtracts a
column's average and divides by its typical spread (the standard deviation), so every column
ends up centred on 0 with a similar range.

- **Needed for** models that use distances or penalise weights: linear models with a penalty, kNN, SVM, k-means, PCA.
- **Not needed for** trees. They only ask whether a value is above or below a cut-off.

### 2. Turn categories into numbers

A model can't multiply "France" by a weight.

| Method | What it does | Use it when |
| --- | --- | --- |
| **One-hot** | One yes/no column per country | There are few categories. The safe default |
| **Ordinal** | France = 1, Germany = 2, Spain = 3 | The model is a tree. A linear model would think Spain is three times France |
| **Target encoding** | Replace each country with its average label, such as its fraud rate | There are hundreds of categories or more |

Target encoding is risky, because it uses the answers to build an input. If a city appears
once in your data, its "average" *is* that customer's answer. Tools such as scikit-learn's
`TargetEncoder` avoid this by computing each row's value from *other* rows.

### 3. Deal with missing values

The simple fix is to fill blanks with the column's median. But a blank is often a clue: a
customer who left "income" empty may differ from one who filled it in. So also add a yes/no
column saying "this was missing". Many boosting libraries accept blanks as they are.

## The big mistake: leakage

**Leakage** means the model got information in training that it won't have in real life.
Scores look wonderful until launch.

The quiet version happens in preprocessing:

1. You standardise the whole table, using the average of *all* rows.
2. Then you split it into training and validation sets.

The validation rows helped to compute that average, so the "unseen" data has already
influenced training. With scaling the damage is usually small. With target encoding it can be
huge.

**The rule: split first. Learn every number, including averages, medians and encodings, from
the training part only.** Then apply those same numbers to the validation part.

## Pipelines follow the rule for you

A **pipeline** chains the preprocessing and the model into one object. When you call `fit`,
every step learns only from the data you passed in. Forgetting becomes impossible.

```python
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# Made-up customers; newer ones cancel more often
rng = np.random.default_rng(0)
n = 1000
months = rng.integers(1, 60, n).astype(float)
country = rng.choice(["FR", "DE", "US"], n)
cancelled = (rng.random(n) < 1 / (1 + months / 10)).astype(int)
months[rng.random(n) < 0.1] = np.nan          # 10% are missing
table = pd.DataFrame({"months": months, "country": country})

# Numbers: fill blanks, note what was blank, then rescale
numbers = make_pipeline(
    SimpleImputer(strategy="median", add_indicator=True),
    StandardScaler(),
)
# Categories: one yes/no column each; ignore unknown countries
categories = OneHotEncoder(handle_unknown="ignore")

prepare = ColumnTransformer([
    ("numbers", numbers, ["months"]),
    ("categories", categories, ["country"]),
])
model = make_pipeline(prepare, LogisticRegression())

scores = cross_val_score(model, table, cancelled, cv=5, scoring="roc_auc")
print(scores.mean().round(2))
```

`cross_val_score` splits the data five ways and uses each part once for validation, which is
called **cross-validation**. Because `model` is a pipeline, the median and the scaling are
learned again each time, from the training part only.

There's a second benefit. When you save the pipeline, you save the preprocessing with the
model, so the live system prepares data in the same way. When the two differ, it's called
**training–serving skew**, one of the most common bugs in real ML systems. Chapter 6 returns
to it.

## Making better features

On tables, a good new feature often helps more than a fancier model. Useful kinds:

- **Ratios:** this payment ÷ the customer's average payment. "500" means little; "20 times the usual" means a lot.
- **Counts and averages over time:** payments in the last hour.
- **Time since something:** days since the last login.

Check each one with a single question: *would I have known this at the moment of the
prediction?* "Number of refund requests" is a great predictor of fraud, and useless if the
refunds come a week later.

## What to take away

- Rescale numbers for most models, but not for trees. One-hot encode small categories.
- Fill in missing values, and record that they were missing.
- Split first, then learn all preprocessing from the training part.
- Use a pipeline: it prevents leakage and ships the preprocessing with the model.
- Only use features you would really have at prediction time.

## References

- [scikit-learn — common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) — leakage shown with code
- scikit-learn — [preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html) and [pipelines](https://scikit-learn.org/stable/modules/compose.html)
