---
title: "Classical Machine Learning"
description: "The models before deep learning, and still the right first answer on tabular data — generalization, linear models, trees and boosting, metrics, and feature pipelines."
track: 5
chapter: 5
page: 1
readMinutes: 3
---

:::info[Prerequisites]
Basic Python. No earlier chapter is needed, and every ML term is explained when it first
appears.
:::

## What this chapter is about

Suppose you run a subscription service and want to know which customers are about to cancel.
You have a table: one row per past customer, with columns such as months subscribed and
number of support calls, plus a column saying whether they cancelled.

**Machine learning** means letting a program find the pattern in that table, instead of
writing the rules yourself. **Classical** machine learning is the set of methods that came
before deep learning. They are still the usual first choice for data that fits in a table,
because they train in seconds or minutes, are cheap to run, and often predict as well as or
better than a neural network.

## The words you need

| Word | Meaning | In the example |
| --- | --- | --- |
| **Feature** | An input column the model can look at | Months subscribed, support calls |
| **Label** (or target) | The answer you want to predict | Cancelled: yes or no |
| **Model** | A function that turns features into a prediction | "Few months and many calls means likely to cancel" |
| **Training** (or fitting) | Adjusting the model until its predictions match known answers | Learning from past customers |
| **Parameter** | A number the model learns during training | How much each support call raises the risk |
| **Hyperparameter** | A setting you choose before training | How complicated the model may be |
| **Loss** | A number for how wrong the model is, which training makes small | Average error over past customers |

## The three kinds of problem

- **Regression** predicts a number: what will this flat sell for?
- **Classification** predicts a category: will this customer cancel, yes or no?
- **Clustering** has no label at all. It looks for groups: what types of customer do we have?

The first two are **supervised** learning, because the training data includes the right
answers. Clustering is **unsupervised**, because it doesn't.

## What's in here

| Page | The question it answers |
| --- | --- |
| Generalization & Regularization | Why can a model be perfect on old data and poor on new data? |
| Linear & Logistic Regression | How do the simplest models work? |
| Trees & Ensembles | How do you turn yes/no questions into a very strong model? |
| The Rest of the Toolkit | What are kNN, Naive Bayes, SVM, k-means and PCA for? |
| Metrics & Imbalanced Data | How do you tell whether a model is any good? |
| Features & Pipelines | How do you prepare the data without fooling yourself? |

Read the first page before the others, because every later page uses its ideas. After that
the order matters less.

## Where this connects

**Validation Discipline** (Chapter 4) goes deeper on testing a model fairly. **ML in
Production** (Chapter 6) covers what happens once a model is good enough to use.

## References

- James, Witten, Hastie, Tibshirani & Taylor, [*An Introduction to Statistical Learning, with Applications in Python*](https://www.statlearning.com/) (2023) — the best next step after this chapter, and free
- Hastie, Tibshirani & Friedman, [*The Elements of Statistical Learning*](https://hastie.su.domains/ElemStatLearn/), 2nd ed. (2009) — the same topics with the full mathematics, also free
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) — documentation for the library used in this chapter's code
