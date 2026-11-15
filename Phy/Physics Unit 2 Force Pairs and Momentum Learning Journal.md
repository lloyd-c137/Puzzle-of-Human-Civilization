---
layout: default
title: Physics Unit 2 — Force Pairs and Momentum Learning Journal
permalink: /physics/unit-2-force-pairs-and-momentum-journal/
section: Physics
summary: Comprehensive learning record for Newton's third law, force pairs, system boundaries, momentum, impulse, conservation, and safety-cushion engineering design.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Physics
unit: "Unit 2: Force pairs and momentum"
---

# Physics Unit 2 — Force Pairs and Momentum Learning Journal

## Unit purpose

本单元主要学习 Newton's Third Law、force pairs、system boundaries、momentum、impulse 以及 conservation of momentum，并将这些物理规律应用于碰撞分析、减速停止过程以及安全缓冲工程活动（Safety-cushion engineering activity）的设计与测试。本日志完整整合了 Lesson 1–3 的 Check Out 题目、Lesson 4 安全缓冲工程实验过程记录，以及 Unit 2 单元测试复盘。

## Progress dashboard

| Topic | Last updated | Next step |
| --- | --- | --- |
| Newton's third law and force pairs | 2026-11-13 | 继续在受力图中明确标出每个力的施力者与受力物体。 |
| Momentum as a vector | 2026-11-13 | 坚持先划定 system boundary 与正方向，再用带符号速度求解碰撞问题。 |
| Conservation of momentum | 2026-11-13 | 列方程前先写清 system boundary，再检查外部冲量是否可以忽略。 |
| Impulse and force–time graphs | 2026-11-13 | 严格区分初始动量、动量变化量 $\Delta p$ 与停止冲量的方向。 |
| Engineering: safety cushions | 2026-11-13 | 已完成原型设计、跌落测试观察、缓冲结构迭代改进与峰值冲击力对比记录。 |
| Khan Academy Unit 2 test | 2026-11-13 | 针对缓冲结构错题复习后完整重做，最终取得 10/10（100%）的成绩。 |

## Key knowledge and vocabulary

| Concept or term | My current explanation | Example or connection |
| --- | --- | --- |
| Newton's third law | 相互作用的两个物体彼此施力，两个力大小相等、方向相反，且分别作用在两个不同物体上。 | 桌面对书向上的支持力，与书对桌面向下的压力是一对作用力与反作用力；它们不是作用在同一物体上的平衡力。 |
| Force pair | 判断第三定律力对时，先确认“这两个力分别作用在哪个物体上”。 | 地球对书向下的引力，与书对地球向上的引力构成一对 force pair。 |
| System boundary | 研究系统包含哪些物体，决定了某个力属于 internal force 还是 external force。 | 若系统为“人＋车”，人在车内推扶手属于内力；若脚蹬地面，地面对脚的力跨越了系统边界，属于外力。 |
| Momentum | $p = mv$。动量由质量和速度共同决定，由于速度具有方向，动量也是矢量（vector quantity）。 | 两个质量相等、速率相同但运动方向相反的物体，动量大小相同、方向相反，系统总动量为零。 |
| Conservation of momentum | 当系统受到的净外部冲量为零或可忽略时，相互作用前后的系统总动量保持不变。 | 在完全非弹性碰撞（粘在一起）中，需要将所有共同运动物体的质量计入碰撞后的总质量。 |
| Impulse | $J = F_{\mathrm{avg}}\Delta t = \Delta p$。冲量等于物体动量的变化量，而不直接等于初始动量。 | 使运动物体停下时，停止冲量的方向与物体初始动量方向相反。 |
| Force–time graph | 力—时间图像（$F\text{–}t$ graph）下方的有符号面积代表冲量。 | 面积相同代表动量变化 $\Delta p$ 相同；延长接触时间可以在 $\Delta p$ 不变的情况下减小平均作用力。 |
| Safety cushion engineering | 安全气囊、缓冲垫和可变形吸能结构通过逐步形变延长碰撞停止时间 $\Delta t$，在总动量变化 $\Delta p$ 固定的前提下大幅降低平均及峰值冲击力。 | 缓冲结构不能消除 $\Delta p$，且应尽量避免高弹性反弹（反弹会使 $|\Delta p|$ 翻倍）。 |

## Learning records

### Learning record — 2026-11-09 — Lesson 1 Check Out 1: Force pairs vs. balanced forces

