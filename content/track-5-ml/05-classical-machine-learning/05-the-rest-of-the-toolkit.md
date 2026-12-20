---
title: "The Rest of the Toolkit"
description: "Five more methods worth knowing — kNN, Naive Bayes, SVM, k-means and PCA — each explained by the one idea behind it."
track: 5
chapter: 5
page: 5
readMinutes: 5
---

:::info[Prerequisites]
**Linear & Logistic Regression** and **Trees & Ensembles**. Those are the models to try
first; the ones here suit particular situations.
:::

The first three methods predict a label. The last two work without labels.

## k-nearest neighbours: ask the most similar examples

**The idea:** to predict for a new customer, find the `k` most similar past customers and go
with the majority. If 4 of the 5 most similar ones cancelled, predict "cancel".

There is no training: the model *is* the stored data. The work happens at prediction time,
when it must search for the neighbours, so it gets slow as data grows.

**Watch out for scale.** "Similar" means a small distance, and big numbers dominate
distances. Compare someone aged 30 earning 40,000 with two others:

- Person A is 31 and earns 40,500: a difference of 1 year and 500 in income.
- Person B is 70 and earns 40,100: a difference of 40 years and 100 in income.

On raw numbers, B counts as closer, because 500 is bigger than 100 and the ages barely
register. Rescaling the features so they have similar ranges fixes this.

A small `k` follows every quirk (overfitting), and a large `k` blurs everything together
(underfitting).

## Naive Bayes: count the evidence

**The idea:** see how common each clue is in each class, then multiply the clues together.

Say you have 100 emails, 40 of them spam. The word "free" appears in 50% of the spam and 5%
of the normal mail. A new email contains "free":

```text
spam:    0.40 × 0.50 = 0.20
normal:  0.60 × 0.05 = 0.03

chance of spam = 0.20 / (0.20 + 0.03) = 87%
```

With more words, you multiply in one number for each. That treats every word as separate
evidence, which is the "naive" part: "free" and "prize" often appear together, so they
aren't really two independent clues.

The *ranking* is often good anyway, but the probabilities come out too extreme. It is very
fast and a good first attempt at sorting text.

## Support vector machine: the widest road

**The idea:** many lines could separate two groups of points. An **SVM** picks the one with
the most empty space on both sides, like running the widest possible road between two
villages. That width is the **margin**. Only the points at the edge of the road decide where
it goes, and they are called the **support vectors**.

**What if no straight line works?** Picture one group in a ring around another. Add a third
dimension, the distance from the centre, and the inner group sits low while the outer group
sits high, so a flat sheet can separate them. The **kernel trick** gets the benefit of extra
dimensions like this without having to compute them.

SVMs with a kernel suit small datasets. They become very slow beyond tens of thousands of
rows, need rescaled features, and output a score rather than a probability.

## k-means: find groups without labels

**The idea:** split the data into `k` groups by repeating two steps.

1. Assign each point to the nearest group centre.
2. Move each centre to the average of its points.

Stop when nothing changes.

```python
import numpy as np

def kmeans(X, centres, max_steps=100):
    for _ in range(max_steps):
        # distance from every point to every centre
        distance = ((X[:, None, :] - centres[None, :, :]) ** 2).sum(axis=2)
        group = distance.argmin(axis=1)
        new_centres = centres.copy()
        for j in range(len(centres)):
            if np.any(group == j):           # skip empty groups
                new_centres[j] = X[group == j].mean(axis=0)
        if np.allclose(new_centres, centres):
            break
        centres = new_centres
    return centres, group
```

Things to know:

- **You choose `k`.** A common aid is the **elbow method**: try several values, plot how tightly packed the groups are, and look for where adding another group stops helping much.
- **The starting centres matter**, because a bad start can settle on poor groups. Libraries spread the starting points out (**k-means++**) and can run several times to keep the best result.
- **It expects round, similar-sized groups.** For odd shapes, try a density-based method such as DBSCAN.
- It uses distances, so rescale first.

## PCA: fewer columns, most of the information

**The idea:** if you record height in centimetres and again in inches, you have two columns
but one piece of information. Real data often has milder versions of this overlap.

**Principal component analysis** builds new columns, each a mix of the old ones. The first
captures as much of the variation between rows as possible, the second as much as possible of
what's left, and so on. Keep the first few, and you might shrink 50 columns to 10 and lose
little.

Use it to speed up a model, or to plot data with many columns in two dimensions. Two cautions:

- Rescale first, or the column with the biggest numbers takes over.
- PCA never looks at the label. It keeps what *varies* most, which isn't always what *predicts* best.

## Which one when?

| Situation | Try first |
| --- | --- |
| Ordinary table, predicting a label | Gradient boosting, with logistic regression as the baseline |
| Sorting text, quickly | Naive Bayes or logistic regression |
| Finding similar items | k-nearest neighbours |
| Small dataset with a curved boundary | SVM with a kernel |
| Finding groups, no labels | k-means |
| Too many overlapping columns | PCA |

## What to take away

- kNN copies the most similar examples; Naive Bayes multiplies clues; an SVM finds the widest gap.
- k-means alternates between assigning points and moving centres; PCA squeezes many columns into a few.
- kNN, SVM, k-means and PCA all need features on similar scales.

## References

- scikit-learn — [nearest neighbours](https://scikit-learn.org/stable/modules/neighbors.html), [naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html), [SVMs](https://scikit-learn.org/stable/modules/svm.html), [clustering](https://scikit-learn.org/stable/modules/clustering.html) and [PCA](https://scikit-learn.org/stable/modules/decomposition.html#pca)
- Arthur & Vassilvitskii, [*k-means++: The Advantages of Careful Seeding*](https://dl.acm.org/doi/10.5555/1283383.1283494) (2007)
