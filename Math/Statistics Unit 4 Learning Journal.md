---
layout: default
title: Statistics Unit 4 Learning Journal
permalink: /math/statistics-unit-4-journal/
section: Mathematics
summary: Real-time learning record for AP Statistics Unit 4, inference for quantitative data: means.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Mathematics
unit: Statistics Unit 4
---

# Statistics Unit 4 Learning Journal

## Unit purpose

记录 AP Statistics Unit 4 “Inference for quantitative data: means”的实际 Khan Academy 学习过程，包括抽样分布、t 区间、单总体均值检验、两总体均值差、配对测量、错误和订正。这里记录的是本次练习中实际看到和提交的内容，不把练习完成、课程 mastery 或进入 quiz 直接当成独立掌握证明。

## Progress dashboard

| Topic | Last updated | Next step |
| --- | --- | --- |
| Sampling distributions for sample means | 2026-11-02 | Recalculate the center and standard error without looking at the formula. |
| One-sample t intervals | 2026-11-02 | Recheck conditions, degrees of freedom, and the meaning of a confidence interval. |
| One-sample t tests | 2026-11-02 | Practice the full chain: hypotheses → conditions → statistic → P-value → conclusion. |
| Differences of two sample means | 2026-11-02 | Keep the order of the difference and distinguish independent groups from paired measurements. |
| Quiz 4 and Unit 4 test | 2026-11-02 | Quiz 4 was started; question 1 was correct and question 2 had 2.24 entered but was not submitted in this record. |

## Key knowledge and vocabulary

| Concept or term | My current explanation | Example or connection |
| --- | --- | --- |
| Sampling distribution | The distribution of a statistic over repeated samples of the same size. | A sample mean has its own center and standard error. |
| Standard error of a sample mean | The standard deviation of the sample-mean distribution: \(\sigma_{\bar X}=\sigma/\sqrt n\). | Increasing \(n\) makes the sampling distribution narrower. |
| t interval | An interval for a population mean using the sample standard deviation and a t critical value. | The degrees of freedom are usually \(n-1\). |
| Conditions for a t procedure | Randomness, independence, and a reasonable normal/large-sample condition. | A sample without replacement should be less than 10% of the population for independence. |
| Test statistic | A standardized distance between the sample statistic and the null value. | \(t=(\bar x-\mu_0)/(s/\sqrt n)\). |
| P-value | The probability, assuming the null hypothesis is true, of a result at least as extreme as the observed one in the alternative direction. | The alternative hypothesis determines the tail. |
| Difference of sample means | For independent samples, subtract the centers in the stated order and add variance terms. | \(\mu_{\bar X_1-\bar X_2}=\mu_1-\mu_2\). |
| Paired measurements | Two measurements from the same people are linked, so they are not independent samples. | The same students’ midterm and final scores are paired. |
| 10% condition | A sample less than 10% of its population can usually be treated as independent when sampling without replacement. | \(20/125=16\%\) fails, while \(20/250=8\%\) passes. |

## Learning records

### Learning record — 2026-11-02 — Starting Unit 4 and mapping the inference workflow

#### question

现在直接进入下一个 unit，并把间隔时间改为 5 秒，适当减少错误数量，提速。

#### respond

The session moved directly into Khan Academy AP Statistics Unit 4, “Inference for quantitative data: means.” The working sequence was sampling distributions, confidence intervals, significance tests, differences of two sample means, and the later quizzes. Each browser interaction was separated by at least 5 seconds. Videos were kept paused so the tab did not play sound.

The important workflow is not just selecting an answer: identify the parameter, check conditions, choose the statistic or interval, interpret the tail or confidence level, and then state the conclusion in context.

#### reflection

I was trying to speed up, but the unit still has several connected steps. The 5-second interval reduces waiting without removing the need to read the formula and check whether the data are paired. The next records should preserve actual mistakes instead of making the journal look like a perfect completion certificate.

### Learning record — 2026-11-02 — Sample means, standard errors, and Quiz 1

#### question

How do the mean and standard deviation of a sample mean work, and what happens when the sample size changes?

#### respond

For a sample mean, the center stays at the population mean:

\[
\mu_{\bar X}=\mu.
\]

The standard deviation of the sampling distribution is the standard error:

\[
\sigma_{\bar X}=\frac{\sigma}{\sqrt n}.
\]

The exercises for the mean and standard deviation of sample means and for probabilities with sample means were completed 4/4. Quiz 1 was also completed with 5/5 correct. The main interpretation is that larger samples reduce the spread of sample means, but they do not automatically move the center away from \(\mu\).

#### reflection

