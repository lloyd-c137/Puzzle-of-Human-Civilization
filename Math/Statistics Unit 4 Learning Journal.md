---
layout: default
title: Statistics Unit 4 Learning Journal
permalink: /math/statistics-unit-4-journal/
section: Mathematics
summary: Teacher-facing learning journal for AP Statistics Unit 4, focused on reasoning about means rather than only completing exercises.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Mathematics
unit: Statistics Unit 4
---

# Statistics Unit 4 Learning Journal

## Unit purpose

本单元的目标不是单纯增加做题数量，而是建立一条可以解释、检查和迁移的统计推断链：从抽样分布理解样本均值为什么会波动，判断何时可以使用 t procedure，构造并解释关于总体均值的 confidence interval，完成从 hypotheses、conditions、test statistic、P-value 到 contextual conclusion 的完整检验，并区分 independent samples 与 paired measurements。

这份 journal 面向老师记录我的学习过程。每条记录都尽量保留四个层次：我当时在问什么、我使用了什么概念或计算、题目反馈暴露了什么误解、订正后我能否用自己的话解释。练习得分、quiz 结果和 Khan Academy 的页面反馈只作为学习证据，不被当作“做完题就完全掌握”的替代品。尚未提交或尚未验证的答案会明确标出。

## Learning goals and evidence

| Learning goal | Evidence from this unit | Current learning status |
| --- | --- | --- |
| Explain the sampling distribution of a sample mean and the role of standard error. | 写出 \(\mu_{\bar X}=\mu\) 和 \(\sigma_{\bar X}=\sigma/\sqrt n\)，完成 Lesson 1 练习 4/4 和 Quiz 1 5/5。 | 能解释样本量增大时 spread 变小，但仍需继续练习从文字情境识别统计量。 |
| Justify a one-sample t interval. | 检查 randomness、independence、normal/large-sample condition，使用 \(df=n-1\) 和 \(t^*\)；Lesson 2 练习 4/4。 | 主要概念已能说明；第一次 Quiz 2 漏掉一个 condition，订正后重做为 5/5。 |
| Connect hypotheses, statistic, P-value, and conclusion. | 写出 \(H_0\)、\(H_a\)，计算 \(t=(\bar x-\mu_0)/(s/\sqrt n)\)，并完成相关练习和 Quiz 3 5/5。 | 计算链条基本连贯；需要继续加强用情境语言表达结论。 |
| Distinguish independent samples from paired measurements. | 同一学生的前后测量识别为 paired；地点 A/B 题中用 10% condition 找到真正出错的样本。 | 能识别典型配对情境；仍需避免用过于宽泛的选项替代具体条件判断。 |
| Transfer the model to a probability question. | Airport example 中算出 difference 的 center 为 2、standard deviation 约为 0.85，并完成 4 个 airport questions 与 1 个 university question。 | 能把文字不等式翻译成 \(\bar X_A-\bar X_B\) 的概率事件。 |
| Monitor the boundary between evidence and assumption. | 区分“算出答案”“平台反馈正确”和“整份 quiz 完成”；Quiz 4 第一轮出现一次错误，第二轮重新作答后为 5/5。 | Quiz 4 已完成并验证为 100%；Unit 4 test 仍未开始。 |

## Progress dashboard

| Topic | Learning evidence | Next learning step |
| --- | --- | --- |
| Sampling distributions for sample means | 练习 4/4；Quiz 1 5/5；能解释 center 与 standard error 的区别。 | 不看公式，从一个新情境写出 statistic、center 和 standard error。 |
| One-sample t intervals | conditions、critical value、t interval 练习 4/4；Quiz 2 首次 4/5，重做 5/5。 | 用完整句子解释 confidence interval，而不只报告上下端点。 |
| One-sample t tests | hypotheses、conditions、t statistic、P-value、conclusion 练习均完成 4/4；Quiz 3 5/5。 | 对 left-tailed、right-tailed、two-sided 情境各写一次 contextual conclusion。 |
| Differences of two sample means | difference 的练习 4/4 加 bonus；airport article questions 正确。 | 继续检查 subtraction order，并把 variance addition 与 mean subtraction 分开。 |
| Paired measurements and independence | 成功识别 before/after 为 paired；地点 A 的 10% condition 经过错误后订正。 | 先计算每个 sample fraction，再判断能否假设 independence。 |
| Quiz 4 and Unit 4 test | Quiz 4 第一轮 80%，第三题订正后完成；第二轮新的 5 题全部正确，summary 显示 5/5 correct、100%。 | 保留第一轮错误的原因；继续 Unit 4 test 前的 two-sample inference lessons。 |

