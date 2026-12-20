---
title: "Feature Pipelines & Stores"
description: "The model needs the same inputs in training and in real life. Why that is harder than it sounds, and how to get it right."
track: 5
chapter: 6
page: 4
readMinutes: 4
---

:::info[Prerequisites]
**Features & Pipelines** (Chapter 5) — what a feature is, and what leakage means. **Serving
Patterns** — batch versus online.
:::

## The same number, calculated twice

One of the fraud model's best inputs is *how many payments this card made in the last hour*.
You need that number in two places:

- **For training:** for millions of old payments, what was the count *at that time*?
- **For live use:** for this one payment, what is the count *right now*, within milliseconds?

These are such different jobs that they often get written twice: a data scientist writes a
query over the history, and an engineer writes code for the live service. Then small
differences creep in. One version counts refused payments and the other doesn't. One uses
UTC and the other local time.

The model learned from one definition and is being fed another. Nothing crashes; predictions
just get worse. This is **training–serving skew**.

## The fix: one definition, two copies

Write the calculation once, and store the results in two places:

| | Offline store | Online store |
| --- | --- | --- |
| Holds | The full history | Only the latest value |
| Built for | Reading millions of rows | Reading one value very quickly |
| Used in | Training | Live predictions |
| Typical technology | A data warehouse | A fast key-value store such as Redis |

A **feature store** is a tool that manages this for you; Feast is an open-source one. A small
team may not need one. A shared piece of code and a job that fills both places can be enough.
What matters is having *one* definition.

## Don't let the model see the future

Building the training data has its own trap. Here is one card's history:

| Time | Payments in the last hour |
| --- | --- |
| 09:00 | 1 |
| 11:30 | 4 |
| 12:30 | 9 |

A payment at **12:00** turned out to be fraud. Which count belongs with it in the training
data?

It's 4. At 12:00, the latest count available was the one from 11:30. The 9 hadn't happened
yet. If you simply attach the newest value, the model trains on information from the future.
It looks brilliant in testing and disappoints once live, because real payments don't come with
tomorrow's data.

The correct method is called a **point-in-time join**: for each event, take the latest value
known *at or before* that moment. In pandas, that's `merge_asof`:

```python
import pandas as pd

payments = pd.DataFrame({
    "card": ["A"],
    "time": pd.to_datetime(["2026-03-01 12:00"]),
    "fraud": [1],
})
history = pd.DataFrame({
    "card": ["A", "A", "A"],
    "time": pd.to_datetime(["2026-03-01 09:00", "2026-03-01 11:30",
                            "2026-03-01 12:30"]),
    "payments_last_hour": [1, 4, 9],
})

# Both tables must be sorted by time
training = pd.merge_asof(payments, history, on="time", by="card")
print(training["payments_last_hour"][0])   # 4
```

One detail catches people out. Use the time when the value became **available**, not the time
it describes. If yesterday's total is calculated by a job that finishes at 3 a.m., a payment
at 1 a.m. couldn't have used it.

## Old values

How up to date a feature is, is called its **freshness**. Two rules:

**Train with values as old as the ones you'll really have.** If the live system uses a number
updated once a night, train on last night's number too. Training on up-to-the-second values
teaches the model to rely on something it won't get.

**Watch for updates that stop.** If the job that fills the online store fails, the store
doesn't become empty. It keeps returning the last value, which gets older and older, with no
error. So track the *age* of each feature and raise an alert when it gets too old.

## What to take away

- Features are needed twice: history for training, the latest value for live use.
- Define each feature once. Two versions will drift apart.
- A point-in-time join uses only what was known at that moment.
- Train with data as fresh as you'll have in real life, no fresher.
- Alert when features stop updating, because nothing else will tell you.

## References

- [Feast — point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) — the same idea, with diagrams
- [pandas — `merge_asof`](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html)
