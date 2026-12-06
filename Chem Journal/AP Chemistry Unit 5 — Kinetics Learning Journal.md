---
layout: default
title: AP Chemistry Unit 5 — Kinetics Learning Journal
permalink: /chemistry/ap-chemistry-unit-5-kinetics-journal/
section: Chemistry
summary: Learning journal for reaction rates, rate laws, integrated rate laws, collision theory, reaction mechanisms, activation energy, and catalysis.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Chemistry
unit: "AP Chemistry Unit 5: Kinetics"
---

# AP Chemistry Unit 5 — Kinetics Learning Journal

## Unit purpose

本单元系统学习化学动力学（Kinetics），主要是研究“反应到底有多快”以及“为什么这么快”。通过实验数据推导微分速率方程（Differential rate law）和积分速率方程（Integrated rate law），并且结合半衰期算浓度变化。理论部分，要用碰撞理论（Collision theory）和阿伦尼乌斯方程（Arrhenius equation）去解释温度、浓度和活化能对反应速率的微观影响。最后还要像破案一样，通过慢步骤（Rate-determining step）验证反应机制（Reaction mechanisms），并搞懂催化剂是怎么“另辟蹊径”降低活化能的。

  

## Progress dashboard

|**Topic**|**Last updated**|**Next step**|
|---|---|---|
|5.1–5.3 Reaction rates & Rate law|2026-12-06|已经能熟练用初始速率法算级数了。下一步：找几道带有分数反应级数（Fractional order）的怪题练练手。|
|5.4 Concentration changes over time|2026-12-06|积分方程和直线图像对应关系搞清了。下一步：多练练二级反应的计算题（公式里没有负号，容易顺手写错）。|
|5.5–5.6 Collision theory & Activation energy|2026-12-06|懂了有效碰撞和温度的指数关系。下一步：结合 Maxwell-Boltzmann 分布图自己默画两遍曲线面积变化。|
|5.7–5.9 Reaction mechanisms|2026-12-06|决速步决定速率。下一步：重点攻克“第一步是快平衡（Fast equilibrium）”时，怎么用正逆反应速率相等替换掉中间体的代数推导题。|
|5.10–5.11 Catalysis|2026-12-06|明确了催化剂绝对不改变 $\Delta H$。下一步：总结历年 FRQ 里关于均相和非均相催化剂表面积的标准英文表述语。|
|Lesson exercises & practice sets|2026-12-06|已完成 Unit 5 Khan Academy 对应的 18 道复习题，全盘错题整理在下面。|
|Khan Academy Unit 5 test|2026-12-06|独立完成单元测试，满分通过（100%），相关 Skills 已经刷满。|

## Key knowledge and vocabulary

|**Concept or term**|**My current explanation**|**Example or connection**|
|---|---|---|
|Reaction rate|反应物消失或产物生成的速度。各物质的速率和配平系数成正比。|$aA \rightarrow bB$ 里，$rate = -\frac{1}{a}\frac{\Delta[A]}{\Delta t} = \frac{1}{b}\frac{\Delta[B]}{\Delta t}$。|
|Rate law & Reaction order|表达式 $rate = k[A]^m[B]^n$。级数 $m, n$ 必须做实验测出来，绝对不能直接抄总方程式的系数！|如果浓度翻倍，速率变 4 倍，那对应的级数就是二级（$m=2$）。|
|Integrated rate law|把浓度 $[A]$ 和时间 $t$ 挂钩的公式。零级是 $[A]$ 对 $t$ 呈直线；一级是 $\ln[A]$；二级是 $1/[A]$。|遇到选择题看图像判断级数，直接默念口诀：“0-1-2 对应 原-ln-倒数”。|
|Collision theory|反应发生得满足仨条件：1. 撞上；2. 姿势对（正确的空间取向）；3. 力气够大（碰撞动能 $\ge E_a$）。|浓度高 = 撞得更频繁；温度高 = 猛烈撞击（有效碰撞）的分子比例大幅增加。|
|Reaction mechanism|一个反应真实发生的每一步（基元反应）。最慢的那一步（RDS）像个瓶颈，决定了整个反应的总速度。|中间体（Intermediate）是中间临时生成的，不能出现在最终的实验 rate law 里。|
|Activation energy ($E_a$) & Arrhenius|$E_a$ 是反应的门槛。$k = Ae^{-E_a/RT}$ 说明门槛越低，或者温度越高，负指数项就越大，速率常数 $k$ 就越大。|在反应能量图上，从反应物基线到最高峰顶的高度差，就是正反应的 $E_a$。|
|Catalyst|给反应物提供了一条全新的、活化能更低的“抄近道”路径。反应前后自己质量和性质都不变。|降低了正逆反应的 $E_a$，但起点和终点高度没变，所以反应热 $\Delta H$ 绝对不变。|