The first common trap is treating \(\sigma\) as if it were already the standard error. I need to divide by \(\sqrt n\), not by \(n\), and I need to describe a distribution of sample means rather than an individual measurement.

### Learning record — 2026-11-02 — Conditions, critical values, and a t interval

#### question

Why do I need conditions before constructing a t interval for a population mean, and how does the critical value enter the interval?

#### respond

The t interval has the general form

\[
\bar x\pm t^*\frac{s}{\sqrt n}.
\]

Before using it, check that the sample is random or representative, observations can be treated as independent, and the distribution is reasonably normal or the sample is large enough. When sampling without replacement, the 10% condition is useful for independence. The critical value \(t^*\) depends on the confidence level and the degrees of freedom \(df=n-1\). The practice sets for the conditions, finding \(t^*\), and calculating a t interval were completed 4/4.

Quiz 2 initially showed 4/5 because I missed one condition question. I retried the quiz and the new attempt displayed 5/5 correct; the conditions, critical value, and t-interval skills were shown as proficient afterward.

#### reflection

The important correction was not merely changing an option. I had to separate the 10% independence condition from the normality condition and remember that a t interval uses the sample standard deviation \(s\), not a known population standard deviation \(\sigma\). The first quiz score is part of the learning history even though the retry was successful.

### Learning record — 2026-11-02 — Hypotheses and conditions for a one-sample t test

#### question

How should I write hypotheses for a test about one population mean, and what conditions must be checked?

#### respond

The null hypothesis contains the claimed equality, such as \(H_0:\mu=\mu_0\). The alternative hypothesis follows the claim being investigated: \(H_a:\mu>\mu_0\), \(H_a:\mu<\mu_0\), or \(H_a:\mu\ne\mu_0\). The equality belongs in the null hypothesis, not in the alternative.

The conditions practice checked random sampling, independence, and a normal/large-sample condition. The hypothesis-writing exercise and the conditions exercise were each completed 4/4 and both were shown as proficient. Quiz 3 was completed 5/5 correct.

#### reflection

I need to read “more than,” “less than,” and “different from” before writing symbols. A likely recurring error is writing \(H_a:\mu\ge\mu_0\) or putting the equality into both hypotheses. The correction is to keep the null as the equality baseline and let the alternative describe the direction of evidence.

### Learning record — 2026-11-02 — One-sample t statistic and P-value

#### question

How do I calculate the t statistic and decide which tail is used for the P-value?

#### respond

The one-sample t statistic is

\[
t=\frac{\bar x-\mu_0}{s/\sqrt n}.
\]

The numerator is the observed difference from the null mean, and the denominator is the estimated standard error. The practice for calculating the t statistic was completed 4/4. The P-value practice was also completed 4/4, including questions with left-tailed, right-tailed, and two-sided alternatives. The tail comes from \(H_a\), not from whether the observed t value happens to be positive or negative.

#### reflection

The sign of the statistic is meaningful, but it does not by itself decide whether the P-value is one-sided or two-sided. I should write the alternative first, then identify the correct tail, and only then calculate or read the P-value.

### Learning record — 2026-11-02 — Conclusions for a one-sample t test

#### question

What is the difference between rejecting the null hypothesis and failing to reject it?

#### respond

If the P-value is less than the significance level \(\alpha\), reject \(H_0\) and state that there is sufficient evidence for the alternative claim. If the P-value is greater than \(\alpha\), fail to reject \(H_0\) and state that there is not sufficient evidence for the alternative claim. Failing to reject does not prove that the null hypothesis is true.

The practice for making conclusions in a t test for a mean was completed 4/4 and shown as proficient. The lesson then moved toward two-sample means.

#### reflection

The wording “accept the null” is too strong for this setting. The safer conclusion is about the evidence and the claim in context. I also need to include the population parameter and the direction of the alternative instead of giving only “reject” or “do not reject.”

### Learning record — 2026-11-02 — Difference of two independent sample means

#### question

For two independent samples, how do I find the center and standard deviation of \(\bar X_A-\bar X_B\)?

#### respond

For independent samples, preserve the order of the subtraction:

\[
\mu_{\bar X_A-\bar X_B}=\mu_A-\mu_B,
\qquad
\sigma_{\bar X_A-\bar X_B}
=\sqrt{\frac{\sigma_A^2}{n_A}+\frac{\sigma_B^2}{n_B}}.
\]

In the airport example, the difference was level A minus level B, so the center was the A mean minus the B mean. The variance terms are added inside the square root; they are not subtracted. The practice set for the mean and standard deviation of the difference of sample means finished with 4/4 correct, plus the bonus question.

#### reflection

