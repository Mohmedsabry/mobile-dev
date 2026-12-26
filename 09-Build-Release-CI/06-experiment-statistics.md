# Experiment Statistics: A/B Tests You Can Trust

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** file 03 of this phase (feature flags). Phase 16 file 04 covers the Firebase A/B Testing tool itself.

## Why it matters

"Variant B has 8% more bookings, let's ship it." Is that real, or luck? Tools show a number, but they
can't tell you that the test was too small, was stopped too early, or was split incorrectly.

You need only a little statistics to avoid the common mistakes. This file uses simple formulas and one
worked example.

---

## 1. The idea

- Users are split **at random** into A (control) and B (variant). Because the split is random, the only
  systematic difference between the groups is your change.
- Even with no real difference, results differ a bit by chance. Statistics asks: **is this difference
  bigger than chance would normally produce?**

| Term | Simple meaning |
|---|---|
| **Baseline** | today's conversion rate |
| **MDE** (minimum detectable effect) | the smallest change worth detecting |
| **Significance level (α)**, usually 5% | how often you accept seeing an effect that isn't there |
| **Power**, usually 80% | the chance of detecting a real effect of MDE size |
| **p-value** | if there were no real difference, how likely is a result at least this extreme? |
| **Confidence interval** | a range of effect sizes that fit the data |

**A p-value of 0.03 does not mean "97% chance that B is better".** It describes how surprising the data
would be if A and B were the same.

---

## 2. Before the test: how many users?

A useful rule of thumb for conversion rates (α = 5%, power = 80%):

```
users per group ≈ 16 × p × (1 − p) / d²

p = baseline rate      d = absolute change you want to detect
```

| Baseline | Change to detect | Users per group |
|---|---|---|
| 20% | 20% → 22% (d = 0.02) | 16 × 0.16 / 0.0004 = **6,400** |
| 5% | 5% → 5.5% (d = 0.005) | 16 × 0.0475 / 0.000025 = **30,400** |

**Halving the effect you want to detect needs 4 times more users.** This is why small products can't
test small changes.

**Then calculate the time.** With 400 new eligible users a day, 12,800 users take 32 days. If that's
too long, test a bolder change, choose a step with a higher rate, or don't run an A/B test (section 6).

Run for **full weeks**, at least one and preferably two, because weekdays and weekends differ.

---

## 3. Reading the result: a worked example

New booking screen, 6,400 users per group:
- A: 1,280 bookings = 20%
- B: 1,408 bookings = 22%

```kotlin
import kotlin.math.sqrt

fun main() {
    val nA = 6400.0; val nB = 6400.0
    val pA = 1280 / nA; val pB = 1408 / nB
    val diff = pB - pA

    val pooled = (1280 + 1408) / (nA + nB)
    val z = diff / sqrt(pooled * (1 - pooled) * (1 / nA + 1 / nB))

    val se = sqrt(pA * (1 - pA) / nA + pB * (1 - pB) / nB)
    println("z = %.2f".format(z))                                             // 2.78
    println("95%% CI: %.4f to %.4f".format(diff - 1.96 * se, diff + 1.96 * se)) // 0.0059 to 0.0341
}
```

- `z` is above 1.96, so the result is significant at 5% (the p-value is about 0.005).
- The confidence interval says the real improvement is probably **between 0.6 and 3.4 points**.

**Report the interval, not only "it's significant".** Then ask the business question: if the true gain
is only 0.6 points, is it still worth the cost?

**"Not significant" doesn't mean "no effect".** If the interval is −1 to +5 points, you simply don't
know yet.

---

## 4. The mistakes that ruin tests

**Peeking.** Checking every day and stopping at the first p < 0.05 raises false positives far above 5%.
Either fix the size in advance and decide once, or use a method made for continuous checking
(sequential testing). Stopping early because of **harm** (crashes, failed payments) is always fine.

**Too many metrics.** With 20 independent metrics and no real effect, the chance of at least one false
"win" is 1 − 0.95²⁰ ≈ **64%**. Choose **one primary metric** before you start.

**Slicing afterwards.** "It didn't work overall, but it worked for iPhone users in Alexandria" is
usually chance. Treat it as an idea for a new test.

**Sample ratio mismatch (SRM).** You planned 50/50, but got 6,400 and 5,900. That's not normal random
variation. Something is broken, such as B crashing before it logs. Don't trust the result: find the
cause first.

