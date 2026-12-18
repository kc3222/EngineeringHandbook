---
title: "Retraining & Feedback Loops"
description: "When to retrain, how to promote a retrained model without trusting it blindly, and how a model's own decisions corrupt the data it learns from next."
track: 5
chapter: 6
page: 7
readMinutes: 4
---

:::info[Prerequisites]
**Monitoring & Drift** — the signals that trigger retraining. **Rollouts & A/B Tests** —
how a candidate earns promotion.
:::

## When to retrain

| Strategy | Trigger | Fits when | Risk |
| --- | --- | --- | --- |
| **Scheduled** | Fixed cadence: daily, weekly, monthly | Steady drift; simple to operate and reason about | Retrains when nothing changed; too slow when something did |
| **Triggered** | A drift or quality alert crosses a threshold | Drift is episodic | Thresholds need tuning; a broken pipeline can look like drift and trigger a retrain on bad data |
| **Continuous / online** | Model updates incrementally on new data | Fast-moving domains such as ads and feeds, with fast labels | Hardest to validate; errors compound quickly |

Most teams should start with a schedule, chosen by measuring how fast quality decays. Train
once, evaluate that frozen model on successive later windows, and see how long it stays
within tolerance. That curve says how often retraining pays, and it's a cheap experiment
almost nobody runs.

## Retraining is a deploy

An automatically retrained model is new code shipping to production and needs the same
gates. A retraining pipeline should:

1. **Validate the input data** before training: schema, volumes, null rates and label distribution against expectations. Retraining on the output of a broken upstream job is how automated pipelines turn an outage into a bad model.
2. **Train with the same recorded code and configuration**, producing a versioned artifact with its lineage.
3. **Evaluate against the current production model** on the same recent held-out window, overall *and per segment*. Promotion requires beating it, or at least not losing, with no segment regressing past a tolerance.
4. **Run behavioural checks**: known critical examples, invariances the model must respect, and sanity bounds on the prediction distribution.
5. **Promote through the registry**, via shadow or canary for anything beyond a routine refresh, and keep the previous version one alias change away.

## Feedback loops

Many models influence the data they will later be trained on, and this is where production
ML departs furthest from textbook ML.

- **Selection bias from your own decisions.** A credit model approves some applicants and rejects the rest. Only the approved ones generate repayment labels, so the next model learns only from people the last one liked. It can never discover that a rejected group would have repaid.
- **Exposure and position bias.** A recommender only gets clicks on items it showed, and more on items it showed higher. Retraining on those clicks teaches it that what it already ranked highly is what users want, and the loop narrows toward popular items.
- **Users adapting to the model.** A fraud or spam model changes adversaries' behaviour. That is concept drift the model caused, and the old training data now describes attacks that no longer happen.

Mitigations, none of them free:

- **Exploration.** Show or approve a small random or uncertainty-driven slice, so labels exist outside the model's own choices.
- **Log the decision and its probability.** If you record what the model chose and how likely it was to choose it, later training can reweight by inverse propensity to correct the bias.
- **Hold-out groups.** A small population kept on a fixed policy or no model gives an unbiased baseline over time.
- **Position-aware training** for rankers, which models the effect of rank separately from relevance.

## The system around the model

Most of the code in an ML system is not the model. It is data collection, validation,
feature computation, serving, monitoring and configuration. That surrounding system is where
ML technical debt accumulates: undeclared consumers of a model's output, pipelines nobody
owns, and features nobody can remove because nobody knows what depends on them. Keep
lineage, give every model and feature an owner, and delete models and features that no
longer earn their place.

## What to take away

- Measure how fast a frozen model decays before choosing a retraining cadence.
- Treat retraining as a deploy: validate data, compare per segment with production, and promote through the registry with rollback ready.
- A model's decisions shape its future training data. Expect selection, position and adversarial feedback loops.
- Exploration, logged propensities and hold-out groups are the tools for breaking those loops.
- The model is a small part of the system; the debt is in the pipelines around it.

## References

- Sculley et al., [*Hidden Technical Debt in Machine Learning Systems*](https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS 2015) — feedback loops and undeclared consumers
- Breck et al., [*Data Validation for Machine Learning*](https://mlsys.org/Conferences/2019/doc/2019/167.pdf) (MLSys 2019) — validating training data before it reaches the model
- Joachims, Swaminathan & Schnabel, [*Unbiased Learning-to-Rank with Biased Feedback*](https://doi.org/10.1145/3018661.3018699) (WSDM 2017) — propensity weighting for position bias
- Perdomo, Zrnic, Mendler-Dünner & Hardt, [*Performative Prediction*](https://arxiv.org/abs/2002.06673) (ICML 2020) — models that change the distribution they predict