## Learning records

### Learning record — 2026-12-06 — Lesson 1: Reaction rates (Q1)

#### question

题目给了 A 消失的速率是 $6.0\times10^{-3}$，B 是 $1.2\times10^{-2}$，然后 C 生成的速率是 $1.8\times10^{-2}$。数字看着有点乱，怎么靠这三个速率直接猜出反应方程式 $aA+bB\rightarrow cC$ 里那几个系数啊？

#### respond

解答过程： 因为同一个反应里，不同物质的反应速率之比，就等于它们在配平化学方程式中的系数比。

我把三者的速率拿来比一下：

$rate_A : rate_B : rate_C = 6.0\times10^{-3} : 1.2\times10^{-2} : 1.8\times10^{-2}$

全都带 $10^{-3}$，直接拿前面的数字比就是 $6.0 : 12.0 : 18.0$。

约分除以 6，得到 $1 : 2 : 3$。

所以系数比 $a:b:c = 1:2:3$，反应方程式是 $A + 2B \rightarrow 3C$。

#### reflection

这个挺简单的，只要别把题目里的 $10^{-2}$ 和 $10^{-3}$ 粗心看错就行。速率比直接等于系数比，这是整个动力学计算最基本的规矩。

  

### Learning record — 2026-12-06 — Lesson 1: Reaction rates (Q2)

#### question

遇到个题，方程式是 $2N_2O_5\rightarrow4NO_2+O_2$，已知 $N_2O_5$ 消耗的速率是 $0.080\ \mathrm{M\,s^{-1}}$。这 $NO_2$ 和 $O_2$ 冒出来的速度该怎么算？直接按系数乘除吗？

#### respond

解答过程： 还是用系数比 = 速率比。

  

1. 算 $NO_2$：它的系数是 4，$N_2O_5$ 的系数是 2。所以 $NO_2$ 的生成速率是 $N_2O_5$ 消耗速率的 $4/2 = 2$ 倍。$rate_{NO_2} = 2 \times 0.080 = 0.160\ \mathrm{M\,s^{-1}}$。
    
2. 算 $O_2$：它的系数是 1，$N_2O_5$ 的系数是 2。所以 $O_2$ 的速率是 $N_2O_5$ 的 $1/2$。$rate_{O_2} = 0.5 \times 0.080 = 0.040\ \mathrm{M\,s^{-1}}$。

#### reflection

有时候考试一紧张脑子会短路，其实写成等式 $-\frac{1}{2}\frac{\Delta[N_2O_5]}{\Delta t} = \frac{1}{4}\frac{\Delta[NO_2]}{\Delta t} = \frac{\Delta[O_2]}{\Delta t}$ 最保险。代入 $0.080$ 进去解方程绝对不会错。
    

### Learning record — 2026-12-06 — Lesson 1: Reaction rates (Q3)

#### question

书上说温度一高反应就变快，浓度变大反应也变快。这俩在微观上到底有啥区别？答 FRQ 的时候光写“撞得多了”能拿全分吗？有效碰撞到底指啥？

#### respond

初始思路： 我本来只想写“温度高了分子跑得快，撞得多了所以反应快”。

订正解答：

  

- 提高温度：不仅增加了粒子的运动速度导致总“碰撞频率”上升，更重要的是，升温改变了能量分布（麦克斯韦-玻尔兹曼分布图的高能部分变厚），导致**具有足够能量（$\ge E_a$）的粒子比例大幅增加**，因此“有效碰撞”（Effective collisions）的频率显著提高。这是反应明显加快的主要原因。
    