## Key knowledge and vocabulary

| Concept or term | What I understand now | Example or connection |
| --- | --- | --- |
| Sampling distribution | 抽样分布是“固定 sample size 下重复抽样所得 statistic 的分布”，不是原始个体数据本身。 | Sample mean 的中心通常在 population mean 附近，spread 由 standard error 描述。 |
| Standard error of a sample mean | \(\sigma_{\bar X}=\sigma/\sqrt n\)。它描述 sample means 的波动，不是单个观测值的 standard deviation。 | \(n\) 增大时，分母增大，所以 sample means 更集中。 |
| t interval | \(\bar x\pm t^*s/\sqrt n\) 是用 sample standard deviation 估计总体波动时，对 population mean 的区间估计。 | \(df=n-1\)，confidence level 变化会改变 \(t^*\) 和 interval width。 |
| Conditions for a t procedure | 需要关注 random/representative sampling、independence，以及 normal population 或足够大的 sample size。 | Without replacement 时，10% condition 常用来支持 independence。 |
| Test statistic | 它把 observed sample statistic 与 null value 的距离按 standard error 标准化。 | \(t=(\bar x-\mu_0)/(s/\sqrt n)\)。 |
| P-value | 在 \(H_0\) 为真的前提下，得到当前结果或更极端结果的概率；“更极端”的方向由 \(H_a\) 决定。 | 不能只看 \(t\) 的正负来决定 one-sided 或 two-sided。 |
| Difference of sample means | 两个 independent sample means 的 center 按题目顺序相减，但 variance terms 在 standard error 中相加。 | \(\mu_{\bar X_A-\bar X_B}=\mu_A-\mu_B\)。 |
| Paired measurements | 两次 measurement 来自同一 subjects 或自然匹配的对象时，它们之间有联系，不能当作两个 independent samples。 | 同一批学生的 midterm 与 final scores 是 paired。 |
| 10% condition | Without replacement 时，sample 少于对应 population 的 10% 通常可以把 observations 当作 approximately independent。 | \(20/125=16\%\) fails；\(20/250=8\%\) passes。 |

## Learning records

### Learning record — 2026-11-02 — Starting Unit 4 and setting a learning plan

#### question

现在直接进入下一个 unit，并把间隔时间改为 5 秒，适当减少错误数量，提速。进入 Unit 4 后，我这一单元具体要学会什么，而不只是完成页面上的题目？

#### respond

本次进入的是 Khan Academy AP Statistics Unit 4, “Inference for quantitative data: means”。我把学习内容按概念链条理解为：

1. 先理解 sample mean 的 sampling distribution 和 standard error；
2. 再判断 conditions，学习 t interval；
3. 然后把 hypotheses、test statistic、P-value 和 conclusion 连接起来；
4. 最后比较 two independent sample means、paired measurements 和具体概率情境。

练习之间使用了 5 秒间隔，视频保持暂停以避免声音干扰。这些是学习过程的设置，不是学习成果本身。真正需要保留的是每个概念是否能说清楚、错误是否能解释以及订正后是否能迁移到下一道题。

#### reflection

提速会减少等待时间，但不能代替阅读题干和检查条件。Unit 4 中最容易被“看起来会套公式”掩盖的地方，是 sample mean 的 spread、independence、paired data 和结论语言。因此后面的记录不仅记“答对/答错”，也记我为什么这样判断，以及 Khan Academy 的反馈具体纠正了什么。