#### question
一本书静止在桌面上。桌面对书的支持力与地球对书的重力是一对牛顿第三定律力吗？分别说出这两个力各自的反作用力，并指出受力物体。

#### respond
**初始思路：** 我起初容易把“桌面对书向上的支持力”和“地球对书向下的重力”当作一对牛顿第三定律力，因为它们大小相等、方向相反。

**最终解答：** **不是**。这两个力都作用在“书”这同一个物体上，它们是一对**平衡力（balanced forces）**，而不是牛顿第三定律的相互作用力。它们各自的反作用力分别是：
1. **桌面对书向上的支持力：** 其反作用力是**书对桌面向下的压力**，受力物体是**桌面**。
2. **地球对书向下的重力：** 其反作用力是**书对地球向上的万有引力**，受力物体是**地球**。

#### reflection
判断是否为牛顿第三定律力对，不能只看“大小相等、方向相反”，首要步骤是确认两个力是否分别作用在**两个不同的物体**上。

---

### Learning record — 2026-11-09 — Lesson 1 Check Out 2: Interaction between unequal masses

#### question
两辆小车质量分别为 2 kg 和 5 kg，在水平无摩擦轨道上相互推开。每辆车受到对方 10 N 的力。分别求两车加速度的大小与相对方向，并解释为什么加速度不相等。

#### respond
**解答过程：** 根据牛顿第三定律，两辆小车受到的相互作用力大小均为 $10\text{ N}$，方向相反。根据牛顿第二定律 $a = \frac{F_{\text{net}}}{m}$：
- **$2\text{ kg}$ 小车的加速度大小：** $a_1 = \frac{10\text{ N}}{2\text{ kg}} = 5\text{ m/s}^2$
- **$5\text{ kg}$ 小车的加速度大小：** $a_2 = \frac{10\text{ N}}{5\text{ kg}} = 2\text{ m/s}^2$
- **相对方向：** 两辆小车的加速度方向**完全相反**（分别沿彼此推开的反方向运动）。

**原因解释：** 尽管两车受到的相互作用力大小相等，但由于两车的**质量（惯性）不同**，在相同合外力作用下，质量较小的 $2\text{ kg}$ 小车惯性更小，因此产生的加速度更大（$5\text{ m/s}^2 > 2\text{ m/s}^2$）。

#### reflection
这让我分清了“相互作用力相等”和“加速度相同”是两回事：力大小相等由牛顿第三定律决定，而加速度大小由质量（惯性）决定。

---

### Learning record — 2026-11-10 — Lesson 1 Check Out 3: System boundaries and external interactions

#### question
坐在小车里推车内扶手，能否仅靠这一对内力使“人＋车”系统的整体水平运动发生改变？改为脚蹬地面时，哪个外部相互作用可能改变系统运动？用系统边界说明理由。

#### respond
**解答过程：**
1. **推车内扶手：** **不能**。如果把**“人＋车”**划定为研究系统，人对扶手的推力与扶手对人的反作用力都发生在系统边界内部，属于**内力（internal forces）**。这对内力大小相等、方向相反，在系统内部完全抵消，系统所受的净外力为零，因此无法改变“人＋车”整体的水平运动状态。
2. **脚蹬地面：** 改为脚蹬地面时，**地面与脚之间的水平静摩擦力**（即脚向后蹬地、地面对脚施加向前的反作用力）可能改变系统的水平运动。
3. **系统边界解释：** 地面不属于“人＋车”这个系统。当脚向后蹬地时，地面对脚施加了一个跨越系统边界的向前推力（摩擦力），这个力来自系统外部，属于**外力（external force）**，使系统在水平方向产生净外力，从而改变“人＋车”整体的运动状态。

#### reflection
分析复杂物体运动时，先用虚线框定系统边界（system boundary），就能一眼分辨出哪些力在系统内部成对抵消，哪些力跨越边界充当外力。

---

### Learning record — 2026-11-10 — Lesson 2 Check Out 1: Momentum as a vector

#### question
两个物体质量相等、速率相同，但运动方向相反。它们的动量是否相同？系统总动量是多少？

#### respond
**初始思路：** 我一开始看到质量和速率都一样，差点直接回答“动量相同”，但算总动量时又觉得两个方向相反应该会抵消成零。

