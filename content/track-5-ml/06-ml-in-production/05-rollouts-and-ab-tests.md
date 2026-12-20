---
title: "Rollouts & A/B Tests"
description: "How to release a new model without risking everything, and how to tell whether it is really better or just lucky."
track: 5
chapter: 6
page: 5
readMinutes: 5
---

:::info[Prerequisites]
**Serving Patterns**. No statistics needed; the ideas are explained as they come up.
:::

## Better in testing isn't always better in life

Your new fraud model beats the old one on past data. Should you switch?

Not yet. Good results on past data are a promising sign, not proof:

- The old data doesn't show how customers will *react*. A stricter model may annoy good customers until they leave.
- You measured precision and recall, but the shop cares about money.
- Something may simply be broken in the live setup.

So you release in small, safe steps.

## Four steps to a safe release

| Step | What happens | What you learn |
| --- | --- | --- |
| **1. Shadow** | The new model scores every real payment, but its answers are only recorded, never used | Does it work, is it fast enough, and are its scores sensible? Nobody is at risk |
| **2. Canary** | It makes real decisions for about 1% of payments | Does anything go badly wrong? If so, few people are affected |
| **3. A/B test** | Customers are split at random between the old and new models | Is it truly better? |
| **4. Full release** | Everyone gets the new model | Keep watching, with the old one ready |

The canary is named after the birds miners once carried to warn them of gas.

## How an A/B test works

Split customers at random. Group A keeps the old model and group B gets the new one. Because
the split is random, the groups are alike in every other way, so a real difference in results
must come from the model.

Decide four things *before* you start:

1. **What you split.** Usually customers, not payments, so that each person has a consistent experience.
2. **One main measure of success**, such as the share of customers who complete an order.
3. **A few things that must not get worse**, such as speed or complaints. These are **guardrails**.
4. **How long to run.** Use whole weeks, since weekends differ from weekdays.

## Is it real, or just luck?

Flip a fair coin 10 times and you might get 7 heads. That doesn't make the coin unfair. In the
same way, group B may look better by chance. The smaller the difference, the more people you
need before you can trust it.

Suppose 5% of customers complete an order. How many people does each group need?

| Improvement you want to detect | People per group |
| --- | --- |
| 5% → 5.5% (a 10% rise) | about 31,000 |
| 5% → 5.1% (a 2% rise) | about 750,000 |

An effect one-fifth the size needs roughly 25 times as many people. This is why small
improvements are so hard to prove.

```python
from scipy.stats import norm

def people_per_group(old_rate, new_rate):
    # 1.96: accept a 5% risk of a false alarm
    # 0.84: want an 80% chance of spotting a real effect
    z = norm.ppf(0.975) + norm.ppf(0.80)
    spread = old_rate * (1 - old_rate) + new_rate * (1 - new_rate)
    return round(z**2 * spread / (new_rate - old_rate) ** 2)

print(people_per_group(0.05, 0.055))   # 31231
print(people_per_group(0.05, 0.051))   # 752700
```

Two terms from those comments come up often:

- **Significance level**, usually 5%: how often you would announce a winner when the two are really equal.
- **Power**, usually 80%: how often you would spot a real difference of the size you planned for.

A **p-value** belongs with the first. It says how surprising your result would be if the
models were really equal. Below 0.05 is the usual line for calling a result **statistically
significant**. It is *not* the chance that the new model is better.

## Four ways to fool yourself

**Stopping early because it looks good.** Results bounce around at first. If you check 20 times
during a test and stop at the first "significant" result, you'll declare a false winner about
a quarter of the time, not 5%. Choose the length in advance and wait. (Special *sequential*
tests do allow early checks.)

**Measuring too many things.** Look at 20 measures and, on average, one will look significant
by luck alone. That's why you choose a single main measure first.

**Uneven groups.** You asked for a 50/50 split of a million people and got 508,000 and
492,000. That looks close, but chance almost never produces a gap that big at this size.
Something is broken, so fix it before believing any result. This is called a **sample ratio
mismatch**.

**Excitement about anything new.** People may click more just because something changed. Run
the test long enough for that to fade.

## What to take away

- Good results on past data are a reason to test, not a reason to switch.
- Release in steps: shadow, canary, A/B test, everyone.
- Random groups let you credit the difference to the model.
- Small improvements need huge tests. Work out the size first.
- Don't stop early, choose one main measure, and check that the groups are the size you asked for.

## References

- Kohavi, Tang & Xu, [*Trustworthy Online Controlled Experiments*](https://experimentguide.com/) (2020) — the standard book on A/B testing, and very readable
- Fabijan et al., [*Diagnosing Sample Ratio Mismatch in Online Controlled Experiments*](https://doi.org/10.1145/3292500.3330722) (2019)
- Johari et al., [*Always Valid Inference: Continuous Monitoring of A/B Tests*](https://doi.org/10.1287/opre.2021.2135) (2022) — how to check early without fooling yourself
