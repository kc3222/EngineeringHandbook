---
title: "The Rest of the Toolkit"
description: "k-nearest neighbours, Naive Bayes, support vector machines, k-means and PCA — what each assumes, what it costs, and when it is still the right call."
track: 5
chapter: 5
page: 5
readMinutes: 5
---

:::info[Prerequisites]
**Linear & Logistic Regression** and **Trees & Ensembles** — the two families everything
here is compared against.
:::

## Supervised: three more families

### k-nearest neighbours

kNN stores the training set and predicts by majority vote (or mean) of the `k` closest
points. There is no training step; all the cost moves to prediction, which is `O(n·d)` per
query done naively, or sub-linear with a tree index or an approximate nearest-neighbour index.

- **Everything depends on the distance.** Features must be scaled, or the one with the largest units decides every neighbour.
- **It degrades in high dimensions.** As dimensionality grows, distances between random points concentrate, so the nearest neighbour is barely nearer than the farthest. kNN works on low-dimensional features or on *learned embeddings*, which is why it reappears as vector search in Track 4.
- `k` is the bias–variance knob: `k = 1` memorises, large `k` smooths.

### Naive Bayes

Naive Bayes applies Bayes' rule with the "naive" assumption that features are conditionally
independent given the class, so `P(x | y)` factorises into a product of per-feature terms
that are trivial to estimate from counts:

```text
P(y | x) ∝ P(y) · Π P(xⱼ | y)
```

The assumption is almost always false, yet the *ranking* of classes is often still right. It
trains in one pass, handles huge vocabularies, and is a strong baseline for text with
bag-of-words features (multinomial NB) and for small data. Its *probabilities* are poor:
correlated features are counted as independent evidence, which pushes scores toward 0 and 1.
Don't threshold them as probabilities without calibrating first.

### Support vector machines

A linear SVM finds the hyperplane with the widest **margin** between classes. Only the
points on or inside the margin, the support vectors, determine it. It minimises the
**hinge loss** `max(0, 1 − y·f(x))` plus an L2 penalty, which makes it a close relative of
logistic regression with a different loss. `C` trades margin width against training errors.
It is the *inverse* of the penalty strength, so a larger `C` means a narrower margin and less
regularisation.

The **kernel trick** lets an SVM fit non-linear boundaries by replacing dot products with a
kernel function (RBF is the default), which is equivalent to working in a high-dimensional
feature space without ever constructing it.

- **Scaling is mandatory**, for the same reasons as kNN.
- **Kernel SVMs scale badly.** Training is between quadratic and cubic in the number of samples, which makes them impractical beyond tens of thousands of rows. Linear SVMs scale fine.
- **No native probabilities.** An SVM outputs a signed distance from the boundary. Probabilities come from calibrating that score afterwards with Platt scaling on held-out folds. scikit-learn now does this through `CalibratedClassifierCV(SVC(), ensemble=False)`; the older `SVC(probability=True)` is deprecated since 1.9 and could disagree with `predict`.

SVMs were the state of the art for many problems before boosting and deep learning. Today a
kernel SVM is mainly worth trying on small, dense, well-scaled data.

## Unsupervised: clustering and dimensionality reduction

### k-means

k-means partitions points into `k` clusters by alternating two steps until assignments stop
changing (Lloyd's algorithm): assign each point to its nearest centroid, then move each
centroid to the mean of its points.

```python
import numpy as np

def kmeans(X, init_centroids, n_iter=100):
    C = init_centroids.copy()
    for _ in range(n_iter):
        d = ((X[:, None, :] - C[None, :, :]) ** 2).sum(axis=2)
        labels = d.argmin(axis=1)
        new_C = np.array([X[labels == j].mean(axis=0)
                          if np.any(labels == j) else C[j]
                          for j in range(len(C))])
        if np.allclose(new_C, C):
            break
        C = new_C
    return C, labels
```

Each step can only lower the within-cluster sum of squares, so it always converges, but to a
**local** optimum that depends on the starting centroids. Libraries use **k-means++**
initialisation, which spreads the initial centroids apart, and run several restarts.

What it assumes, and where it fails:

- **Roughly spherical, similarly sized clusters**, because it uses Euclidean distance to a mean. Elongated or nested shapes need DBSCAN, Gaussian mixtures or spectral clustering.
- **You choose `k`.** The elbow of the inertia curve and the silhouette score are heuristics, not answers. The useful `k` is often set by what the clusters will be used for.
- **Scale and outliers matter.** It is a squared-distance method, so standardise features, and expect a far outlier to capture its own centroid.

### Principal component analysis

PCA finds orthogonal directions of maximum variance and projects the data onto the first few.
It is computed from the SVD of the **centred** data matrix, and the squared singular values
give the variance explained by each component.

- Uses: compressing correlated features, denoising, visualising in 2-D, and speeding up downstream models.
- **Standardise first** unless the features share units, or the highest-variance raw feature dominates.
- It is **linear and unsupervised**: the directions of greatest variance need not be the ones that predict the target. Fit it inside the cross-validation fold like any other preprocessing step.
- For visualising cluster structure, t-SNE and UMAP preserve local neighbourhoods better, but their distances and cluster sizes are not meaningful and they are not a preprocessing step for models.

## Choosing among them

| Situation | Reasonable first choice |
| --- | --- |
| Dense tabular data, any size | Gradient-boosted trees |
| Sparse high-dimensional data (text, one-hot) | Regularised logistic regression; Naive Bayes as a quick baseline |
| Small, dense, scaled data with a non-linear boundary | RBF SVM |
| Similarity lookup over embeddings | kNN / approximate nearest neighbours |
| Grouping unlabelled data | k-means for a first pass; Gaussian mixtures or DBSCAN if shapes are irregular |
| Too many correlated features | PCA, or L1 regularisation if you need the original features |

## What to take away

- kNN and SVMs depend on distances or dot products, so features must be scaled; both struggle at scale in different ways.
- Naive Bayes is a fast, strong text baseline whose probabilities need calibrating.
- An SVM is a linear model with hinge loss and a margin; kernels make it non-linear at a quadratic-to-cubic training cost.
- k-means converges to a local optimum of within-cluster squared distance; use k-means++ and restarts, and don't trust it on non-spherical clusters.
- PCA keeps variance, not predictive signal; standardise first and fit it inside the fold.

## References

- [scikit-learn — nearest neighbors](https://scikit-learn.org/stable/modules/neighbors.html), [naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html), [SVMs](https://scikit-learn.org/stable/modules/svm.html), [clustering](https://scikit-learn.org/stable/modules/clustering.html), [PCA](https://scikit-learn.org/stable/modules/decomposition.html#pca)
- Arthur & Vassilvitskii, [*k-means++: The Advantages of Careful Seeding*](https://dl.acm.org/doi/10.5555/1283383.1283494) (SODA 2007)
- Beyer et al., [*When Is "Nearest Neighbor" Meaningful?*](https://doi.org/10.1007/3-540-49257-7_15) (ICDT 1999) — distance concentration in high dimensions
- Platt, *Probabilistic Outputs for Support Vector Machines* (1999) — the calibration method behind SVM `predict_proba`
