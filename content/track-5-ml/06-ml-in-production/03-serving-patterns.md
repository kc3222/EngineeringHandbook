---
title: "Serving Patterns"
description: "Batch, online and streaming inference — how to choose, what the latency budget buys, and where the model process should live."
track: 5
chapter: 6
page: 3
readMinutes: 4
---

:::info[Prerequisites]
**Model Artifacts & Reproducibility** — the registry the serving layer loads from.
:::

## Three ways to produce a prediction

The first design question isn't the model; it's **when** the prediction has to exist.

| Pattern | How it works | Fits when | Costs |
| --- | --- | --- | --- |
| **Batch** | A scheduled job scores every entity and writes the results to a table or cache; the product reads them | Predictions can be hours old: daily recommendations, churn scores, lead ranking | Stale between runs; scores entities nobody will look at; can't use request-time context |
| **Online** (request/response) | A service scores on demand, inside the user's request | The prediction depends on request-time input: fraud at checkout, search ranking, a typed query | A latency budget, an always-on service, and features available in milliseconds |
| **Streaming** | A consumer scores events as they arrive on a queue and emits results downstream | Near-real-time reaction without a waiting caller: anomaly alerts, feature updates | Stream infrastructure, ordering and replay semantics |

Batch is the default worth starting from. It is the simplest to build, test and roll back,
and failures are visible before any user sees them. Move to online serving only when
freshness or request-time context earns it. A common hybrid precomputes the expensive part
in batch, such as candidate sets or embeddings, and does a cheap online re-rank with
request-time features.

## The latency budget

An online model has a slice of the request's end-to-end budget, and the model itself is
usually not the largest part of it:

- **Feature retrieval** from an online store or downstream services often dominates. Several sequential lookups at a few milliseconds each add up fast, so fetch in parallel and keep the feature count honest.
- **Pre- and post-processing** in Python, such as parsing, encoding and business rules, can cost more than a boosted-tree prediction, which is typically well under a millisecond per row.
- **Tail latency is the number that matters.** Set the budget on p99, not the mean, because a page that calls the model several times sees the tail on most loads.

Levers when the budget is tight, roughly in order of cost: precompute features, cache
predictions for repeated inputs, use a smaller or distilled model, batch concurrent requests
together on the server (essential for GPU models, where per-call overhead dominates), and
compile or export the model to an optimised runtime.

## Where the model runs

| Option | Good for | Watch out for |
| --- | --- | --- |
| **Embedded in the application** (load the model in-process) | Small models, lowest latency, no extra hop | Model releases tied to app releases; memory per replica; language must match |
| **Dedicated model service** (a FastAPI app or a model server such as Triton, TorchServe or a managed endpoint) | Independent deploys, GPU hosting, several consumers | An extra network hop and another service to operate |
| **Batch job** writing to a store | Everything that can be precomputed | Backfills, and keeping the read path's schema stable |

A dedicated service should expose the **model version** in every response and in its logs.
Without it, you can't join predictions to outcomes later, and monitoring and debugging both
depend on that join.

## Always have a fallback

A model endpoint will time out or fail. Decide in advance what the caller does when it does:
a cached previous score, a simple rule, a default, or failing open or closed as the product
requires. The fallback should be explicit in the code and counted in metrics, because a model
silently replaced by its fallback for a week looks healthy on every infrastructure dashboard.

## What to take away

- Choose batch, online or streaming by when the prediction must exist; batch is the simplest default.
- In online serving, feature retrieval and processing usually cost more than inference. Budget on p99.
- Embed small models; run a separate service when you need independent deploys or GPUs.
- Return and log the model version with every prediction.
- Define the fallback for a failed or slow model, and count how often it fires.

## References

- Google Cloud, [*MLOps: Continuous delivery and automation pipelines in machine learning*](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) — batch versus online serving within a pipeline
- Dean & Barroso, [*The Tail at Scale*](https://doi.org/10.1145/2408776.2408794) (CACM, 2013) — why p99 dominates fan-out requests
- [NVIDIA Triton Inference Server — dynamic batching](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html)
