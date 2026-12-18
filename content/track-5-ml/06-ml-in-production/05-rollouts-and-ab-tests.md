---
title: "Rollouts & A/B Tests"
description: "Shadow, canary and controlled experiments — how a new model earns its place, how much traffic that takes, and the mistakes that make an A/B test lie."
track: 5
chapter: 6
page: 5
readMinutes: 5
---

:::info[Prerequisites]
**Serving Patterns** — model versions in responses. **Validation Discipline** (Chapter 4)
— the offline evaluation that comes first.
:::

## Offline wins are hypotheses

A better validation score says the new model fits historical data better. It doesn't say
users will behave better. Offline and online metrics diverge for ordinary reasons. The
offline metric is a proxy, such as log-loss for a click model, while the business metric is
revenue or retention. The historical data was produced by the *old* model's choices. And
users react to what they're shown. Treat an offline improvement as a reason to run an online
test, not as a result.

## Rolling out in stages

| Stage | What happens | What it proves | What it can't |
| --- | --- | --- | --- |
| **Shadow** | The new model scores live traffic in parallel; its outputs are logged, not used | It runs, meets latency, and makes sensible predictions on real inputs; you can diff it against production | Anything about user impact, since users never see it |
| **Canary** | A small slice of traffic (say 1–5%) is served by the new model | No errors, latency or obvious business regressions at small blast radius | Small effects; the slice is too small to measure them |
| **A/B test** | Users are randomised between old and new for a fixed duration | Causal effect on the metrics you chose, with a confidence interval | Long-term effects beyond the test window |
| **Ramp and hold-out** | Roll out to 100%, optionally keeping a small long-term hold-out | Effects that build slowly, such as novelty wearing off or retention | — |

Shadow mode is cheap and catches a large class of bugs, including skewed features,
inverted labels, unit errors and latency blowups, before any user is exposed. It is worth
running for every model change.

## Designing the experiment

Decide these before the test starts and write them down:

- **The unit of randomisation.** Usually the user, so one person sees one variant consistently. Randomising by request lets the same user see both, which contaminates any metric about behaviour over time.
- **One primary metric** the decision rides on, plus **guardrail metrics** that must not regress (latency, error rate, complaints, revenue). Many metrics with no primary one invites picking whichever moved.
- **The minimum effect worth detecting**, which sets the sample size.
- **The duration**, in whole weeks, so day-of-week patterns are balanced.

Sample size for comparing two conversion rates follows from the effect you need to see,
the significance level `α` and the power `1 − β`:

```python
from scipy.stats import norm

def users_per_arm(p_base, rel_lift, alpha=0.05, power=0.8):
    p_new = p_base * (1 + rel_lift)
    z = norm.ppf(1 - alpha / 2) + norm.ppf(power)
    var = p_base * (1 - p_base) + p_new * (1 - p_new)
    return int(z**2 * var / (p_new - p_base) ** 2) + 1

print(users_per_arm(0.05, 0.02))   # 752700: 2% relative lift on 5%
print(users_per_arm(0.05, 0.10))   # 31231: 10% relative lift on 5%
```

Detecting a 2% relative lift on a 5% conversion rate takes roughly 750,000 users *per arm*;
a 10% lift takes about 31,000. The required sample grows with the inverse square of the
effect, which is why small improvements are expensive to prove. When traffic is short,
variance reduction such as CUPED (adjusting the metric using each user's pre-experiment
behaviour) can cut the required sample substantially.

## How A/B tests lie

- **Peeking.** Checking significance every day and stopping the first time `p < 0.05` inflates the false-positive rate far beyond 5%. With twenty looks at an A/A test, about a quarter of runs declare a winner. Fix the sample size in advance, or use a sequential method designed for continuous monitoring.
- **Sample ratio mismatch (SRM).** If a 50/50 split delivers 50.8/49.2 on a million users, something in assignment or logging is broken, and the result can't be trusted however good it looks. Check it with a chi-squared test before reading any metric.
- **Multiple comparisons.** Twenty metrics at `α = 0.05` will produce about one false "win" by chance. That is why the primary metric is fixed up front.
- **Novelty and primacy effects.** Users react to change itself. Early results may not persist, which is what a longer test or a hold-out is for.
- **Interference.** When users affect each other, as in marketplaces, social feeds or shared inventory, the treatment leaks into control and per-user randomisation is biased. These settings need cluster or switchback designs.

```python
from scipy.stats import chisquare

def srm_p_value(n_control, n_treatment, expected_share=0.5):
    total = n_control + n_treatment
    expected = [total * (1 - expected_share), total * expected_share]
    return chisquare([n_control, n_treatment], f_exp=expected).pvalue

print(srm_p_value(500_000, 500_000))   # 1.0, balanced
print(srm_p_value(508_000, 492_000))   # far below 0.001, broken
```

## Faster comparisons for rankers

For ranking and recommendation, **interleaving** merges the two rankers' results into one
list per user and credits whichever model's items get clicked. Each user compares both
models directly, so it often needs far less traffic than an A/B test to decide which ranker
is better. It doesn't measure the size of a business effect, so it is typically used to
shortlist candidates before a full A/B test.

## What to take away

- An offline win is a hypothesis; the online test is the evidence.
- Shadow, then canary, then A/B, then ramp. Shadow mode is cheap and catches most bugs.
- Fix the unit, primary metric, guardrails, minimum detectable effect and duration before starting.
- Sample size scales with one over the effect squared; small lifts need very large tests.
- Don't peek without a sequential method, and check sample ratio mismatch before reading results.

## References

- Kohavi, Tang & Xu, [*Trustworthy Online Controlled Experiments*](https://experimentguide.com/) (Cambridge University Press, 2020) — the standard practical reference
- Fabijan et al., [*Diagnosing Sample Ratio Mismatch in Online Controlled Experiments*](https://doi.org/10.1145/3292500.3330722) (KDD 2019)
- Deng, Xu, Kohavi & Walker, [*Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data*](https://doi.org/10.1145/2433396.2433413) (WSDM 2013) — CUPED
- Johari, Koomen, Pekelis & Walsh, [*Always Valid Inference: Continuous Monitoring of A/B Tests*](https://doi.org/10.1287/opre.2021.2135) (Operations Research, 2022) — peeking and sequential tests
- Chapelle, Joachims, Radlinski & Yue, [*Large-Scale Validation and Analysis of Interleaved Search Evaluation*](https://doi.org/10.1145/2094072.2094078) (ACM TOIS, 2012)