- 提高浓度：单位体积内粒子数变多，粒子更容易碰到一起，导致**总碰撞频率**增加，从而加快了反应速率（但这不改变高能粒子的比例，也不改变活化能）。

#### reflection

千万不能只说“温度高=撞得多”。AP 考试的踩分点一定在“有效碰撞比例增加（greater fraction of molecules have energy $\ge E_a$）”这句话上。
    

### Learning record — 2026-12-06 — Lesson 2: Introduction to rate law (Q1)

#### question

查表算反应级数这题有点懵。实验 1 里 $[A]$ 是 $0.10$，速率 $2.0\times10^{-3}$；实验 2 里把 $[A]$ 翻倍变成 $0.20$（$[B]$ 没动），速率居然变成了 $8.0\times10^{-3}$。这速率翻了 4 倍的话，A 是几级反应啊？

#### respond

解答过程： 这是典型的初始速率法（Method of initial rates）。

控制变量看 A：对比实验 1 和 2，$[B]$ 保持 $0.10\ \mathrm M$ 不变。$[A]$ 从 $0.10$ 变成 $0.20$，即浓度翻了 2 倍。

速率从 $2.0\times10^{-3}$ 变成 $8.0\times10^{-3}$，翻了 $8.0 / 2.0 = 4$ 倍。

设 A 的级数为 $m$，则 $2^m = 4$，所以解得 $m = 2$。

反应对 A 是**二级反应**。

#### reflection

做这种题直接找不变量就行。如果在草稿纸上算，写出速率方程的比值法最严谨：$\frac{rate_2}{rate_1} = \frac{k[0.20]^m[0.10]^n}{k[0.10]^m[0.10]^n} \implies 4 = 2^m$。

  

### Learning record — 2026-12-06 — Lesson 2: Introduction to rate law (Q2)

#### question

接着上题，如果 $[A]$ 不变，只把 $[B]$ 的浓度翻倍，结果测出来速率也正好翻倍。那 B 是几级？最后总的速率方程（rate law）和总反应级数到底该咋写？

#### respond

解答过程： 已知 A 是二级。

找 B 的级数：$[A]$ 不变时，$[B]$ 翻了 2 倍，速率也翻了 2 倍。

设 B 的级数为 $n$，则 $2^n = 2$，解得 $n = 1$。

所以对 B 是一级。

  

- 速率方程：$rate = k[A]^2[B]^1$，或者直接写 $rate = k[A]^2[B]$。
    
- 总反应级数：就是把所有的指数加起来，$2 + 1 = 3$ 级（Third order overall）。

#### reflection

很简单，成正比就是一级。不过别忘了算“总级数”的时候要把 A 和 B 的指数加在一起。
    

### Learning record — 2026-12-06 — Lesson 2: Introduction to rate law (Q3)

#### question

如果已知速率方程是 $rate=k[A]^2[B]$，现在我把 A 的浓度翻倍，同时把 B 的浓度砍半（变成原来的 0.5）。这一乘一除直接抵消了吗？新速率到底是原来的几倍啊，好容易绕晕！

#### respond

初始思路： $[A]$ 翻倍变 2，$[B]$ 减半变 0.5，乘起来就是 $2 \times 0.5 = 1$，速率不变？差点中招！

订正解答： 必须把倍数带入到对应的指数里去算。

新的速率 $rate_{new} = k(2[A])^2(0.5[B])$

展开括号：$(2[A])^2 = 4[A]^2$

所以 $rate_{new} = k \cdot 4[A]^2 \cdot 0.5[B] = 2 \cdot k[A]^2[B]$

新速率是原速率（$k[A]^2[B]$）的 **2 倍**。

#### reflection

这题是最大的易错点！只要遇到浓度变化求速率的，必须老老实实把括号写出来：$(\text{倍数} \times \text{浓度})^{\text{级数}}$。心算极容易把里面那个平方给漏掉。

  

