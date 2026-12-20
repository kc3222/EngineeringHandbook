---
title: "Serving Patterns"
description: "Three ways to get predictions to the people who need them: ahead of time, on request, or as events arrive."
track: 5
chapter: 6
page: 3
readMinutes: 4
---

:::info[Prerequisites]
**Model Artifacts & Reproducibility** — the live system loads an approved model version.
:::

## What serving means

**Serving** a model means making its predictions available to the rest of your software. The
first thing to decide is *when* each prediction gets made.

Think of three ways to get food:

| Pattern | Food | Model |
| --- | --- | --- |
| **Batch** | Meals cooked on Sunday, eaten all week | Score everyone overnight, save the results, look them up later |
| **Online** | A restaurant cooks when you order | Score one item at the moment someone needs it |
| **Streaming** | A conveyor belt: each item is handled as it passes | Score each event as it arrives, with nobody waiting for the answer |

### Batch: ahead of time

Every night, a job scores all customers and writes the results to a table. The website just
reads that table.

- **Good for** "which customers might cancel this month?" An answer from last night is fine.
- **Advantages:** simplest to build, and you can check the results before anyone sees them.
- **Limits:** it can't know about anything that happened since last night.

### Online: on request

A customer clicks "pay". The shop sends the payment to the model and waits for a score before
accepting it.

- **Good for** our fraud model. The payment didn't exist last night, so it can't be scored in advance.
- **Cost:** it must be fast, and it must always be running.

### Streaming: as events arrive

Each payment is also put on a queue. A program reads the queue and updates things like "number
of payments from this card in the last hour".

- **Good for** reacting within seconds when nobody is waiting on the answer.
- **Cost:** queues are another system to run and understand. Track 6's **Event-Driven Systems** covers them.

**Start with batch if you can.** Move to online only when the prediction needs information
that doesn't exist until the request arrives. You can also mix them: prepare the slow parts
overnight and do a quick final step on request.

## Where does the time go?

The shop says the fraud check may take at most 100 milliseconds. That limit is the **latency
budget**. An illustrative breakdown:

| Step | Time |
| --- | --- |
| Look up the card's recent history | 40 ms |
| Travel over the network | 15 ms |
| Prepare the inputs | 5 ms |
| Run the model | 2 ms |

The model is the fastest step. With tree models this is common: *fetching the inputs* takes
the time. So the first improvement is usually to make lookups faster, or to do several at once
rather than one after another. Very large neural networks are different, and there the model
itself can dominate.

**Look at the slow cases, not the average.** If the average is 60 ms but one payment in a
hundred takes 2 seconds, thousands of customers a day may be left waiting. Teams therefore
track **p99**: the time that 99% of requests beat.

## Where does the model live?

- **Inside the application.** The shop's own code loads the model. There is no network trip, so it is fast. But updating the model means releasing the application again.
- **In its own service.** The application calls it over the network. That adds a few milliseconds, but the model can be updated separately, shared by several applications, and given its own GPU.

Small model and one user: put it inside. Large model or several users: make it a service.

Either way, **record the model version with every prediction**. When someone asks next month
why a payment was blocked, you will need to know which model decided.

## What if the model doesn't answer?

Sooner or later it will be slow or down. Decide in advance what the shop does then. That plan
is the **fallback**:

- Accept the payment, and check it by hand later.
- Use a simple rule, such as "block anything over 5,000".
- Refuse the payment.

Which is right is a business decision, not a technical one. Whatever you choose, **count how
often it happens**. Otherwise the model could be down for a week while everything looks
normal.

## What to take away

- Batch is ahead of time, online is on request, streaming is as events arrive. Prefer batch when it's enough.
- With small models, fetching the inputs is usually slower than running the model.
- Measure the slow cases (p99), not only the average.
- Log the model version with each prediction.
- Plan a fallback, and count how often it is used.

## References

- Google Cloud, [*MLOps: Continuous delivery and automation pipelines in machine learning*](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- Dean & Barroso, [*The Tail at Scale*](https://doi.org/10.1145/2408776.2408794) (2013) — why the slow cases matter so much