### Learning record — 2026-11-02 — Sample means, standard errors, and Quiz 1

#### question

How do the mean and standard deviation of a sample mean work, and what changes when the sample size changes? 我是否把 population distribution、individual observation 和 sampling distribution 混在一起了？

#### respond

对 sample mean，sampling distribution 的中心为

\[
\mu_{\bar X}=\mu.
\]

它的 standard deviation，也叫 standard error，为

\[
\sigma_{\bar X}=\frac{\sigma}{\sqrt n}.
\]

所以 sample size 增大时，sample means 的 spread 变小，但中心仍然围绕 population mean；不能说每一个 individual observation 都会更接近 \(\mu\)。相关的 mean、standard deviation 和 probability exercises 完成 4/4，Quiz 1 完成 5/5。

#### reflection

这里的关键订正点是 \(\sigma\) 与 \(\sigma_{\bar X}\) 不是同一个量。我需要除以 \(\sqrt n\)，不是除以 \(n\)，并且要先确认题目问的是单个 observation 还是 sample mean。Quiz 1 的结果说明当前公式应用基本稳定，但下一步仍要在新情境中自己写出 center 和 standard error。

### Learning record — 2026-11-02 — Conditions, critical values, and a t interval

#### question

Why do I need conditions before constructing a t interval for a population mean, and how does the critical value enter the interval? 我能否解释每个 condition 在保护什么，而不只是背清单？

#### respond

总体均值的 t interval 为

\[
\bar x\pm t^*\frac{s}{\sqrt n}.
\]

使用它之前要检查 random or representative sampling、independence，以及 population distribution reasonably normal 或 sample size 足够大。Without replacement 时，10% condition 可以帮助支持 independence。\(t^*\) 取决于 confidence level 和 degrees of freedom，通常 \(df=n-1\)。本部分 conditions、critical value 和 t interval practice 均完成 4/4。

Quiz 2 第一次为 4/5，原因是漏掉一个 condition question；重新尝试后显示 5/5，相关 skills 显示 proficient。这个结果说明订正有效，但不能抹去第一次错误，因为它显示出我当时把条件判断当成了机械步骤。

#### reflection

我需要把三个问题分开：样本是否具有随机性、observations 是否可以视为独立、分布形状是否支持 t procedure。另一个容易混淆的地方是 t interval 使用 sample standard deviation \(s\)，而不是在题目给出 population standard deviation 时才使用的 \(\sigma\)。今后解释 interval 时，还要说明它针对的是 population mean，而不是“总体中每一个人的值”。

### Learning record — 2026-11-02 — Hypotheses and conditions for a one-sample t test

#### question

How should I write hypotheses for a test about one population mean, and what conditions must be checked? “More than”“less than”“different from”分别如何影响 \(H_a\)？

#### respond

Null hypothesis 放入 equality，例如

\[
H_0:\mu=\mu_0.
\]

Alternative hypothesis 由研究问题决定：

\[
H_a:\mu>\mu_0,\quad H_a:\mu<\mu_0,\quad \text{or}\quad H_a:\mu\ne\mu_0.
\]

Equality 应该在 \(H_0\)，而不是把 equality 同时写进两边。conditions 仍然包括 random sampling、independence 和 normal/large-sample condition。Hypotheses exercise 与 conditions exercise 各完成 4/4，Quiz 3 完成 5/5。

#### reflection

我的判断顺序应该是先圈出题干中的方向词，再把它翻译成 \(H_a\)，最后把 null equality 写成基准值。常见错误是写 \(H_a:\mu\ge\mu_0\) 或在两个 hypotheses 中都写 equality。Quiz 3 的正确结果说明这一步目前可以稳定执行，但在真实情境中表达结论时仍要避免只写符号、不说明 population 和 context。

### Learning record — 2026-11-02 — One-sample t statistic and P-value

#### question