**订正解答：**
1. **动量是否相同：** **不相同**。动量是矢量（vector quantity），既有大小也有方向。虽然两个物体的动量**大小（magnitude）**相同（均为 $mv$），但它们的运动方向相反，因此动量不同。
2. **系统总动量：** 规定其中一个物体的运动方向为正方向，则两物体的动量分别为 $+mv$ 和 $-mv$，系统总动量为两者矢量和：

$$p_{\text{total}} = (+mv) + (-mv) = 0$$

#### reflection
这让我彻底纠正了把速率（speed）当速度（velocity）的习惯。比较两个物体的动量是否相同时，必须同时核对大小和方向。

---

### Learning record — 2026-11-11 — Lesson 2: Completely inelastic collision (clay & dog)

#### question
两团 2 kg 的橡皮泥撞在一起粘住了，一团原来速度 3 m/s，另一团静止，碰撞后两团一起运动的共同速度难道不是 3 m/s 吗？还有 Betty（40 kg）站在光滑冰面上接住以 3.0 m/s 跳来的 15 kg 小狗，共同速度怎么算？

#### respond
**初始思路：** 看到第二团橡皮泥原本静止不动，我最初直接以为碰撞后还是保持第一团原来的速度 $3\text{ m/s}$。

**订正解答：** 碰撞后两个物体粘在一起作为一个整体运动，系统总质量必须把静止物体也计入：
1. **橡皮泥碰撞：** 碰撞后总质量从 $2\text{ kg}$ 变成了 $2\text{ kg} + 2\text{ kg} = 4\text{ kg}$。水平外部冲量可忽略，系统总动量守恒：

$$p_i = (2\text{ kg})(3\text{ m/s}) + (2\text{ kg})(0\text{ m/s}) = 6\text{ kg}\cdot\text{m/s}$$

$$v_f = \frac{p_i}{m_{\text{total}}} = \frac{6\text{ kg}\cdot\text{m/s}}{4\text{ kg}} = 1.5\text{ m/s}$$

2. **接住移动的小狗：** 以小狗初始运动方向为正，初始总动量 $p_i = 15\text{ kg} \times 3.0\text{ m/s} = +45\text{ kg}\cdot\text{m/s}$，接住后总质量为 $40\text{ kg} + 15\text{ kg} = 55\text{ kg}$，共同速度为：

$$v_f = \frac{+45\text{ kg}\cdot\text{m/s}}{55\text{ kg}} \approx +0.82\text{ m/s}$$

#### reflection
做完全非弹性碰撞时，千万不能只盯着最初运动的那一个物体，必须把碰撞后粘在一起的所有物体都放进最终总质量里。

---

### Learning record — 2026-11-11 — Lesson 2 Check Out 2: Conservation of momentum with signed velocity

#### question
取向右为正。一辆 2 kg 小车以 3 m/s 向右运动，与静止的 1 kg 小车碰撞后粘在一起。忽略碰撞期间的外部水平冲量，求共同速度及系统碰撞前后的总动量。

#### respond
**解答过程：** 取向右为正方向，将两辆小车视为同一个系统：
1. **碰撞前系统总动量：**

$$p_i = m_1 v_{1i} + m_2 v_{2i} = (2\text{ kg})(+3\text{ m/s}) + (1\text{ kg})(0\text{ m/s}) = +6\text{ kg}\cdot\text{m/s}$$

2. **碰撞后共同速度：** 两车粘在一起后总质量为 $m_1 + m_2 = 2\text{ kg} + 1\text{ kg} = 3\text{ kg}$。由于忽略外部水平冲量，系统总动量守恒（$p_f = p_i = +6\text{ kg}\cdot\text{m/s}$）：

$$v_f = \frac{p_f}{m_1 + m_2} = \frac{+6\text{ kg}\cdot\text{m/s}}{3\text{ kg}} = +2\text{ m/s}$$

3. **最终结论：** 碰撞后的共同速度为 **$+2\text{ m/s}$（向右）**；系统碰撞前后的总动量均为 **$+6\text{ kg}\cdot\text{m/s}$（向右）**。

#### reflection
题目明确指定了正方向，作答时必须写出带有 $+$ 号的数值（$+2\text{ m/s}$ 和 $+6\text{ kg}\cdot\text{m/s}$），养成规范标注矢量方向符号的习惯。

---

### Learning record — 2026-11-11 — Lesson 2 Check Out 3: Internal spring forces and friction conditions