### Learning record — 2026-12-06 — Lesson 3: Concentration changes over time (Q1)

#### question

题里说是个一级反应，$k$ 是 $0.035\ \mathrm{min^{-1}}$，一开始浓度是 $0.80\ \mathrm M$。它问 20 分钟后还剩多少。这得套那个带 ln 的积分公式吧？具体咋按计算器啊？

#### respond

解答过程： 看到“一级反应”，立马去公式表抄下公式：$\ln[A]_t = -kt + \ln[A]_0$。

代入数据：$k = 0.035\ \mathrm{min^{-1}}$，$t = 20\ \mathrm{min}$，$[A]_0 = 0.80\ \mathrm M$。$\ln[A]_t = -(0.035)(20) + \ln(0.80)$$\ln[A]_t = -0.70 + (-0.223) = -0.923$

解对数：$[A]_t = e^{-0.923} \approx 0.397\ \mathrm M$

所以 20 分钟后浓度大约是 **$0.40\ \mathrm M$**。

#### reflection

按计算器的时候，先算等号右边的一大坨，最后用 $e^x$ 键反求浓度。注意单位，这题 $k$ 是 $min^{-1}$，$t$ 是 $min$，单位刚好匹配，不需要换算时间。

  

### Learning record — 2026-12-06 — Lesson 3: Concentration changes over time (Q2)

#### question

一个一级反应的半衰期是 12 分钟，初始浓度 $0.64\ \mathrm M$。问过了 36 分钟后浓度变多少？这种题有啥秒杀技巧吗，总不能再去算一次 $k$ 吧？

#### respond

解答过程： 看到时间 36 分钟，刚好是半衰期 12 分钟的整数倍。

经过了 $36 / 12 = 3$ 个半衰期。

对于一级反应，每个半衰期浓度稳定减半：

初始：$0.64\ \mathrm M$

第 1 个半衰期后：$0.32\ \mathrm M$

第 2 个半衰期后：$0.16\ \mathrm M$

第 3 个半衰期后：$0.080\ \mathrm M$

所以还剩下 **$0.080\ \mathrm M$**。

#### reflection

这种题千万别去算 $k = 0.693/t_{1/2}$ 再代入积分方程，太浪费时间了。遇到整数倍的半衰期，直接把初始浓度连除以 2 最快。

  

### Learning record — 2026-12-06 — Lesson 3: Concentration changes over time (Q3)

#### question

每次考图像题我都得现推。纵坐标分别是 $[A]$、$\ln[A]$ 和 $1/[A]$ 的直线图，到底哪个对应零级，哪个对应一级和二级？有没有口诀啥的？

#### respond

解答过程： 这是图像识别死记硬背的点，也是积分速率方程变形出来的 $y = mx + b$ 形式：

  

- 如果 $[A]$ vs. $t$ 画出来是直线（斜率 $m = -k$），那就是**零级反应**。
    
- 如果 $\ln[A]$ vs. $t$ 画出来是直线（斜率 $m = -k$），那就是**一级反应**。
    
- 如果 $1/[A]$ vs. $t$ 画出来是直线（斜率为正，$m = k$），那就是**二级反应**。

#### reflection

我以前做实验题看到三张图不知道选哪个，后来总结了口诀：“0、1、2” 对应 “原貌($[A]$)、对数($\ln$)、倒数($1/[A]$)”。哪张图是直的，就是几级。
    

### Learning record — 2026-12-06 — Lesson 4: Reaction mechanisms (Q1)

#### question

遇到一个两步走的机制：第一步 $A+B \rightleftharpoons I$ 贼快，第二步 $I+C \rightarrow P$ 特别慢。谁才是决速步（RDS）？还有里面那个凭空冒出来的 $I$ 算是中间体还是催化剂啊？

#### respond

解答过程：

  

- Rate-determining step (RDS)：决速步就是整个机制里最慢的那一步。既然题目说第二步慢，那**第二步 ($I+C\rightarrow P$) 就是 RDS**。就像木桶效应，最慢的那块木板决定了装水的量，慢步骤决定了总反应的速度。
    
