---
title: "Retraining & Feedback Loops"
description: "When to update a model, how to do it safely, and what goes wrong when a model learns from its own decisions."
track: 5
chapter: 6
page: 7
readMinutes: 4
---

:::info[Prerequisites]
**Monitoring & Drift** — why models get worse. **Rollouts & A/B Tests** — releasing a new model
in steps.
:::

## Keeping the model up to date

The last page showed that models go out of date. The usual cure is **retraining**: run the same
training again on newer data.

### How often?

| Approach | How it works | Watch out for |
| --- | --- | --- |
| **On a schedule** | Every week or month | May be too slow if something changes suddenly |
| **When something changes** | Monitoring reports a drop | Broken data can look like a change, and you'd retrain on garbage |
| **Constantly** | The model updates with each new example | Hard to check, and mistakes spread fast |

A schedule is the best place to start. To choose one, try a simple experiment with old data:
train a model on January, then test that same model on February, March, April and so on. If it's
still good in March and poor by May, retrain about every two months.

## Treat every retrained model as a new release

It's tempting to let retraining run by itself and replace the old model each time. But a
retrained model can be *worse*, for example if last week's data was damaged. Check it first:

1. **Check the data.** Is there roughly the usual amount? Are there unusual blanks? Is the share of fraud believable?
2. **Train**, recording the code, data and settings.
3. **Compare with the current model** on the same recent data that neither has trained on. Check groups too: better overall but much worse for one country isn't a win.
4. **Try some cases you're sure about.** An obvious fraud should still be caught.
5. **Release in steps**, and keep the old version ready.

All of this can be automated. What matters is that a failed check *stops* the release.

## When a model learns from itself

Here is a problem that's easy to miss. The model's decisions affect which data you collect, and
that data trains the next model. This circle is called a **feedback loop**.

### Example 1: the loan you never gave

A bank's model rejects some applicants. Those people never get a loan, so the bank never
learns whether they would have paid it back. The next model is trained only on people the first
one approved.

If the first model was wrong about some group, no data will ever show it. The mistake becomes
permanent. This is **selection bias**.

Our fraud model does the same: once it blocks a payment, you may never find out whether it was
really fraud.

### Example 2: popular because it was shown

A shop recommends ten products. Customers mostly click what's at the top, partly because it *is*
at the top. The next model sees those clicks and concludes that the top products are the best.
They stay at the top, and good products further down never get a chance. The effect of being
placed higher is called **position bias**.

### Example 3: people push back

Fraudsters notice what gets blocked and change their methods. By working well, the model made
its own training data out of date.

### Breaking the loop

- **Let a few through at random.** Approve a small random share of payments the model would block, within a loss you can afford. Now you learn what would have happened. This is called **exploration**.
- **Write down each decision and how likely it was.** If a blocked-type payment had a 1 in 100 chance of getting through, each one that did can stand in for 100 like it. Counting it 100 times in training corrects the imbalance. This is **inverse propensity weighting**.
- **Keep a comparison group.** Leave a small group on a simple fixed rule, so you always have something the model hasn't influenced.

Each has a cost, usually some money lost or some worse recommendations. You're paying for honest
data.

## Look after the whole system

Over the years, models pile up. Nobody remembers who uses which score, or whether a feature can
be deleted. Three habits help:

- Give every model and feature a named owner.
- Keep a list of who uses each model's output.
- Delete what's no longer useful.

## What to take away

- Start with scheduled retraining, and choose the interval by testing how quickly an old model fades.
- A retrained model is a new release: check the data, compare, then roll out in steps.
- Models shape the data they later learn from, and that can hide their mistakes.
- A little randomness, careful records and a comparison group keep the data honest.

## References

- Breck et al., [*Data Validation for Machine Learning*](https://mlsys.org/Conferences/2019/doc/2019/167.pdf) (2019) — checking data before retraining
- Joachims, Swaminathan & Schnabel, [*Unbiased Learning-to-Rank with Biased Feedback*](https://doi.org/10.1145/3018661.3018699) (2017) — position bias and how to correct it