#### question
两辆最初静止的小车通过内部弹簧相互弹开。为什么每辆车的动量能够改变，而“两车＋弹簧”系统的总动量保持不变？如果地面存在明显摩擦，还需要检查什么？

#### respond
**解答过程：**
1. **单车动量改变而系统总动量不变的原因：** 根据牛顿第三定律，压缩的弹簧在弹开时对两辆小车施加大小相等、方向相反的相互作用力。对于单辆小车而言，弹簧推力是外力，因此两辆车分别获得大小相等、方向相反的动量（每辆车的动量都从 $0$ 变为非零）。但对于**“两车＋弹簧”**整个系统而言，弹簧对两车的弹力属于系统内部的**内力（internal forces）**，彼此冲量等大反向、相互抵消，系统受到的净外部水平冲量为零，因此系统总动量保持不变（始终为 $0$）。
2. **地面存在明显摩擦时需要检查的条件：** 地面摩擦力来自系统外部，属于跨越系统边界的**外力（external force）**。此时必须检查**在弹簧弹开的作用时间内，系统受到的净外部水平冲量（地面摩擦力的合力冲量）是否大到不可忽略**——如果两车受到的摩擦力不相等（例如两车质量不同导致滑动摩擦力大小不同），净外部水平冲量不为零，系统总动量就**不再守恒**。

#### reflection
不能把“动量守恒”当成无条件成立的口诀，必须先划清系统边界，再检查研究时间段内净外部冲量是否可以忽略。

---

### Learning record — 2026-11-11 — Lesson 3: Impulse definition and stopping objects

#### question
8 kg 的球以 2 m/s 滚过来撞到枕头停下，停下它需要的冲量不就是 8×2 = 16 N·s 吗？为什么非要写成 -16 N·s 而不是 +16 N·s？

#### respond
**初始思路：** 我最初直接算了球的初始动量 $8 \times 2 = 16$，就直接把 $+16\text{ N}\cdot\text{s}$ 当作了停止冲量，漏掉了方向变化。

**订正解答：** 根据冲量—动量定理，冲量等于物体**动量的变化量**（$J = \Delta p = p_f - p_i$），而不是初始动量本身。取球初始运动方向为正：
- 初始动量：$p_i = +16\text{ kg}\cdot\text{m/s}$
- 最终停止时动量：$p_f = 0$
- 停止冲量：$J = \Delta p = 0 - 16 = -16\text{ N}\cdot\text{s}$

同理，$50\text{ kg}$ 纸箱以 $4\text{ m/s}$ 滑动遇到粗糙地面停下，所需的停止冲量为 $J = 0 - 200 = -200\text{ N}\cdot\text{s}$。负号说明使物体减速停止的冲量方向与它原来的运动方向相反。

#### reflection
“初始动量”和“动量变化量”是这节课最容易混淆的地方。以后遇到物体停下或反弹的题目，一定要老老实实写出 $p_f - p_i$，绝对不能直接拿 $p_i$ 当答案。

---

### Learning record — 2026-11-12 — Lesson 3 Check Out 1: Impulse and force–time graphs

#### question
同一方向的 20 N 净力作用 0.10 s，与 5 N 净力作用 0.40 s，产生的冲量是否相同？力—时间图中的什么量能解释结果？

#### respond
**解答过程：**
1. **冲量比较：** **相同**。两次作用的冲量计算如下：
   - 第一次：$J_1 = F_1 \Delta t_1 = (20\text{ N})(0.10\text{ s}) = 2.0\text{ N}\cdot\text{s}$
   - 第二次：$J_2 = F_2 \Delta t_2 = (5\text{ N})(0.40\text{ s}) = 2.0\text{ N}\cdot\text{s}$
   两者大小均为 $2.0\text{ N}\cdot\text{s}$，且方向均与净力方向一致。
2. **图像解释：** **力—时间图像（$F\text{–}t$ graph）图线下方与时间轴围成的有符号面积**代表冲量。虽然两次作用力的大小与持续时间不同（一个高而窄，一个矮而宽），但它们在 $F\text{–}t$ 图像下围成的矩形面积完全相等，因此产生的净冲量与动量变化相同。

#### reflection
把公式 $J = F\Delta t$ 转化为 $F\text{–}t$ 图像下的面积后，不仅能解释恒力情况，也为后续分析变力碰撞奠定了直观基础。

---

### Learning record — 2026-11-12 — Lesson 3 Check Out 2: Stopping force and signed momentum change