- 中间体 (Intermediate)：是指在某一步反应中生成，然后在后续步骤中又被消耗掉的临时物质。在这里，**$I$** 在第一步作为产物生成，在第二步作为反应物消耗掉，总方程式里看不见它，所以 $I$ 就是中间体。

#### reflection

中间体和催化剂的区别我终于捋清了：中间体是“从无到有，再从有到无”（先出现在右边，后出现在左边）；催化剂是“一开始就有，最后又全须全尾地出来”（先左后右）。
    

### Learning record — 2026-12-06 — Lesson 4: Reaction mechanisms (Q2)

#### question

老师总强调不能看总方程式的系数来写 rate law，但为啥有的题给个“基元反应（elementary step）” $2A+B \rightarrow \dots$，就能直接拿前面的系数当级数用？这俩到底啥区别？

#### respond

解答过程：

  

- 基元步骤的速率方程：如果明确说了这是“基元反应（Elementary step）”，意味着反应物分子真的在微观上一步之内相撞并反应了。这时候系数就可以直接当成反应级数写。所以速率方程直接是：$rate = k[A]^2[B]$。
    
- 为什么总方程式不行：大多数化学反应都不是一步完成的，而是由好几个基元步骤串联起来的“黑匣子”。总方程式只告诉我们最终状态，没告诉我们中间到底发生了什么、谁是慢步骤。所以**实验速率方程只能靠实验测出**，绝对不能从总方程式的系数直接抄。

#### reflection

“基元反应系数能当级数用，总反应系数不行”，这句话必须刻在脑子里。这也是为什么有些物质在总方程式里系数是 2，但在 rate law 里级数却是 1，因为在它对应的真实机制里，参与慢步骤的该分子只有 1 个。
    

### Learning record — 2026-12-06 — Lesson 4: Reaction mechanisms (Q3)

#### question

实验测出来的 rate law 是 $rate=k[A][B]$。现在有人提了个机制，说第一步 $A+C \rightarrow I$ 是慢步骤，第二步 $I+B \rightarrow \text{products}$ 是快步骤。这个机制靠谱吗？怎么判断一个机制行不行？

#### respond

解答过程： 判断机制成不成立，核心看**该机制推导出的理论速率方程，是否等于实验速率方程**。

由给定的机制，慢步骤（RDS）是第一步：$A+C\rightarrow I$。

因为 RDS 决定整个反应速率，所以理论速率方程可以直接从第一步基元反应写出：

$rate_{\text{theor}} = k_1[A]^1[C]^1 = k_1[A][C]$。

但是，题目测出的真实实验速率方程是 $rate = k[A][B]$。

两者**不一致**（理论推出来有 C 没有 B，实验测出来有 B 没有 C）。

所以，**该机制不能解释实验速率方程，这个机制是不合理的**。

#### reflection

验证机制两步走：1. 机制加起来得等于总反应式；2. 慢步骤推出来的 rate law 必须和实验测出来的一模一样。这题明显卡在了第二步。

  

### Learning record — 2026-12-06 — Lesson 5: Activation energy and reaction rate (Q1)

#### question

阿伦尼乌斯方程那个式子 $k = Ae^{-E_a/RT}$ 看着好吓人，温度 $T$ 一升高，速率常数 $k$ 到底是怎么跟着变大的？活化能 $E_a$ 在这里面扮演了啥角色？

#### respond

解答过程：

  

- 温度与 $k$ 的关系：绝对温度 $T$ 在分母的负指数项里。当 $T$ 升高时，$E_a/RT$ 变小，所以负指数 $-E_a/RT$ 变大（也就是没那么负了）。这就导致指数 $e^{-E_a/RT}$ 的整体值变大，所以**速率常数 $k$ 会随着温度升高而增大**，反应变快。
    
- 活化能 $E_a$ 的作用：$E_a$ 是反应发生必须跨越的能量屏障。$E_a$ 越大，$e^{-E_a/RT}$ 越小，$k$ 越小，反应越难发生。同时，$E_a$ 决定了反应对温度的“敏感度”：$E_a$ 越大的反应，升温带来的加速效果越明显。

