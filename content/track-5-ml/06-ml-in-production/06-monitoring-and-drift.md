---
title: "Monitoring & Drift"
description: "Models fail silently, and labels arrive late — what to watch at each layer, how to measure drift, and which kinds of drift actually matter."
track: 5
chapter: 6
page: 6
readMinutes: 5
---

:::info[Prerequisites]
**Feature Pipelines & Stores** — freshness. Track 6's **SLOs & Alerting** — the alerting
discipline this page applies to models.
:::

## Why ordinary monitoring isn't enough

A model endpoint can be healthy by every service metric, with low latency, no errors and
steady throughput, and still be wrong for most of its traffic. The model keeps returning
well-formed numbers. Detecting that means monitoring the *data* and the *predictions*, not
just the service.

The difficulty is that the definitive signal, whether the predictions were right, usually
arrives late. A fraud label comes after a chargeback weeks later; a churn label after the
subscription lapses. Monitoring is therefore layered, from signals available immediately to
signals that are definitive but slow.

## What to watch, from fastest to slowest

| Layer | Examples | Available | Catches |
| --- | --- | --- | --- |
| **Service health** | Latency p99, error rate, fallback rate, throughput | Immediately | Outages, timeouts, the model silently replaced by its fallback |
| **Data quality** | Null rate, out-of-range values, unseen categories, schema changes, feature freshness | Immediately | Broken upstream pipelines, which are the most common cause of bad predictions |
| **Input drift** | Distribution of each feature against a training-time reference | Hours | Population changes, new traffic sources, upstream semantics changing |
| **Prediction drift** | Distribution of scores; share predicted positive | Hours | Almost anything above, in one signal |
| **Model quality** | Accuracy, AUC, calibration, business KPI, on labelled outcomes | Days to weeks | Whether it actually still works |

The fast layers are proxies. A drifted feature doesn't prove the model got worse, but it is
a reason to look, and on most systems it is the earliest warning available. Per-segment views
(by country, platform, customer tier) matter at every layer, because a total can hide a
segment that broke.

## Measuring distribution drift

Drift metrics compare a **reference** distribution, usually the training data or a stable
recent window, to a **current** window. For a numeric feature or a score, the
**Population Stability Index** is a common industry choice: bin the reference into quantiles,
then compare the share of each window falling in each bin.

```python
import numpy as np

def psi(reference, current, bins=10, eps=1e-6):
    edges = np.quantile(reference, np.linspace(0, 1, bins + 1))
    edges[0], edges[-1] = -np.inf, np.inf
    ref = np.histogram(reference, edges)[0] / len(reference)
    cur = np.histogram(current, edges)[0] / len(current)
    ref, cur = np.clip(ref, eps, None), np.clip(cur, eps, None)
    return float(np.sum((cur - ref) * np.log(cur / ref)))

rng = np.random.default_rng(0)
ref = rng.normal(0, 1, 50_000)
print(round(psi(ref, rng.normal(0, 1, 50_000)), 3))    # 0.0: same distribution
print(round(psi(ref, rng.normal(0.5, 1, 50_000)), 3))  # 0.235: mean shifted 0.5 sd
```

The usual rules of thumb are below 0.1 stable, 0.1–0.25 worth investigating, and above 0.25
a significant shift. They are conventions, not statistics, so calibrate them on your own
history. Alternatives include the Kolmogorov–Smirnov test and Jensen–Shannon or Wasserstein
distance. Be careful with significance tests at production volumes: with a million rows, a
KS test flags differences far too small to matter. Effect-size measures like PSI, with
thresholds tuned on past incidents, make better alerts.

## Kinds of drift

| Kind | What changed | Example | Visible without labels? |
| --- | --- | --- | --- |
| **Covariate (data) drift** | `P(x)`: the inputs | A new market launches; mobile share doubles | Yes |
| **Label (prior) drift** | `P(y)`: the base rate | Fraud rate spikes during a holiday | Partly, through prediction drift |
| **Concept drift** | `P(y given x)`: the relationship itself | Fraudsters adapt; a pandemic changes buying behaviour | **No**, only through labelled outcomes |

Covariate drift is the easiest to detect and often the least harmful: if the relationship
holds, a model may extrapolate fine into the new region. Concept drift is the dangerous
kind, because the inputs can look identical while the right answer has changed. Only
quality metrics on fresh labels catch it. That is why it is worth investing in getting
*some* labels quickly: a small sample sent for manual review, or early proxy outcomes.

## Alerting on models

Apply Track 6's discipline: alert on what needs a human, not on every moving number.
Data-quality breaks and freshness failures page someone, because they are usually outages
upstream. Drift on a single feature rarely does; it goes to a dashboard and a daily review.
Quality regressions on labelled data are the strongest signal and should trigger a rollback
or retraining decision. Every alert should name the model version and the segment.

## What to take away

- Service health says nothing about prediction quality; monitor data and predictions too.
- Layer the signals: service health and data quality now, drift in hours, quality when labels arrive.
- Use effect-size drift measures like PSI with thresholds tuned on your own history; raw significance tests flag everything at scale.
- Covariate drift is visible without labels; concept drift is not. Invest in getting some labels fast.
- Page on broken data and freshness; review drift; act on labelled quality regressions.

## References

- Gama et al., [*A Survey on Concept Drift Adaptation*](https://doi.org/10.1145/2523813) (ACM Computing Surveys, 2014)
- Rabanser, Günnemann & Lipton, [*Failing Loudly: An Empirical Study of Methods for Detecting Dataset Shift*](https://arxiv.org/abs/1810.11953) (NeurIPS 2019)
- Breck et al., [*The ML Test Score*](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/) (2017) — the monitoring section of the rubric
- Shankar et al., [*Operationalizing Machine Learning: An Interview Study*](https://arxiv.org/abs/2209.09125) (2022) — how practitioners actually monitor and respond