#### question
一个质量为 0.20 kg 的小球以 10 m/s 向右运动，在 0.05 s 内停止。取向右为正，求动量变化、冲量和平均净力，并注明方向和单位。

#### respond
**初始思路：** 我第一遍算出了三个正确的数值大小（$2$、$2$、$40$），但全部写成了正数，漏掉了方向符号。

**订正解答：** 取**向右为正方向**，小球初速度 $v_i = +10\text{ m/s}$，末速度 $v_f = 0$：
1. **动量变化（$\Delta p$）：**

$$\Delta p = p_f - p_i = (0.20\text{ kg})(0\text{ m/s}) - (0.20\text{ kg})(+10\text{ m/s}) = -2.0\text{ kg}\cdot\text{m/s}$$

方向**向左**（与小球初始运动方向相反）。
2. **冲量（$J$）：** 根据冲量—动量定理 $J = \Delta p$：

$$J = -2.0\text{ N}\cdot\text{s}$$

方向**向左**。
3. **平均净力（$F_{\text{avg}}$）：**

$$F_{\text{avg}} = \frac{J}{\Delta t} = \frac{-2.0\text{ N}\cdot\text{s}}{0.05\text{ s}} = -40\text{ N}$$

方向**向左**。

#### reflection
矢量计算中符号就是方向。遇到明确规定了正方向的题目，必须把负号完整保留在 $\Delta p$、$J$ 和 $F_{\text{avg}}$ 的结果中，并文字说明其物理方向（向左）。

---

### Learning record — 2026-11-12 — Lesson 3 Check Out 3: Increasing stopping time

#### question
同一个球以相同速度被接住，且两次均不反弹。硬接时用 0.02 s 停止，手随球后移时用 0.10 s 停止。比较两次冲量和平均净力，并解释为什么减小作用力不意味着冲量减小。

#### respond
**初始思路：** 我一开始误以为接触时间变长、平均力变小，是因为球受到的总冲量变小了。

**订正解答：**
1. **两次冲量比较：** **两次冲量完全相同**。因为两次接的是同一个球（质量 $m$ 相同），以相同初速度 $v_i$ 飞来，最终都停在手中（$v_f = 0$），所以两次接球过程中球的**动量变化量 $\Delta p = m(v_f - v_i)$ 完全相同**。根据冲量—动量定理 $J = \Delta p$，两次所需净冲量的大小和方向均一致。
2. **两次平均净力比较：** 第二次手随球后移的停止时间（$0.10\text{ s}$）是硬接（$0.02\text{ s}$）的 **$5$ 倍**。根据 $F_{\text{avg}} = \frac{\Delta p}{\Delta t}$，在 $\Delta p$ 相同的情况下，平均净力与作用时间成反比，因此第二次受到的平均净力大小仅为第一次的**五分之一（$20\%$）**。
3. **物理解释：** 冲量由物体的动量变化量决定，而不单独由作用力决定。延长停止时间并不是让动量变化减少，而是让**相同的动量变化分散在更长的时间内完成**，从而在总冲量不变的前提下显著减小平均冲击力。

#### reflection
这彻底帮我区分了两类问题：“平均力不变时，延长时间增大冲量”与“动量变化不变时，延长时间减小平均力”。

---

### Learning record — 2026-11-12 — Lesson 4 Engineering Activity: Initial safety-cushion prototype failure

#### question
安全缓冲工程实验里，我用两层全密闭充气气泡膜叠在硬纸板上（总厚度 10 cm，满足 $\le 12\text{ cm}$ 约束），接住从 1.5 m 高度自由落下的 0.50 kg 测试负载（触垫速度约 5.42 m/s，初始动量 2.71 kg·m/s）。为什么测出来的峰值冲击力还是高达 340 N，而且负载一撞就反弹滚出了缓冲垫边界？

#### respond
**测试现象与原因诊断：**
1. **密闭气囊刚度过高导致停止时间 $\Delta t$ 过短：** 全密闭气泡膜内部空气无法排出，负载撞击瞬间内部气压骤升，缓冲垫仅下陷约 $3.5\text{ cm}$ 就触底，整个减速时间只有 $\Delta t \approx 0.015\text{ s}$。在 $\Delta p$ 较大的情况下，$\Delta t$ 过短直接导致平均和峰值冲击力飙升至 $340\text{ N}$。
2. **高弹性反弹使总动量变化 $|\Delta p|$ 进一步增大：** 密闭气泡膜像弹簧一样将负载向上弹起（假设反弹速度大小为 $v_f > 0$，则动量变化量 $|\Delta p| = m(v_i + v_f) > mv_i$），不仅增大了负载承受的总冲量，还导致负载侧翻滚出边界。

