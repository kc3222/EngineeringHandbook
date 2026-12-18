---
title: "Features & Pipelines"
description: "Scaling, encoding, missing values and leakage-safe pipelines — and why training and serving must share one preprocessing path."
track: 5
chapter: 5
page: 7
readMinutes: 4
---

:::info[Prerequisites]
**Validation Discipline** (Chapter 4) — the leakage catalogue. **Trees & Ensembles** — which
models care about scale.
:::

## Which models need what

Preprocessing isn't one recipe; it depends on what the model is sensitive to.

| Step | Linear / logistic, SVM, kNN, k-means, PCA | Tree ensembles |
| --- | --- | --- |
| Scale numeric features | **Required** (distances, gradients and penalties depend on it) | Unnecessary; splits use order only |
| Encode categoricals | One-hot (or target encoding at high cardinality) | Native support in LightGBM, CatBoost and `HistGradientBoosting`; otherwise ordinal or target encoding |
| Missing values | Impute, usually with a missing-indicator column | Native in most modern implementations |
| Skewed numeric features | Log or power transform often helps | Usually unnecessary |

## Encoding categories

- **One-hot** is safe and interpretable but adds one column per level. Use `handle_unknown="ignore"` so a category first seen in production becomes all-zeros rather than an exception.
- **Ordinal encoding** (an integer per level) is fine for trees, which can split integers into arbitrary groups over several splits. It is wrong for linear models, which would read the integers as a quantity.
- **Target encoding** replaces each level with the mean target for that level. It is powerful at high cardinality (postcodes, merchant IDs) and is a direct leak if computed on the same rows the model trains on. It must be computed out-of-fold and smoothed toward the global mean for rare levels. scikit-learn's `TargetEncoder` does the cross-fitting internally during `fit_transform`.

## Missing values carry information

Whether a value is missing is often predictive in its own right: an empty "previous loan"
field, a sensor that drops out under load. Imputing the median and discarding that fact
throws signal away. Add an indicator column (`SimpleImputer(add_indicator=True)`) or use a
model that routes missing values down a learned branch.

## Fit inside the fold: pipelines

Every step that *learns* from data, such as a scaler's mean, an imputer's median, PCA's
components or a target encoder's means, is part of the model. Fitting it on the full dataset
before splitting leaks validation information into training, quietly and in the optimistic
direction. A `Pipeline` makes that impossible by construction: cross-validation refits the
whole chain on each training fold.

```python
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

rng = np.random.default_rng(0)
n = 1000
df = pd.DataFrame({
    "amount":  rng.lognormal(3, 1, n),
    "age":     rng.integers(18, 80, n).astype(float),
    "country": rng.choice(["FR", "DE", "US", "BR"], n),
})
df.loc[rng.random(n) < 0.1, "age"] = np.nan
y = ((np.log(df["amount"]) > 3.5) & (df["country"] != "BR")).astype(int)

numeric = make_pipeline(SimpleImputer(strategy="median", add_indicator=True),
                        StandardScaler())
categorical = OneHotEncoder(handle_unknown="ignore")
pre = ColumnTransformer([("num", numeric, ["amount", "age"]),
                         ("cat", categorical, ["country"])])
model = make_pipeline(pre, LogisticRegression(max_iter=1000))

scores = cross_val_score(model, df, y, cv=5, scoring="roc_auc")
print(f"ROC-AUC {scores.mean():.3f} ± {scores.std():.3f}")
```

The fitted `model` is also the deployable artefact: serialise the whole pipeline, not just
the estimator, and the serving path applies exactly the transforms the training path did.

## Training–serving skew

The most common production bug in classical ML is a feature computed one way offline and
another way online, for example in a batch SQL job at training time and a hand-written
service at request time. Typical causes:

- Reimplemented logic that differs in a default, a rounding rule, a time zone or the handling of nulls.
- Aggregates such as "purchases in the last 30 days" computed over complete history offline and over a partial or lagged window online.
- **Point-in-time leakage**: a training row joined to a feature value that wasn't yet known at that row's timestamp. The model learns from the future and degrades at launch.

The defences are structural: one feature implementation shared by both paths (a feature store
is this idea as infrastructure), point-in-time-correct joins for training data, and logging
the features actually served so you can compare them with the training distribution.

## Feature engineering that pays

On tabular problems, features move the score more than model choice:

- **Ratios and differences** between related columns, such as amount relative to the customer's average.
- **Group aggregates**: counts, means and recency per user, merchant or device, computed point-in-time.
- **Date parts and time-since-event** features, not raw timestamps.
- **Domain knowledge** about what a column means, which is the source of most of the above.

Trees find interactions themselves but still benefit from ratios, because a ratio is hard to
approximate with axis-aligned splits. Linear models need the interactions spelled out.

## What to take away

- Scale for distance-, gradient- and penalty-based models; trees don't care.
- One-hot with `handle_unknown="ignore"` for linear models; target encoding only out-of-fold.
- Keep a missing-indicator: missing is often signal.
- Put every fitted transform in a `Pipeline`, cross-validate the pipeline, and ship the pipeline.
- Training–serving skew and point-in-time leakage are the classic production failures; share one feature implementation and log what was served.

## References

- [scikit-learn — pipelines and composite estimators](https://scikit-learn.org/stable/modules/compose.html), [preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html), and [`TargetEncoder`](https://scikit-learn.org/stable/modules/preprocessing.html#target-encoder)
- [scikit-learn — common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) — preprocessing leakage, with examples
- Sculley et al., [*Hidden Technical Debt in Machine Learning Systems*](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS 2015)
- Google, [*Rules of Machine Learning*](https://developers.google.com/machine-learning/guides/rules-of-ml) — rules 29–37 on training–serving skew
