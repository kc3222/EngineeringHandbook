---
title: "Monitoring & Drift"
description: "The world changes but the model doesn't. How to notice, even before you know which predictions were right."
track: 5
chapter: 6
page: 6
readMinutes: 5
---

:::info[Prerequisites]
**Metrics & Imbalanced Data** (Chapter 5) — precision and recall. This chapter's overview —
why models fail quietly.
:::

## Why a good model gets worse

A trained model is like a map: accurate on the day it was drawn. Then roads get built, and the
map stays the same.

Our fraud model learned from last year's payments. Since then the shop opened in a new
country, and fraudsters found new tricks. The model hasn't changed, but the world has. That
change is called **drift**.

## The awkward part: answers come late

The obvious plan is to check how often the model is right. But you often don't know yet. A
stolen card may be reported only weeks later. If you wait for that, you lose weeks of money.

So you watch several things, from quick hints to slow proof:

| Watch | Example warning sign | How soon you know |
| --- | --- | --- |
| **The service** | Slow or failing requests; the fallback used often | Immediately |
| **The incoming data** | Half the "country" values are suddenly blank | Immediately |
| **The inputs' usual pattern** | Typical payment rises from 40 to 90 | Hours |
| **The model's scores** | It usually flags 2% of payments, and today it's 9% | Hours |
| **Real results** | Recall falls from 80% to 60% | Weeks |

Only the last row *proves* that the model is worse. The others are hints that tell you where to
look.

If you can do only a little, start with the second and fourth rows. Broken incoming data is a
very common cause of trouble, and the model's own scores react to most problems.

Also look at groups separately: by country, by type of phone. The overall number can look fine
while one small group is going badly wrong.

## Three kinds of drift

| Kind | What changed | Example |
| --- | --- | --- |
| **Data drift** | The inputs | Many customers from a new country |
| **Label drift** | How common the answer is | Twice as much fraud in December |
| **Concept drift** | What the inputs *mean* | Small payments used to be safe; now thieves test stolen cards with them |

Concept drift is the dangerous one. The payments can look exactly as they did before. It's the
right *answer* that changed, so watching the inputs won't reveal it. You need real results.

That's why it's worth getting some answers early. For example, have people check 100 random
payments each day.

## Putting a number on drift

To compare "then" and "now", sort values into ranges and compare the share in each. Here are
payment amounts, with ranges chosen so that each held a quarter of the training data:

| Amount | In training | This week |
| --- | --- | --- |
| Under 20 | 25% | 10% |
| 20 to 50 | 25% | 20% |
| 50 to 100 | 25% | 30% |
| Over 100 | 25% | 40% |

Payments have clearly grown. The **Population Stability Index** (PSI) turns such a table into
one number: zero if the columns match, and larger the more they differ.

```python
import numpy as np

def psi(before, now):
    before, now = np.array(before), np.array(now)
    return ((now - before) * np.log(now / before)).sum()

print(round(psi([0.25, 0.25, 0.25, 0.25],
                [0.10, 0.20, 0.30, 0.40]), 2))   # 0.23
```

(If a range is empty, swap its 0 for a tiny number first, because you can't divide by zero.)

| PSI | Common reading |
| --- | --- |
| Below 0.1 | Little change |
| 0.1 to 0.25 | Some change; take a look |
| Above 0.25 | Big change; investigate |

These limits are habits, not laws. Compare with how much your own data normally moves from week
to week.

You may also meet statistical tests for this job, such as the **Kolmogorov–Smirnov test**. With
millions of rows, they report even tiny, harmless changes as "significant". For alerts, *how
big* the change is matters more than whether one exists.

## What should wake someone up?

If every small change sends an alert, people stop reading them.

- **Act now:** incoming data is broken, features have stopped updating, or the service is failing.
- **Look this week:** an input has drifted.
- **Decide what to do:** real results have got worse. Go back to an older model, or retrain.

## What to take away

- The world changes and the model doesn't. That's drift.
- Real results are the proof, but they come late, so also watch the data and the scores.
- Data drift shows up in the inputs. Concept drift doesn't, so you need real answers to see it.
- PSI measures how far a pattern has moved.
- Send urgent alerts only for things someone must fix now.

## References

- Gama et al., [*A Survey on Concept Drift Adaptation*](https://doi.org/10.1145/2523813) (2014)
- Breck et al., [*The ML Test Score*](https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/) (2017) — a checklist that includes monitoring