How do I calculate the t statistic and decide which tail is used for the P-value? 如果 t 是负数，是否就一定要使用 left-tailed test？

#### respond

One-sample t statistic 为

\[
t=\frac{\bar x-\mu_0}{s/\sqrt n}.
\]

分子是 sample mean 与 null mean 的 observed difference，分母是 estimated standard error。相关的 t statistic practice 完成 4/4，P-value practice 完成 4/4，包含 left-tailed、right-tailed 和 two-sided 情形。P-value 的 tail 由 \(H_a\) 决定，不是由 t statistic 的正负自动决定。

#### reflection

负的 t 只说明 observed sample mean 在 null value 的左侧；它本身不能决定题目是 one-sided 还是 two-sided。我的稳定操作应该是：先写 alternative，再确定 tail，最后计算或读取 P-value。这样可以避免把“数值方向”和“研究问题方向”混为一谈。

### Learning record — 2026-11-02 — Conclusions for a one-sample t test

#### question

What is the difference between rejecting the null hypothesis and failing to reject it? 怎样写一个既有统计判断又有情境意义的 conclusion？

#### respond

当 P-value 小于 significance level \(\alpha\) 时，reject \(H_0\)，说明有足够 evidence 支持 alternative claim。当 P-value 大于 \(\alpha\) 时，fail to reject \(H_0\)，说明当前 evidence 不足以支持 alternative claim。Fail to reject 不能写成“证明 null hypothesis 为真”。本部分 t-test conclusion practice 完成 4/4，并显示为 proficient。

#### reflection

“Accept the null”会把证据强度说得过头。更准确的表达是“在这个 significance level 下，没有足够 evidence 支持……”。完整结论还应提到 population parameter、alternative 的方向和题目情境，而不能只写 reject 或 do not reject。

### Learning record — 2026-11-02 — Difference of two independent sample means

#### question

For two independent samples, how do I find the center and standard deviation of \(\bar X_A-\bar X_B\)? 为什么中心相减而 variance terms 相加？

#### respond

对于 independent samples，先按照题目给出的顺序写 statistic：

\[
\mu_{\bar X_A-\bar X_B}=\mu_A-\mu_B,
\]

但 standard deviation 为

\[
\sigma_{\bar X_A-\bar X_B}
=\sqrt{\frac{\sigma_A^2}{n_A}+\frac{\sigma_B^2}{n_B}}.
\]

Airport example 中是 level A minus level B，所以 center 要用 A mean 减 B mean；variance contributions 则在平方后相加。Difference-of-sample-means practice 完成 4/4，并完成 bonus question。

#### reflection

最容易出现的错误是看到 statistic 中的 minus，就把 variance 也写成 subtraction。订正方法是把两件事拆开：先用文字写“center = A minus B”，再用“independent sources of variation add”检查 standard error。以后遇到 \(\bar X_1-\bar X_2\)，我会先确认 order，再代公式。

### Learning record — 2026-11-02 — Paired measurements and the 10% condition

#### question

Why was “the samples are not independent of each other” not always the most precise answer? 地点 A/B 的题和同一学生 before/after 的题，为什么不能用同一种理由？

#### respond

同一 subjects 提供两次 measurement，例如同一学生的 midterm 和 final scores，属于 paired measurements。两次测量之间存在自然联系，因此不能把它们当作两个 independent samples。

但 location A/B 题考查的是每个 sample 是否可以视为 independent。题目给出 location A 为 20/125，location B 为 20/250：

\[
\frac{20}{125}=16\%>10\%,
\qquad
\frac{20}{250}=8\%<10\%.
\]

我第一次选了宽泛的“the samples are not independent of each other”，Khan Academy 标记为错误；更精确的答案是不能对 location A sampled employees 假设 independence。重新选择后标记正确。另一个 before/after pulse-rate bonus question 则正确使用了 paired-measurement 的答案。

#### reflection