#### reflection

用数学解释化学有时候有点绕，关键是讲清楚“负指数没那么负了”。用大白话说就是：温度提供动能，帮更多分子翻越了活化能这座大山。
    

### Learning record — 2026-12-06 — Lesson 5: Activation energy and reaction rate (Q2)

#### question

如果题目给了俩温度下的 $k$ 值，比如 300 K 对应 $1.5\times10^{-3}$，330 K 对应 $6.0\times10^{-3}$，让我求活化能 $E_a$。我该用哪个公式套进去算？容易错在哪？

#### respond

解答过程： 这是双点阿伦尼乌斯方程的计算。

关系式（公式表里有）：$\ln\left(\frac{k_2}{k_1}\right) = \frac{E_a}{R}\left(\frac{1}{T_1} - \frac{1}{T_2}\right)$

怎么估算：

  

1. 把已知数据代入：$T_1 = 300\ \mathrm K$, $k_1 = 1.5\times10^{-3}$; $T_2 = 330\ \mathrm K$, $k_2 = 6.0\times10^{-3}$。
    
2. 气体常数代入 $R = 8.314\ \mathrm{J/(mol\cdot K)}$（注意这里一定要用 8.314 这个，因为它带焦耳 J 单位，不能用算气体的 0.08206）。
    
3. 方程变形求 $E_a$： $\ln(\frac{6.0\times10^{-3}}{1.5\times10^{-3}}) = \frac{E_a}{8.314}(\frac{1}{300} - \frac{1}{330})$ 算出来 $E_a$ 会是一个很大的数字（单位是 J/mol），通常最后要除以 1000 换算成 kJ/mol。

#### reflection

这个公式超级容易把 $T_1$ 和 $T_2$ 搞反。记住如果等式左边是 $\ln(k_2/k_1)$，右边括号里就是 $(1/T_1 - 1/T_2)$。还要时刻提防 $E_a$ 的单位陷阱。
    

### Learning record — 2026-12-06 — Lesson 5: Activation energy and reaction rate (Q3)

#### question

在那个能量分布图上（就是有座山那个图），加了催化剂之后，活化能、起点终点的高度差（$\Delta H$），还有反应速率，这三个到底谁变谁不变？我老怕记混了。

#### respond

解答过程： 在能量分布图（Energy profile）上画出两条线（有催化剂和无催化剂）进行比较：

  

1. 活化能 ($E_a$)：加了催化剂后，山峰的顶点变低了。正反应和逆反应的活化能都显著**减小**。
    
2. 能量差 ($\Delta H$)：反应物的起点高度和产物的终点高度**完全不变**。因为催化剂不改变物质本身的能量状态。所以 $\Delta H$ 不变。
    
3. 反应速率：由于 $E_a$ 减小，更多的分子拥有越过能量屏障的动能，正逆反应的速率都**加快**了。

#### reflection

能量图题必考！我之前有个误区以为催化剂会让放热反应放更多热，大错特错。$\Delta H$ 属于热力学（管方向），$E_a$ 属于动力学（管快慢）。催化剂只管快慢，不管热量。
    

### Learning record — 2026-12-06 — Lesson 6: Catalysis (Q1)

#### question

都说催化剂能加快反应，它到底是咋办到的？它会不会偷偷改变反应物和产物之间的总能量差（放热/吸热）？简答题该怎么写才能拿满分？

#### respond

初始思路： 催化剂降低了活化能。

订正解答：

  

- 怎么加快反应：仅仅说“降低活化能”是不够严谨的。催化剂是通过参与反应并提供一条全新的、活化能更低的反应机制（Alternative reaction pathway / mechanism）来加快反应的。新机制的 $E_a$ 低了，速率常数 $k$ 就变大了。
    
- 是否改变总能量差：**不改变**。因为反应物和产物的内部化学势能由它们本身的化学键决定，不随反应路径的改变而改变。只要起点（反应物）和终点（产物）一样，它们之间的焓变（$\Delta H$）就恒定不变。

#### reflection