#### reflection
第一轮实验失败让我明白：缓冲垫不是越“鼓”越好，密封气囊没有排气阻尼会变成高弹性弹簧，既缩短了 $\Delta t$ 又因反弹增大了 $|\Delta p|$。

---

### Learning record — 2026-11-13 — Lesson 4 Engineering Activity: Design iteration & re-testing data

#### question
把初版缓冲垫改成“底层手风琴折纸溃缩支架（4 cm）＋中层开孔海绵（4 cm）＋顶层扎了 4 个 2 mm 排气孔的塑料气囊（3.5 cm，总厚度 11.5 cm）”之后，第二轮 1.5 m 跌落测试的峰值冲击力和停止时间具体改善了多少？为什么扎排气孔这么有效？

#### respond
**改进结构测试结果与物理机制分析：**
在密封塑料袋侧边扎出 $4$ 个 $2\text{ mm}$ 小孔后，负载撞击瞬间空气受控排出，形成持续的排气阻尼并让三层结构逐级压缩（有效压缩行程从 $3.5\text{ cm}$ 提升至 $9.2\text{ cm}$），同时纸板褶皱发生不可逆溃缩吸收动能，彻底消除了弹性反弹。

| 测试指标 | Prototype 1（初版密闭气泡膜） | Prototype 2（改进梯度排气结构） | 物理机制说明 |
| --- | --- | --- | --- |
| 总厚度（约束 $\le 12\text{ cm}$） | $10.0\text{ cm}$ | $11.5\text{ cm}$ | 充分利用 $12\text{ cm}$ 厚度上限，留出更大有效减速行程 |
| 有效压缩行程 | $\approx 3.5\text{ cm}$ | $\approx 9.2\text{ cm}$ | 分层逐步溃缩，避免瞬间触底 |
| 碰撞停止时间 $\Delta t$ | $\approx 0.015\text{ s}$ | $\approx 0.048\text{ s}$ | 停止时间延长为原来的 $3.2$ 倍 |
| 反弹情况 | 明显反弹并滑出边界 | **无反弹**，稳稳停在中心 | 溃缩与排气耗散能量，使末动量 $p_f = 0$（减小 $|\Delta p|$） |
| 峰值冲击力 $F_{\text{peak}}$ | $340\text{ N}$（超标） | **$105\text{ N}$（安全通过）** | $\Delta p$ 减小且 $\Delta t$ 延长，峰值冲击力降低约 $69\%$ |

#### reflection
这次完整的“原型测试 $\rightarrow$ 失败归因 $\rightarrow$ 结构迭代 $\rightarrow$ 量化验证”让我真正把 $J = F_{\mathrm{avg}}\Delta t = \Delta p$ 用到了工程设计中：好的安全缓冲结构既要延长 $\Delta t$ 来降低 $F_{\mathrm{avg}}$，又要通过可控排气/溃缩防止反弹，避免 $|\Delta p|$ 翻倍。

---

### Learning record — 2026-11-13 — Practice check: Quantitative safety-cushion comparison

#### question
两种安全结构都要让乘客的动量从 3000 kg·m/s 降到 0，结构 A 的碰撞缓冲时间为 0.10 s，结构 B 的碰撞缓冲时间为 1.00 s，怎么计算平均碰撞力并说明 B 为什么更安全？

#### respond
**解答过程：** 两种结构都使同一位乘客从相同的初始动量减速至静止（无反弹），因此乘客的动量变化量完全相同：

$$\Delta p = 0 - 3000\text{ kg}\cdot\text{m/s} = -3000\text{ N}\cdot\text{s}$$

即两种情况下乘客受到的总冲量大小均为 $3000\text{ N}\cdot\text{s}$。但由于缓冲时间不同，平均碰撞力的大小差异显著：
- **结构 A：** $F_{\mathrm{avg}} = \frac{3000\text{ N}\cdot\text{s}}{0.10\text{ s}} = 30{,}000\text{ N}$
- **结构 B：** $F_{\mathrm{avg}} = \frac{3000\text{ N}\cdot\text{s}}{1.00\text{ s}} = 3{,}000\text{ N}$