这是本单元最能暴露概念差异的一次错误。我知道题目与 independence 有关，却没有先计算每个 sample fraction。现在的判断顺序应是：先问是不是同一 subjects 或 matched pairs；如果不是，再分别检查每个 sample 的 10% condition。General idea 正确不等于 specific reason 足够精确。

### Learning record — 2026-11-02 — Probability examples for differences of sample means

#### question

How can the mean, standard deviation, shape, and probability be combined for a difference of sample means? “A exceeds B by more than 4” 应该怎样翻译成统计事件？

#### respond

Airport example 使用 means 26 和 24、standard deviations 7.5 和 4、samples of 100 from each level。因此

\[
\mu_{\bar X_A-\bar X_B}=26-24=2,
\]

以及

\[
\sigma_{\bar X_A-\bar X_B}
=\sqrt{\frac{7.5^2}{100}+\frac{4^2}{100}}
\approx0.85.
\]

因为两个 sample sizes 都至少为 30，difference 的分布可以近似 normal，即使题目没有完整说明两个 population 的形状。“A exceeds B by more than 4” 翻译成 \(\bar X_A-\bar X_B>4\)；相应 probability 约为 1%。四个 airport questions 和一个 university normality question 都答对。

#### reflection

这组题不只是 calculator practice，首先要把自然语言变成正确的 random variable 和 inequality。若把 A/B 顺序写反，最后的 tail 会完全不同。因此我的步骤是先写差值、再写 center 和 standard error、最后才查看 normal tail。这样可以把计算结果和题目语义连接起来。

### Learning record — 2026-11-02 — Quiz 4 first attempt, correction, and second attempt

#### question

Quiz 4: Maria compares final and midterm scores, then Adam tests whether the mean golf-drive distance is greater than 200 m. 第一轮和订正后的第二轮分别说明了什么？

#### respond

Quiz 4 在 Lesson 5 practice 和 article questions 后打开。第一轮的第一题 Maria 使用同一批学生的 midterm 与 final scores，因此正确答案是 samples are not independent of each other；该题已提交并标记正确。

第二题给出 \(n=49\)、\(\bar x=208\)、\(s=25\)、\(\mu_0=200\)。我输入的 test statistic 为

\[
t=\frac{208-200}{25/\sqrt{49}}
=\frac{8}{25/7}
\approx2.24.
\]

这次重新进入页面后，我点击 Check，2.24 被平台验证为正确。第一轮第三题给出 \(t=-2.236\)、P-value \(=0.038\)、\(\alpha=0.10\)，第一次选择了“fail to reject \(H_0\)，证据不足”，这是错误的；因为 \(0.038<0.10\)，正确答案应是 reject \(H_0\)，并认为有足够 evidence 说明 mean filling amount 与 530 mL 不同。随后我用 Try again 订正为正确答案，第一轮 summary 显示 80%。第一轮第四题的 right-tailed P-value expression 和第五题的 \(0.001<0.10\) 结论均正确。

为了把错误真正修正，我再次点击 Try again 完成第二轮。第二轮的五道新题分别检查了：

- \(P=0.111>0.10\) 时 fail to reject \(H_0\)；
- \(t=-2.83\)、\(df=8\) 的 left-tailed P-value 约在 0.01 与 0.05 之间；
- independent sample means 的 difference 使用 \(2\) 作为 center，并将 \(7^2/100\) 与 \(6^2/150\) 相加；
- one-sample t statistic 使用 \((242-250)/(12/\sqrt{24})\)；
- two-sided \(t=2.75\)、\(df=5\) 的 P-value 约为 0.04。

第二轮 summary 明确显示 5/5 correct、100%。Unit 4 test 尚未开始。

#### reflection

这里的学习重点是把一次错误拆成可订正的推理：先比较 P-value 与 α，再选择 reject 或 fail to reject，最后用情境语言解释。第一轮 80% 保留了真实错误，第二轮 5/5 则提供了订正后的证据。Quiz 4 已完成，但 Unit 4 test 尚未开始，所以不能把整个 Unit 4 写成 complete。

## Teacher-facing learning summary

### What I can currently explain