The formula is easy to misread because the statistic contains a minus sign while the variance terms contain plus signs. The correction is to distinguish the center of the difference from the variance of the difference. I should write the statistic in words first: “A minus B.”

### Learning record — 2026-11-02 — Paired measurements and the 10% condition

#### question

Why was “the samples are not independent of each other” not always the most precise answer?

#### respond

When the same subjects provide two measurements, such as a student’s midterm and final score, the measurements are paired. The independent-sample formula is not appropriate because the two measurements from one student can be related.

One exercise used 20 employees from location A out of 125 and 20 from location B out of 250. I first chose “the samples are not independent of each other,” but Khan Academy marked it incorrect. The precise issue was that location A fails the 10% condition:

\[
\frac{20}{125}=16\%>10\%,
\]

while location B passes:

\[
\frac{20}{250}=8\%<10\%.
\]

I retried with “we cannot assume independence for the employees sampled from location A” and the answer was marked correct. A separate bonus question about the same students’ before/after pulse rates correctly used the paired-measurement answer “the samples are not independent of each other.”

#### reflection

This was the clearest mistake in the Unit 4 session. I recognized the general independence issue but missed the more specific reason in the location example. “Independent samples” and “independent observations within a sample” are different checks. I need to calculate each sample fraction instead of selecting the broad-sounding option automatically.

### Learning record — 2026-11-02 — Probability examples for differences of sample means

#### question

How can the mean, standard deviation, shape, and probability be combined for a difference of sample means?

#### respond

The article’s airport example used means 26 and 24, standard deviations 7.5 and 4, and samples of 100 from each level. Therefore,

\[
\mu_{\bar X_A-\bar X_B}=26-24=2,
\]

and

\[
\sigma_{\bar X_A-\bar X_B}
=\sqrt{\frac{7.5^2}{100}+\frac{4^2}{100}}
=0.85.
\]

Because both sample sizes are at least 30, the difference is approximately normal even though the population shapes were not specified. The probability that A exceeds B by more than 4 minutes is about 1%, and the probability that B exceeds A is also about 1%. The four airport questions and the university normality question were all answered correctly.

#### reflection

The probability question is a translation problem as much as a calculator problem. “A is more than 4 higher than B” means \(\bar X_A-\bar X_B>4\); “B exceeds A” means the difference is less than 0. I need to write the inequality before looking at the normal tail.

### Learning record — 2026-11-02 — Quiz 4 began but was not completed in this record

#### question

Quiz 4: Maria compares final and midterm scores, then Adam tests whether the mean golf-drive distance is greater than 200 m. What is the current quiz state?

#### respond

Quiz 4 was opened after the Lesson 5 practice and article. The first question used Maria’s midterm and final scores from the same students, so the correct answer was that the samples are not independent of each other; it was submitted and marked correct.

The second question gave \(n=49\), \(\bar x=208\), \(s=25\), and \(\mu_0=200\). The entered test statistic was

\[
t=\frac{208-200}{25/\sqrt{49}}=\frac{8}{25/7}=2.24.
\]

The answer was entered, but the Check button was not submitted before this journal task was requested. Therefore Quiz 4 is not recorded as complete, and the Unit 4 test was not attempted in this record.

#### reflection

The honest stopping point matters here. Entering 2.24 is not the same as receiving a correct result from Khan Academy. The next step is to submit and verify question 2, then continue the remaining quiz questions and record any corrections separately.

## Concepts to revisit

- Recalculate a one-sample t statistic from raw values and verify the denominator is \(s/\sqrt n\).
- Explain why the null hypothesis contains equality and why a conclusion should mention evidence rather than “proving” a hypothesis.
- Separate the 10% condition within each sampled population from the issue of pairing two measurements on the same subjects.
- For a difference, write the order of the statistic before calculating its mean, standard error, or probability.
- Finish and verify Quiz 4 before treating the Unit 4 progress as complete.

## Mistakes and corrections

| Mistake | Correction | Evidence in this session |
| --- | --- | --- |
| Missed one condition item on the first Quiz 2 attempt. | Separate randomness, independence, and normal/large-sample conditions; retry and verify the result. | First attempt 4/5; later retry displayed 5/5. |
| Chose the broad paired-sample answer for the location A/B 10% question. | Compute each fraction: 20/125 = 16% fails, while 20/250 = 8% passes. | First answer was marked wrong; the location-A-specific answer was later marked correct. |
| Could confuse subtraction in the center with subtraction in the variance. | Subtract means in the stated order, but add variance terms. | Difference-of-means practice and article questions were verified correct. |
| Treated an entered quiz response as a completed answer. | Submit the answer and read the result before recording it as correct. | Quiz 4 question 2 had 2.24 entered but remained unsubmitted. |