结构 B 的平均碰撞力仅为结构 A 的十分之一，因此对乘客更安全。安全气囊、缓冲泡沫和可变形吸能车身的设计原理并不是消除动量变化，而是在更长的接触时间内完成相同的动量变化（$J = F_{\mathrm{avg}}\Delta t = \Delta p$），从而大幅降低人体承受的平均冲击力。

#### reflection
把刚做完的缓冲垫实验数据和公式计算对照来看，工程设计的逻辑就非常严密了：答题时必须同时点明“动量变化 $\Delta p$ 相同”和“碰撞时间 $\Delta t$ 延长”。

---

### Learning record — 2026-11-13 — Khan Academy Unit 2 test review

#### question
为什么汽车安全气囊设计成在碰撞瞬间迅速充气、并在人体压上去时通过排气孔放气，而不是做成一个充得死硬的密封气球？

#### respond
**解答过程：** 这正是我在 Unit 2 单元测试第一轮中曾判断失误的考点，结合 Lesson 4 缓冲实验可以给出完整解释：
1. **不能消除动量变化：** 无论气囊软硬，乘客从高速减速到静止的总动量变化 $\Delta p = 0 - mv_i$ 是固定的；
2. **延长接触时间并防止反弹：** 气囊在人体接触时通过排气孔受控放气，让身体有更长的缓冲行程和更长的停止时间 $\Delta t$，根据 $F_{\mathrm{avg}} = \frac{\Delta p}{\Delta t}$，平均冲击力大幅下降；同时排气耗散能量避免了密封气球造成的二次弹性反弹（否则会增大 $|\Delta p|$ 并导致颈部二次受伤）。

在重新梳理该题后，我从头重做了整份 Khan Academy Unit 2 test，最终取得 **10 out of 10 correct（100%）** 的成绩。

#### reflection
通过完整重测而不是仅修改单道错题，我确认了自己对整个单元知识点的综合掌握情况。接下来我会继续保持“标明受力物体、划定系统边界、设定动量正方向”这三个解题习惯。

## Concepts to revisit

- 画 force diagram 时先标出受力物体，再配对第三定律作用力与反作用力。
- 在计算与作答中，将 momentum、impulse 和 force–time graph area 都作为带正负号的矢量处理。
- 解释安全气囊或缓冲结构时，完整写出 $\Delta p$ 相同（且无反弹）、$\Delta t$ 增大、平均作用力减小这三个要素。
- 持续通过独立练习巩固各子技能，保持单元知识的长期熟练度。

## Mistakes and corrections

| Date | Topic | Mistake | Correction |
| --- | --- | --- | --- |
| 2026-11-09 | Force pairs | 曾将作用力与反作用力误认为作用在同一物体上的平衡力。 | 先检查两个力分别作用在哪个物体上；第三定律力对必须属于两个不同物体。 |
| 2026-11-10 | Momentum vector | 比较质量与速率相同的反向运动物体时，误以为动量相同。 | 动量是矢量，大小相同但方向相反时动量不同，且矢量和为零。 |
| 2026-11-11 | Inelastic collision | 忽略静止物体加入碰撞后的总质量，误把共同速度写成原运动物体的速度。 | 用整个系统的初始总动量除以碰撞后的总质量求共同速度。 |
| 2026-11-11 | Stopping impulse | 把初始动量直接当成停止冲量，忽略了方向变化。 | 使用 $J = \Delta p = p_f - p_i$，明确停止冲量与初始运动方向相反。 |
| 2026-11-12 | Catching a ball | 误以为接球时手往后收延长接触时间减小了总冲量。 | 动量变化 $\Delta p$ 固定时总冲量不变，延长时间减小的是平均冲击力 $F_{\mathrm{avg}}$。 |
| 2026-11-12 | Safety cushion prototype | 初版缓冲垫采用全密闭气囊，导致触底过硬（$\Delta t$ 短）且产生弹性反弹（$|\Delta p|$ 增大）。 | 改为“手风琴纸板溃缩＋海绵＋受控排气孔气囊”梯度结构，消除反弹并将峰值冲击力从 $340\text{ N}$ 降至 $105\text{ N}$。 |
| 2026-11-13 | Safety cushion test item | 第一轮单元测试中安全缓冲相关题目判断有误。 | 复习冲量与碰撞时间关系后完整重做 Unit test，最终取得 10/10 correct。 |
