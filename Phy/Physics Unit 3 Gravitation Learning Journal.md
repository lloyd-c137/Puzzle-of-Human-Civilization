---
layout: default
title: Physics Unit 3 — Gravitation Learning Journal
permalink: /physics/unit-3-gravitation-journal/
section: Physics
summary: Comprehensive learning record for universal gravitation, free fall, applied orbital motion, and the Neptune orbital period exploration activity.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Physics
unit: "Unit 3: Gravitation"
---

# Physics Unit 3 — Gravitation Learning Journal

## Unit purpose

本单元主要学习万有引力定律（Universal Gravitation）、质量与重量的区别、自由落体运动、向心力与轨道运动综合计算（Apply orbital motion），并通过海王星公转周期探索活动（Neptune orbital period activity）运用天体轨道数据与开普勒关系解释为什么海王星的一年比地球长。学习重点是把公式结构、方向性、距离平方变化以及轨道运动模型联系起来，而不只是死记 $F_g = mg$。

## Progress dashboard

| Topic | Last updated | Next step |
| --- | --- | --- |
| Newton's law of gravitation | 2026-11-13 | 继续练习质量与距离同时变化时的比例计算，确保不错漏平方项。 |
| Free fall and weight | 2026-11-13 | 严格区分质量（mass）、重量（weight）以及局部重力加速度 $g$。 |
| Apply orbital motion & centripetal force | 2026-11-13 | 已完成向心力与万有引力联立推导、卫星轨道速率及轨道高度对比综合计算题。 |
| Activity: Neptune's long year | 2026-11-13 | 已完成太阳系行星轨道数据建模、开普勒 $T^2 \propto r^3$ 验证与海王星公转周期活动记录。 |
| Khan Academy Unit 3 test | 2026-11-13 | 一次完成测试并取得 10/10（100%）的成绩。 |

## Key knowledge and vocabulary

| Concept or term | My current explanation | Example or connection |
| --- | --- | --- |
| Universal gravitation | 任意两个有质量的物体之间都存在相互吸引的引力，大小满足 $F = G\frac{m_1 m_2}{r^2}$。 | 地球与物体之间的引力非常明显，而日常两个小物体之间的引力因质量太小而极微弱。 |
| Inverse-square relationship | 万有引力与距离的平方成反比：距离变为原来的 $2$ 倍时，引力变为原来的 $\frac{1}{4}$；与质量则成正比。 | 计算比例题时不能把“距离加倍”误认为“引力减半”。 |
| Mass and weight | Mass（质量）表示物体所含物质的多少，不随位置改变；Weight（重量）是引力作用在物体上的力，$W = mg$，随局部 $g$ 变化。 | 同一个物体带到月球上，质量保持不变，但重量约为地球上的六分之一。 |
| Free fall | 忽略空气阻力时，只受重力作用的运动称为自由落体，近地表加速度约为 $g \approx 9.8\text{ m/s}^2$。 | 物体质量不同并不意味着自由落体加速度不同，重物和轻物在真空中同时落地。 |
| Centripetal force | 指向圆心的合力；它不是一种额外的新力，而是由引力、绳子张力或摩擦力等真实力提供。 | 行星绕太阳运行时，太阳对行星的万有引力提供了所需的向心力（$F_c = F_g$）。 |
| Orbital speed & period | 联立 $\frac{mv^2}{r} = G\frac{Mm}{r^2}$ 可得圆轨道速率 $v = \sqrt{\frac{GM}{r}}$，周期 $T = \frac{2\pi r}{v} = 2\pi\sqrt{\frac{r^3}{GM}}$。 | 轨道半径 $r$ 越大，稳定圆轨道的运行速率 $v$ 越慢，公转周期 $T$ 越长。 |
| Neptune's orbital period | 海王星平均轨道半径约为 $30.07\text{ AU}$（地球的 $30$ 倍），周长更长且太阳引力更弱、公转更慢，周期约 $164.8$ 地球年。 | 用天文单位（$\text{AU}$）与地球年（$\text{yr}$）计算时，$T^2 = r^3$ 可直接验证各行星公转周期。 |

## Learning records

### Learning record — 2026-11-11 — Lesson 1: Universal gravitation & inverse-square law

#### question
如果两个物体之间的距离从 r 增加到 2r，其他条件不变，万有引力不应该是变成原来的一半吗？为什么答案是四分之一？