- Sample mean 的 sampling distribution 以 \(\mu\) 为 center，standard error 为 \(\sigma/\sqrt n\)；sample size 增大使 sample means 的 spread 变小。
- t interval 和 one-sample t test 都需要先检查 conditions；t interval 使用 \(s\) 和 \(df=n-1\)。
- One-sample test 的推理链是 hypotheses → conditions → statistic → P-value → conclusion；P-value 的方向由 \(H_a\) 决定。
- Independent difference 的 mean 按题目顺序相减，variance terms 相加；同一 subjects 的前后数据应识别为 paired。
- 10% condition 必须针对每一个 sampled population 单独计算，不能用“好像不独立”替代具体判断。

### What the evidence shows

Lesson 1 的 exercises 4/4 和 Quiz 1 5/5，Lesson 2 的练习 4/4 以及 Quiz 2 从 4/5 订正到 5/5，Lesson 3 的 exercises 4/4 和 Quiz 3 5/5，Lesson 4 的 statistic、P-value、conclusion exercises 各 4/4，Lesson 5 的 difference exercises 4/4 加 bonus。Airport article 的 four airport questions 与 one university question 也完成正确。Quiz 4 第一轮显示 80%，记录并订正第三题后，第二轮 summary 显示 5/5 correct、100%。

### What still needs evidence

Quiz 4 已通过第二轮验证为 5/5、100%。仍未完成的是 Unit 4 test，以及后续 two-sample inference lessons；因此当前 journal 反映的是“Unit 4 前半部分核心概念和 Quiz 4 已有证据”，不是整个 Unit 4 后续内容的 mastery 证明。

## Concepts to revisit

- 不看答案，从 raw values 重新计算 one-sample t statistic，并确认 denominator 是 \(s/\sqrt n\)。
- 用一句完整的 contextual sentence 解释 confidence interval，而不是只说“95% chance 在区间里”。
- 写出 \(H_0\) 与 \(H_a\)，再说明为什么 conclusion 应该谈 evidence，而不是说“证明某个 hypothesis”。
- 先判断 paired structure，再分别计算每个 sample 的 10% fraction。
- 对 difference 先写 order，再计算 center、standard error 和 probability。
- 完成 Unit 4 后半部分的 two-sample t interval 和 difference-of-means inference lessons，并继续记录每次错误的具体条件。

## Mistakes and corrections

| Mistake | What the mistake revealed | Correction | Evidence in this session |
| --- | --- | --- | --- |
| First Quiz 2 attempt missed one condition item. | 我能套 t interval，但没有把 randomness、independence、normal/large-sample 分开检查。 | 逐项检查 conditions；重做并核对反馈。 | First attempt 4/5；later retry displayed 5/5。 |
| Location A/B question chose the broad paired-sample answer. | 我抓到了 independence 主题，却没有找出题目要求的具体样本。 | 计算 \(20/125=16\%\) 与 \(20/250=8\%\)；只对 location A 不能假设 independence。 | First answer marked wrong；location-A-specific correction marked correct。 |
| Could confuse subtraction in the center with subtraction in the variance. | Difference statistic 的符号和 variance 的运算规则不是同一件事。 | Means 按顺序相减，variance terms 相加。 | Difference practice 4/4、bonus，以及 article questions verified correct。 |
| Quiz 4 first attempt selected fail to reject when \(P=0.038<\alpha=0.10\). | 我看到了 P-value，但没有把它和 significance level 按顺序比较。 | \(P<\alpha\) 时 reject \(H_0\)，并根据 \(H_a\) 写 contextual conclusion。 | First Quiz 4 summary 80%；第三题订正后，second attempt summary 5/5 correct、100%。 |

## Next study action

继续 Unit 4 后半部分的 two-sample inference lessons，并在完成 Unit 4 test 后更新 progress dashboard 和 “What still needs evidence”。Quiz 4 的记录保留第一轮 80% 的错误诊断，同时记录第二轮 5/5、100% 的订正证据。

