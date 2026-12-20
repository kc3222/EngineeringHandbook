---
title: "ML in Production"
description: "What happens after the notebook — model artifacts, serving, feature pipelines, rollouts and A/B tests, drift monitoring, and retraining without feedback loops."
track: 5
chapter: 6
page: 1
readMinutes: 3
---

:::info[Prerequisites]
**Classical Machine Learning** (Chapter 5), mainly training versus validation data and
precision and recall.
:::

## What this chapter is about

You have trained a model that spots fraudulent payments, and it does well on your laptop.
Now an online shop wants to use it on every payment. That is **production**: real users,
real money, all day, every day.

The whole chapter follows this one fraud model. Getting it live raises questions that never
came up in the notebook:

| Question | Page |
| --- | --- |
| Which exact model is running, and could we rebuild it? | Model Artifacts & Reproducibility |
| How does a payment get its score, and how quickly? | Serving Patterns |
| Where do the model's inputs come from at that moment? | Feature Pipelines & Stores |
| Is the new model really better than the old one? | Rollouts & A/B Tests |
| Is it still working, months later? | Monitoring & Drift |
| How do we update it without making things worse? | Retraining & Feedback Loops |

## The main idea: models fail quietly

When ordinary software breaks, you usually find out. A page crashes or an error appears in
the logs.

When a model breaks, it keeps answering. Suppose another team changes the payment amount from
euros to cents. Every payment now looks 100 times larger. The model still returns a neat
number between 0 and 1 for each one. No error appears and no alarm rings; the answers are
just wrong.

Nearly everything in this chapter is a way to prevent that kind of silent failure, or to
notice it quickly.

## It's a loop, not a finish line

1. **Train** a model and save it, with a record of how it was made.
2. **Serve** it, so that other software can ask it for predictions.
3. **Compare** it with the old one on a small share of real traffic.
4. **Watch** it, because the world changes and the model doesn't.
5. **Retrain** it on newer data, and go back to the start.

Most of the work, and most of the code, is in the steps around the model rather than in the
model itself.

## Where this connects

**Features & Pipelines** (Chapter 5) introduces several problems that this chapter solves at
a larger scale. Track 6 covers the general tools underneath: **Containers & Deployment** and
**Monitoring & Incident Response**.

## References

- Google, [*Rules of Machine Learning*](https://developers.google.com/machine-learning/guides/rules-of-ml) — short, practical, and the best place to go next
- Huyen, *Designing Machine Learning Systems* (O'Reilly, 2022) — a full book on the topics in this chapter
- Sculley et al., [*Hidden Technical Debt in Machine Learning Systems*](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (2015) — the well-known paper on why the model is the small part