#### respond
**初始思路：** 我一开始直接按线性反比来算，觉得距离变成 $2$ 倍，引力就除以 $2$ 变成 $\frac{1}{2}F$。

**订正解答：** 万有引力公式中的距离在分母的平方项里：

$$F = G\frac{m_1 m_2}{r^2}$$

当距离从 $r$ 增加到 $2r$ 时，代入公式得：

$$F' = G\frac{m_1 m_2}{(2r)^2} = G\frac{m_1 m_2}{4r^2} = \frac{1}{4}F$$

因此引力变为原来的四分之一，而不是二分之一。我在 Khan Academy 的 Newton's law of gravitation 理解练习中也专门核对了这一规律，最终拿到 **4/4**。

#### reflection
遇到比例变化题时，不能只凭“距离变两倍”做口算直觉判断，必须把变化后的量完整代回公式（尤其是带括号平方 $(2r)^2$），再进行约分。

---

### Learning record — 2026-11-11 — Lesson 1: Combining mass and distance changes

#### question
两个物体之间的引力原本是 F，如果其中一个物体的质量变成原来的 3 倍，同时两物体距离变成原来的 2 倍，新的引力是 F 的多少倍？

#### respond
**初始思路：** 容易产生的计算失误是质量乘 $3$ 后，距离只除以 $2$，得出 $1.5F$。

**解答过程：** 质量与引力成正比（一次方），距离与引力成平方反比（二次方），两者必须分开计算。根据 $F = G\frac{m_1 m_2}{r^2}$：