在 FRQ 简答题里，遇到催化剂，必须像念咒语一样写出标准答案 "It provides an alternative mechanism/pathway with a lower activation energy"。
    

### Learning record — 2026-12-06 — Lesson 6: Catalysis (Q2)

#### question

有道题说本来是用一块固体催化剂，后来把它捣碎研磨成了细粉末，问反应速率会怎么变。这跟表面积或者活性位点有关系吗？

#### respond

解答过程： 反应速率会**增加**。

当固体被研磨成更细的粉末时，它的总体积没变，但暴露在外面的**表面积（Surface area）大幅增加**。

对于这种固体催化气体分子反应的场景（非均相催化），反应只能在催化剂的表面发生。表面积越大，暴露出的活性位点（Active sites）就越多。这使得气体分子有更高的概率与催化剂碰撞并吸附在活性位点上发生反应，从而显著加快反应速率。

#### reflection

联想一下烤肉，肉切成小块（表面积大）熟得更快。英文答题时关键词就是 "increased surface area" 和 "more active sites available for collision"。

  

### Learning record — 2026-12-06 — Lesson 6: Catalysis (Q3)

#### question

书上那个均相催化（homogeneous）和非均相催化（heterogeneous）名字也太像了吧，它俩到底啥区别？能各举个好记的例子吗？

#### respond

解答过程：

- Homogeneous catalyst（均相催化剂）：催化剂与反应物处于**同一个物理相态**（比如都在溶液里，或都是气体）。_例子_：在液态的水溶液中，滴加液态的硫酸（$H^+$ 离子）来催化酯的水解反应。大家都在液相里，混为一体。
    
- Heterogeneous catalyst（非均相催化剂）：催化剂与反应物处于**不同的物理相态**（通常是固体催化剂催化气体或液体反应）。_例子_：汽车底盘里的尾气净化器。废气是气态（$NO$, $CO$），里面布满的铂/钯（Pt/Pd）催化剂是固态。气体分子必须跑到固体金属表面去发生反应。

#### reflection

看词根记单词：Homo- 就是 same（相同相态），Hetero- 就是 different（不同相态）。工业上其实很喜欢用非均相催化，因为反应完了只要一过滤，就能把固体催化剂收回来重复利用，特别方便。
    

## Concepts to revisit

- 双点 Arrhenius 计算公式推导：虽然不常要求手算，但要清楚 $R=8.314$ 和 $E_a$ 的单位对应关系，自己推导时极容易算错 $1/T$ 的正负号。
    
- 复杂机制推导实验速率方程：如果 Step 1 是快平衡（Fast equilibrium），Step 2 是 RDS。遇到中间体在 RDS 的反应物里，必须要用第一步的 $rate_{\text{forward}} = rate_{\text{reverse}}$，也就是 $k_1[A][B] = k_{-1}[\text{Intermediate}]$，反解出 $[\text{Intermediate}]$ 再代入慢步骤，这是我最容易卡壳的地方，下周必须再找几道历年 FRQ 练一下代数替换。
    

## Mistakes and corrections

|**Date**|**Topic**|**Mistake**|**Correction**|
|---|---|---|---|
|2026-12-06|Rate Law Calculation|算级数倍数时，直接拿倍数乘浓度：$rate = k \cdot 2[A]^2[B]$，以为速率变成 2 倍。|漏掉了平方！应该是 $(2[A])^2 = 4[A]^2$，所以速率变成 4 倍。以后这种题必须带括号展开，不能跳步心算。|
|2026-12-06|First-order $t_{1/2}$|遇到半衰期题，还在老老实实算 $k = 0.693 / t_{1/2}$，然后代入冗长的积分公式。|如果时间恰好是半衰期的整数倍（比如 36 min 是 12 min 的 3 倍），直接把初始浓度连除以 2 除三次即可，省时而且绝对不易算错。|
|2026-12-06|Catalyst Explanation|FRQ 简答题里回答催化剂作用时只写了 "It lowers the activation energy."，没拿全分。|这种表述不够严谨，AP 阅卷人想看的是 mechanism 的改变。标准答案必须写全："It provides an alternative reaction pathway/mechanism with a lower activation energy."|
