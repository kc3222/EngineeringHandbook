---
title: "ML in Production"
description: "What happens after the notebook — model artifacts, serving, feature pipelines, rollouts and A/B tests, drift monitoring, and retraining without feedback loops."
track: 5
chapter: 6
page: 1
readMinutes: 3
---

:::info[Prerequisites]
**Classical Machine Learning** (Chapter 5), especially **Features & Pipelines** and
**Metrics & Imbalanced Data**. **Containers & Deployment** and **Monitoring & Incident
Response** in Track 6 cover the infrastructure this chapter sits on.
:::

## Why this chapter exists

A model that scores well offline is the start of the work, not the end. In production it has
to be rebuilt reproducibly, served within a latency budget, fed the same features it was
trained on, proven better than the model it replaces on real traffic, and watched while the
world it was trained on drifts away. Each of those is a place where a good model quietly
becomes a bad system.

ML systems also fail differently from ordinary software. A broken service usually throws
errors. A broken model usually keeps returning well-formed predictions that are simply
wrong, and nothing alerts. Most of this chapter is about making that kind of failure
visible:

- **Reproducibility.** You can rebuild exactly the model that is serving, and say what data trained it.
- **Consistency.** The features at serving time match the features at training time.
- **Evidence.** A new model ships because a controlled experiment says it is better, not because an offline metric moved.
- **Observability.** You find out about drift and silent degradation from a dashboard, not from a customer.

## What's in here

| Page | What it covers |
| --- | --- |
| Model Artifacts & Reproducibility | Versioning data, code and models; registries; safe serialisation |
| Serving Patterns | Batch, online and streaming inference; latency budgets; where the model runs |
| Feature Pipelines & Stores | Online and offline stores, point-in-time joins, freshness |
| Rollouts & A/B Tests | Shadow and canary deployment, experiment design, sample size, peeking |
| Monitoring & Drift | What to monitor when labels arrive late; data drift vs concept drift |
| Retraining & Feedback Loops | When to retrain, how to promote safely, and models that shape their own data |

## Where this connects

**Validation Discipline** (Chapter 4) is the offline half of the evidence this chapter asks
for; **Rollouts & A/B Tests** is the online half. **Features & Pipelines** (Chapter 5)
introduces training–serving skew, which **Feature Pipelines & Stores** treats as an
infrastructure problem. Track 6's **SLOs & Alerting** applies unchanged to a model
endpoint's latency and error rate; this chapter adds the signals specific to models.

## References

- Sculley et al., [*Hidden Technical Debt in Machine Learning Systems*](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS 2015) — the standard account of why ML systems rot
- Breck et al., [*The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction*](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/) (IEEE Big Data 2017) — a checklist covering most of this chapter
- Google, [*Rules of Machine Learning*](https://developers.google.com/machine-learning/guides/rules-of-ml) — practical rules from launching ML products
- Huyen, *Designing Machine Learning Systems* (O'Reilly, 2022) — book-length treatment of the same ground