$$\frac{F'}{F} = \frac{3}{2^2} = \frac{3}{4} = 0.75$$

所以新的引力变为原来的 $0.75$ 倍（即 $\frac{3}{4}F$）。此外，这两个物体彼此受到的引力大小依然相等、方向相反，符合牛顿第三定律。

#### reflection
做这类多变量比例题时，先在草稿纸上写下“质量倍数 $\div$ 距离倍数的平方”，再往里填数字，可以彻底避免漏掉平方项。

---

### Learning record — 2026-11-11 — Lesson 1: Gravitational interaction between everyday objects

#### question
既然万有引力定律说任意两个有质量的物体之间都有引力，那为什么我和桌子放在一起，完全感觉不到互相吸引？地球拉我和我拉地球的力是一样大的吗？

#### respond
**解答过程：** 万有引力常量 $G$ 非常小（$G \approx 6.67 \times 10^{-11}\text{ N}\cdot\text{m}^2/\text{kg}^2$）。人与桌子之间虽然确实存在万有引力，但由于两者的质量都很小，算出来的引力微乎其微，远小于桌面摩擦力等日常阻力，所以完全察觉不到。而地球的质量极大（约 $6 \times 10^{24}\text{ kg}$），因此地球与人之间的引力非常显著。同时，根据牛顿第三定律，地球拉人的力与人拉地球的引力大小完全相等、方向相反。

#### reflection
这把前一单元的牛顿第三定律和万有引力公式打通了：引力永远是成对出现的，平时感觉不到“人拉地球”，是因为地球质量太大，加速度几乎为零。

---

### Learning record — 2026-11-12 — Lesson 2: Mass vs. weight on different planets

#### question
mass 和 weight 在中文里经常都说“多重”，物理里到底怎么严格区分？如果我带一个物体去月球，它的 mass 和 weight 哪个会变，哪个不变？

#### respond
**解答过程：**
- **Mass（质量）：** 衡量物体内部所含物质的多少，单位是 $\text{kg}$。它是物体的固有属性，无论带到地球、月球还是太空，质量都**保持不变**。
- **Weight（重量）：** 衡量星球引力对物体施加的力的大小，单位是 $\text{N}$，计算公式为 $W = mg$。因为月球表面的重力加速度 $g_{\text{moon}}$ 约为地球的 $\frac{1}{6}$，所以同一个物体在月球上的重量会**减小为地球上的六分之一**。

#### reflection
读英文物理题时一定要看清问的是 mass（答 $\text{kg}$）还是 weight（答 $\text{N}$），不能混为一谈。

---

### Learning record — 2026-11-12 — Lesson 2: Free fall acceleration of different masses

#### question
不考虑空气阻力，取 g = 9.8 m/s²，一个 5 kg 的铁球和一个 2 kg 的木球同时从同一高度自由落下，5 kg 的球更重，它下落的加速度难道不会比 2 kg 物体大吗？

#### respond
**初始思路：** 直觉上总觉得“更重的物体受引力大，应该落得更快、加速度更大”。

**订正解答：** 在忽略空气阻力的理想自由落体模型中，两个物体的下落加速度**完全相同**，都等于 $g = 9.8\text{ m/s}^2$。虽然 $5\text{ kg}$ 物体受到的重力更大（$W_5 = 5 \times 9.8 = 49\text{ N}$，而 $W_2 = 2 \times 9.8 = 19.6\text{ N}$），但它的惯性（质量）也成正比增大。代入牛顿第二定律：

$$a = \frac{F_g}{m} = \frac{mg}{m} = g$$

质量 $m$ 在分子分母中相互约掉，因此所有自由落体在近地表具有相同的加速度。

#### reflection
“更重”只能说明 weight 更大，不能推出 free-fall acceleration 更大。答题时必须先确认模型是否忽略空气阻力，再把重量和加速度分开讨论。

---

### Learning record — 2026-11-12 — Lesson 3: Centripetal force and tangential velocity

#### question
卫星绕着地球做圆周运动，题目老问“向心力”是什么。向心力是一种和万有引力并列的新力吗？如果突然没有向心力了，卫星会直接掉下来还是停在原地？

#### respond
**初始思路：** 我起初容易把向心力当成一种单独的力，还误以为一旦失去向心力，物体就会停在原地。

**订正解答：**
1. **向心力的本质：** 向心力（Centripetal force）并不是一种独立于基本相互作用之外的新力，它指的是**指向圆心的合力**。在行星—卫星系统中，就是由万有引力提供了维持圆周运动所需的向心力（$F_c = F_g$）。
2. **失去向心力的运动：** 如果指向圆心的引力突然消失，卫星不会停在原地，而是会由于惯性，沿着当前位置的**切线方向**做匀速直线运动飞离轨道。正是切向速度与指向地心的引力共同作用，使卫星在“不断向地球下落”的同时恰好绕地球做圆周运动。

#### reflection
画卫星受力图时，绝对不能在万有引力之外再多画一个箭头标作“向心力”，那样会造成重复受力分析。

---

### Learning record — 2026-11-12 — Apply Orbital Motion (1): Satellite orbital speed & altitude trade-off

#### question
一颗质量为 800 kg 的气象卫星在距离地心 $r_1 = 7.0 \times 10^6\text{ m}$ 的低圆轨道运行（地球质量 $M_E = 5.97 \times 10^{24}\text{ kg}$，$G = 6.67 \times 10^{-11}\text{ N}\cdot\text{m}^2/\text{kg}^2$）。卫星受到的向心力和运行速率怎么算？如果把卫星转移到半径为 $4r_1$ 的更高圆轨道，新轨道的运行速率和周期分别是原来的多少倍？

#### respond
**解答过程：**
1. **卫星受到的向心力（由万有引力提供）：**

$$F_c = F_g = G\frac{M_E m}{r_1^2} = \frac{(6.67 \times 10^{-11})(5.97 \times 10^{24})(800)}{(7.0 \times 10^6)^2} \approx 6{,}501\text{ N}$$

2. **圆轨道运行速率：** 联立向心力与万有引力公式 $\frac{mv^2}{r_1} = G\frac{M_E m}{r_1^2}$（卫星质量 $m$ 约去）：

$$v_1 = \sqrt{\frac{GM_E}{r_1}} = \sqrt{\frac{(6.67 \times 10^{-11})(5.97 \times 10^{24})}{7.0 \times 10^6}} \approx 7{,}542\text{ m/s}\text{（约 }7.54\text{ km/s）}$$

3. **转移到 $r_2 = 4r_1$ 高轨道后的比例变化：**
   - **运行速率：** 由 $v \propto \frac{1}{\sqrt{r}}$，当 $r_2 = 4r_1$ 时，$v_2 = \frac{1}{\sqrt{4}}v_1 = \frac{1}{2}v_1$，速率变为原来的**二分之一**（约 $3.77\text{ km/s}$）。
   - **运行周期：** 由 $T = \frac{2\pi r}{v} \propto r^{3/2}$，当 $r_2 = 4r_1$ 时，$T_2 = 4^{3/2} T_1 = 8 T_1$，周期变为原来的 **$8$ 倍**。

#### reflection
把 $F_c = mv^2/r$ 与 $F_g = GMm/r^2$ 联立后，我发现卫星的轨道速度 $v$ 和周期 $T$ 都与卫星自身质量 $m$ 无关，只取决于中心天体质量 $M$ 和轨道半径 $r$。

---

### Learning record — 2026-11-13 — Apply Orbital Motion (2): Binary star / exoplanet mass estimation

#### question
天文学家观测到一颗系外行星绕某恒星做近似圆周运动，测得其轨道半径为 $r = 1.5 \times 10^{11}\text{ m}$，公转周期为 $T = 1.58 \times 10^7\text{ s}$（约 0.5 地球年）。只知道行星的轨道半径和公转周期，不知道行星自身质量，怎么反推出中心恒星的质量 $M$？

#### respond
**解答过程：**
1. **计算行星轨道速率：**

$$v = \frac{2\pi r}{T} = \frac{2\pi (1.5 \times 10^{11}\text{ m})}{1.58 \times 10^7\text{ s}} \approx 5.965 \times 10^4\text{ m/s}$$

2. **联立求中心恒星质量 $M$：** 在 $\frac{mv^2}{r} = G\frac{Mm}{r^2}$ 中，行星质量 $m$ 在等式两边消去，因此不需要知道行星质量即可直接求得恒星质量 $M = \frac{v^2 r}{G}$（或 $M = \frac{4\pi^2 r^3}{GT^2}$）：

$$M = \frac{(5.965 \times 10^4\text{ m/s})^2 (1.5 \times 10^{11}\text{ m})}{6.67 \times 10^{-11}\text{ N}\cdot\text{m}^2/\text{kg}^2} \approx 8.0 \times 10^{30}\text{ kg}$$

（约为太阳质量 $2.0 \times 10^{30}\text{ kg}$ 的 $4$ 倍。）

#### reflection
这道题让我理解了天文学家是如何“称量”遥远恒星质量的：只要观测到绕行行星或卫星的轨道半径 $r$ 和公转周期 $T$，就能通过 $M = \frac{4\pi^2 r^3}{GT^2}$ 算出中心天体的质量。

---

### Learning record — 2026-11-13 — Neptune Activity: Planetary orbital data modeling & Kepler's relation

#### question
在海王星公转周期探索活动中，我整理了太阳系几颗主要行星的轨道半径（以地球轨道半径 $1.00\text{ AU}$ 为基准），发现海王星距离太阳 $30.07\text{ AU}$，但它的公转周期不是地球的 $30$ 倍，而是长达 $164.8$ 个地球年。为什么周期增长比轨道半径快这么多？

#### respond
**活动数据建模与物理机制分析：**
我以地球轨道半径 $r_{\text{Earth}} = 1.00\text{ AU}$、地球公转周期 $T_{\text{Earth}} = 1.00\text{ yr}$、地球所受太阳引力与公转速率为基准（$1.00$），代入万有引力与圆周运动比例关系计算了各行星的相对物理量：

| 行星 | 平均轨道半径 $r$ ($\text{AU}$) | 太阳引力相对强度（$\propto 1/r^2$） | 相对公转速率（$\propto 1/\sqrt{r}$） | 理论周期 $T = r^{3/2}$ ($\text{yr}$) | 实测公转周期 ($\text{yr}$) |
| --- | --- | --- | --- | --- | --- |
| 地球 (Earth) | $1.00$ | $1.00$ | $1.00$ | $1.00$ | $1.00$ |
| 火星 (Mars) | $1.52$ | $0.433$ | $0.811$ | $1.87$ | $1.88$ |
| 木星 (Jupiter) | $5.20$ | $0.0370$ | $0.439$ | $11.86$ | $11.86$ |
| 土星 (Saturn) | $9.58$ | $0.0109$ | $0.323$ | $29.65$ | $29.46$ |
| **海王星 (Neptune)** | **$30.07$** | **$0.00111$（约 $\frac{1}{904}$）** | **$0.182$（约 $18.2\%$）** | **$164.9$** | **$164.8$** |

**结论解释：**
如果海王星以和地球相同的速度运行，公转周期确实只需要 $30.07$ 年；但周期长达 $164.8$ 年是因为**两个因素同时叠加**：
1. **轨道周长更长：** 轨道周长 $C = 2\pi r$ 变为地球的 **$30.07$ 倍**；
2. **引力减弱导致公转速率大幅降低：** 太阳引力按平方反比减弱为地球处的 $\frac{1}{30.07^2} \approx \frac{1}{904}$，维持圆轨道所需的切向公转速率（$v \propto 1/\sqrt{r}$）仅为地球的 $\frac{1}{\sqrt{30.07}} \approx 18.2\%$（约 $5.43\text{ km/s}$，远慢于地球的 $29.8\text{ km/s}$）。

路程变为 $30.07$ 倍，而速度降为 $0.182$ 倍，两者相除得到 $T = \frac{30.07}{0.182} = 30.07^{3/2} \approx 164.9\text{ yr}$，与实测数据 $164.8\text{ yr}$ 完全吻合。

#### reflection
通过亲手建立这张行星轨道数据对比表，我彻底纠正了之前“海王星一年长只是因为路程远”的片面理解。用 $T = 2\pi r / v \propto r^{3/2}$ 把“周长变长”和“引力变弱导致速度变慢”合并起来，定量数据与物理定性解释就完全一致了。

---

### Learning record — 2026-11-13 — Khan Academy Unit 3 test review

#### question
如果一颗人造卫星在地球表面附近低空做匀速圆周运动（忽略空气阻力），它处于“失重”状态是因为它不受地球重力作用了吗？

#### respond
**解答过程：** 这是本单元概念辨析的核心易错点——低空轨道卫星**依然受到强大的地球万有引力作用**（高度较低时重力加速度仍接近 $9.8\text{ m/s}^2$）。卫星之所以表现为“失重”，是因为地球对卫星及其内部物体的万有引力全部用来提供做圆周运动的向心加速度（$a_c = g$），卫星与内部物体以完全相同的加速度不断向地球“自由下落”，彼此之间没有支持力挤压，所以产生了失重感。

带着这一清晰的受力图像，我独立完成了 Khan Academy Physics Unit 3 的单元测试，最终取得 **10/10 correct（100%）** 的满分成绩。

#### reflection
能够一次性拿满 10/10，说明本单元的核心公式和天体轨道物理图像已经扎实地建立起来。接下来我会继续保持“先联立 $F_c = F_g$ 推导变量依赖关系、再代入倍数或数据”的解题习惯。

## Concepts to revisit

- 在万有引力比例题中，先写出质量的正比项，再写出距离的平方反比项（注意括号平方）。
- 解释自由落体现象时，主动说明是否忽略空气阻力，并将 weight 与 acceleration 分开表述。
- 画轨道受力图时，只画万有引力等真实力，不把向心力当成独立于引力之外的新力重复画出。
- 解决轨道应用题时，熟练联立 $\frac{mv^2}{r} = G\frac{Mm}{r^2}$ 推导 $v \propto r^{-1/2}$ 与 $T \propto r^{3/2}$，并结合“轨道周长更长”和“引力减弱导致公转更慢”解释外行星周期。

## Mistakes and corrections

| Date | Topic | Mistake | Correction |
| --- | --- | --- | --- |
| 2026-11-11 | Inverse-square law | 曾把两物体距离加倍误算为万有引力减半。 | 距离在分母平方项中，代入 $(2r)^2$ 后引力变为原来的 $\frac{1}{4}$。 |
| 2026-11-11 | Combined ratio | 多变量比例题中对距离变化漏掉平方，误除以 $2$ 而非 $4$。 | 先写“质量倍数 $\div$ 距离倍数的平方”，再代入数值计算。 |
| 2026-11-12 | Free fall | 直觉上把“物体更重”等同于“自由落体加速度更大”。 | 忽略空气阻力时，重力与质量成正比，代入 $a = F/m$ 后质量约去，加速度均为 $g$。 |
| 2026-11-12 | Centripetal force | 曾把向心力当成一种新的基本力，并误认为失去向心力物体会停在原地。 | 向心力是指向圆心的合力（由引力提供）；失去向心力后物体沿切线方向飞出。 |
| 2026-11-13 | Neptune orbital period | 解释海王星一年更长时，最初只考虑了轨道周长更长。 | 通过行星轨道数据建模验证：$r$ 增大 $30$ 倍使周长变长 $30$ 倍，同时引力减弱使公转速率降至 $18.2\%$，共同导致周期长达 $164.8\text{ yr}$（$T \propto r^{3/2}$）。 |
