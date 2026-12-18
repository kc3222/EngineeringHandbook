---
title: "Feature Pipelines & Stores"
description: "One feature definition, two stores: why online and offline features drift apart, and the point-in-time join that keeps training honest."
track: 5
chapter: 6
page: 4
readMinutes: 4
---

:::info[Prerequisites]
**Features & Pipelines** (Chapter 5) — training–serving skew and point-in-time leakage.
**Serving Patterns** — why online features have a latency budget.
:::

## Two consumers, opposite needs

The same feature, "number of transactions by this card in the last hour", is needed twice:

| | Training | Online serving |
| --- | --- | --- |
| Reads | Millions of historical rows at once | One entity, now |
| Needs | The value **as it was** at each past timestamp | The value **as it is**, within milliseconds |
| Storage | Warehouse or lake (columnar, cheap, slow) | Key-value store (Redis, DynamoDB, Bigtable; fast, expensive) |

Building the two paths separately means writing the feature twice, usually in two languages
by two people, and training–serving skew follows almost by construction. A **feature store**
(Feast, Tecton, and the managed ones in most cloud ML platforms) is the pattern that fixes
this: one feature definition, materialised into an **offline store** for training and an
**online store** for serving, with a single transformation path feeding both.

You don't need the product to use the pattern. What matters is the property: **one
definition, computed once, read two ways.** A small team can get most of it from a shared
feature library and a scheduled job that writes the latest values to a cache.

## The point-in-time join

Building a training set means joining each labelled event to the feature values that were
known **at that event's timestamp**. Not the latest values, and not values computed with
data that arrived afterwards. Getting this wrong leaks the future into training. The model
looks excellent offline and degrades the day it launches.

The operation is an "as-of" join: for each event, take the most recent feature row at or
before the event time.

```python
import pandas as pd

events = pd.DataFrame({
    "card": ["A", "A", "B"],
    "ts": pd.to_datetime(["2026-03-01 10:00", "2026-03-01 12:00",
                          "2026-03-01 11:00"]),
    "is_fraud": [0, 1, 0],
}).sort_values("ts")

features = pd.DataFrame({
    "card": ["A", "A", "A", "B"],
    "ts": pd.to_datetime(["2026-03-01 09:00", "2026-03-01 11:30",
                          "2026-03-01 12:30", "2026-03-01 08:00"]),
    "txn_count_1h": [1, 4, 9, 2],
}).sort_values("ts")

train = pd.merge_asof(events, features, on="ts", by="card",
                      direction="backward")
print(train)
```

The 12:00 event for card A gets `txn_count_1h = 4`, the value written at 11:30. The 12:30
value of 9 is in the table but was not yet known at 12:00. A plain join on `card`, or a
join to "the latest snapshot", would have handed the model that 9.

Two refinements matter in practice. Use the time the feature value **became available**,
not the time of the underlying event, because a value computed by a nightly job isn't known
until the job finishes. And set a maximum staleness (`tolerance` in `merge_asof`), so a
feature row that is weeks old is treated as missing rather than current.

## Freshness is a feature property

Each feature has a freshness: how old its value can be at serving time. A daily batch
aggregate is up to a day stale; a streaming aggregate is seconds stale. Two rules follow:

- **Train with the staleness you will serve with.** If production reads a value refreshed nightly, the training join should use the value as of the previous night's run, not the exact event time. Otherwise the model learns from fresher data than it will ever see.
- **Monitor freshness directly.** A pipeline that stops updating keeps serving its last values. Nothing errors; the features just go stale. Track the age of the newest value per feature as a metric, with an alert on it.

## What to take away

- Training needs history as it was; serving needs the present, fast. That gives two stores and one definition.
- Build training sets with point-in-time (as-of) joins keyed on when each value became available.
- Train with the same staleness you will serve with.
- Monitor feature freshness, because a stopped pipeline fails silently.

## References

- [pandas — `merge_asof`](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html)
- [Feast — point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) and [architecture overview](https://docs.feast.dev/getting-started/architecture)
- Google, [*Rules of Machine Learning*](https://developers.google.com/machine-learning/guides/rules-of-ml) — rules 29–37 on training–serving skew