**Wrong unit.** Assign by **user**, not by session, or the same doctor sees both versions. If people
affect each other (doctors and receptionists in one clinic), assign by **clinic**, and remember that
your sample size is then closer to the number of clinics than of users.

**Exposure logged too early.** Count users when they **reach the changed screen**, not at app start.
Otherwise unaffected users hide the effect.

**Novelty.** Existing users may click something just because it's new. Look at whether the effect
fades over time.

---

## 5. A one-page experiment plan

Write this **before** the test starts:

```
Hypothesis:       Showing the next free slot first will increase completed bookings,
                  because patients choose faster.
Primary metric:   bookings completed / users who opened the booking screen
Guardrails:       crash-free rate, cancellations within 24 h, screen load time
Unit and split:   user, 50/50, new and returning
Baseline and MDE: 20%, detect +2 points
Size and length:  6,400 per group, about 5 weeks
Decision rule:    ship if the interval is above 0 and no guardrail gets worse;
                  otherwise keep A
```

**Guardrails** are metrics that must not get worse. More bookings with more cancellations isn't a win.

In Kotlin, keep the assignment stable by hashing `experimentName + userId`. Including the experiment
name stops the same users from always landing in group B (Phase 13 file 07).

---

## 6. When not to A/B test

- **Too few users.** Use usability tests, interviews and support tickets instead (Phase 15 file 09).
- **Obvious fixes.** Just fix the crash.
- **Safety, legal or ethical issues.** Never experiment with medical safety information, consent or
  accessibility. Health experiments may need legal or ethics approval.
- **Can't split fairly,** such as a new price everyone talks about. A staged rollout with before/after
  comparison is weaker evidence, but it's honest if you say so.

A **staged rollout** checks that a release is safe. An **A/B test** checks that a change is better. They
use the same flags but answer different questions.

---

## Pitfalls

- Starting without a sample size or decision rule.
- Stopping when the result looks good.
- Choosing the metric after seeing the data.
- Reading "not significant" as "no difference".
- Ignoring a sample ratio mismatch.
- Shipping a tiny significant gain that costs more to maintain than it brings.

---

## Interview questions

1. What does a p-value mean, and what does it not mean?
2. How do baseline rate and minimum detectable effect change the sample size?
3. Why is peeking a problem, and what are the alternatives?
4. What is a sample ratio mismatch, and what would you do about it?
5. Why do you need guardrail metrics?
6. When would you assign by clinic instead of by user?
7. Your app has 300 users a day. How do you decide whether a new screen is better?

---

## Exercises

1. **Size a test.** Choose a Pro or patient app flow. Estimate its baseline and daily users, then work
   out how long a test would take for +2 points.
2. **Simulate chance.** In Kotlin, simulate 1,000 A/A tests (both groups 20%) and count how many are
   "significant". Expect about 5%.
3. **Simulate peeking.** Repeat exercise 2, but check after every 500 users and stop at the first
   |z| > 1.96. Compare the false positive rate.
4. **Write a plan.** Fill in the template from section 5 for one real idea.
5. **Find the flaw.** For a published A/B test story, check for its sample size, primary metric and
   interval. What's missing?

---

## Resources (with what you'll learn there)

### Tools and articles
- **Sample size calculator** (Evan Miller): https://www.evanmiller.org/ab-testing/sample-size.html
  - Exact sample sizes, to check the rule of thumb.
- **How Not to Run an A/B Test** (Evan Miller): https://www.evanmiller.org/how-not-to-run-an-ab-test.html
  - A short, clear explanation of the peeking problem.
- **Firebase A/B Testing**: https://firebase.google.com/docs/ab-testing
  - Running experiments with Remote Config and reading its reports.

### Books
- **"Trustworthy Online Controlled Experiments"** (Kohavi, Tang and Xu): https://experimentguide.com/
  - The standard book: metrics, SRM, pitfalls and running experiments at scale. **The main source to
    study.**
- **"Naked Statistics"** (Charles Wheelan)
  - Friendly background if statistics is new to you.

---

## Checklist

- [ ] I can explain p-value, power, MDE and confidence interval in simple words
- [ ] I calculate sample size and duration before starting
- [ ] I write one primary metric, guardrails and a decision rule in advance
- [ ] I check for sample ratio mismatch and avoid peeking
- [ ] I report effect size with an interval
- [ ] I know when an A/B test is the wrong tool

## My notes

_Write your 5-line summary here after finishing the file._
