---
layout: default
title: Physics Unit 5 — Energy Learning Journal
permalink: /physics/unit-5-energy-journal/
section: Physics
summary: Comprehensive learning record for kinetic and potential energy, work, power, conservation, dissipation, and the roller-coaster engineering design activity.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Physics
unit: "Unit 5: Energy"
---

# Physics Unit 5 — Energy Learning Journal

## Unit purpose

本单元系统学习动能（Kinetic Energy）、势能（Gravitational & Elastic Potential Energy）、功（Work）、功能定理（Work-Energy Theorem）、功率（Power）以及能量守恒与转化定律（Conservation of Energy），并将能量转化与摩擦耗散模型应用于过山车工程设计与测试活动（Roller-coaster engineering design activity）。学习的核心是建立“系统边界—能量形式—转移路径—守恒方程”的完整思维框架，并能够记录实际设计约束、测试失效原因与迭代优化结果。

## Progress dashboard

| Topic | Last updated | Next step |
| --- | --- | --- |
| Kinetic energy & Work-Energy theorem | 2026-11-13 | 坚持先写完整公式 $K = \frac{1}{2}mv^2$，区分速度变化与能量变化的平方关系，熟练运用 $W_{\text{net}} = \Delta K$。 |
| Gravitational & elastic potential energy | 2026-11-13 | 严格区分某一位置的势能数值与高度差引起的重力势能变化量 $\Delta U_g$。 |
| Work (positive, negative, zero) & Power | 2026-11-13 | 根据力与位移的夹角判断正功、负功与零功，区分做功总量（$\text{J}$）与能量转移速率（$\text{W}$）。 |
| Conservation of energy & thermal dissipation | 2026-11-13 | 列出初末态完整能量账本，说明摩擦只是将机械能转化为内能和声能，总能量依然守恒。 |
| Engineering activity: Roller coaster | 2026-11-13 | 已完成泡沫管过山车轨道的设计方案、约束分析、首轮测试脱轨诊断及结构改进验证。 |
| Khan Academy Unit 5 test | 2026-11-13 | 独立完成单元测试并取得 10/10（100%）的成绩，Unit mastery 达到 100%。 |

## Key knowledge and vocabulary

| Concept or term | My current explanation | Example or connection |
| --- | --- | --- |
| Kinetic energy | 物体由于运动而具有的标量能量，$K = \frac{1}{2}mv^2$。质量加倍动能加倍，速度加倍动能变为原来的 $4$ 倍。 | 过山车沿斜坡向下加速时，重力势能不断转化为动能。 |
| Gravitational potential energy | 物体与地球之间因相对位置而具有的能量，近地表可表示为 $U_g = mgh$。 | 过山车第一座坡顶越高，初始重力势能预算越大，理想情况下到达低处时可转化的速度越快。 |
| Elastic potential energy | 储存在发生弹性形变（压缩或拉伸）物体中的能量，$U_e = \frac{1}{2}kx^2$。 | 弹簧发射器、缓冲结构可以暂时储存弹性势能并再释放为动能。 |
| Work & Work–energy theorem | 力在位移方向上转移能量，$W = Fd\cos\theta$；合外力做总功等于动能变化量，$W_{\text{net}} = \Delta K$。 | 刹车阻力与位移反向做负功，使汽车动能减小至零。 |
| Power | 做功或转移能量的快慢速率，$P = \frac{W}{\Delta t}$（匀速运动时 $P = Fv$），单位为瓦特（$\text{W} = \text{J/s}$）。 | 完成相同功用时越短，平均功率越大。 |
| Conservation of energy | 孤立系统的总能量既不会凭空产生也不会凭空消失，只能在动能、势能、内能、声能等形式间转化。 | 轨道摩擦使过山车机械能减少，减少的部分转化为轨道、车轮和空气的内能，总能量守恒。 |
| Roller-coaster design constraints | 工程设计受初始高度（总能量预算）、摩擦损耗、圆环最低速度阈值（防止脱轨）及缓冲制动距离共同约束。 | 后续波峰与圆环顶点必须低于初始坡顶以留出摩擦能量裕度。 |

## Learning records

### Learning record — 2026-11-09 — Lesson 1: Kinetic energy formula and squared speed

#### question
算动能老是和前面的动量公式搞混：一个质量为 4 kg 的物体以 3 m/s 运动，动能是多少？如果速度翻倍变成 6 m/s，动能不也是变成原来的 2 倍吗？为什么答案说是 4 倍？

#### respond
**初始思路：** 我一开始把动量公式 $p = mv$ 套到了动能上，直接算成 $4 \times 3 = 12\text{ J}$，并且顺理成章地以为速度加倍、动能也加倍。

**订正解答：** 动能的完整公式包含系数 $\frac{1}{2}$ 和速度的平方：

$$K = \frac{1}{2}mv^2$$

- 当速度为 $3\text{ m/s}$ 时，动能为：$K_1 = \frac{1}{2}(4\text{ kg})(3\text{ m/s})^2 = 18\text{ J}$。
- 当速度翻倍为 $6\text{ m/s}$ 时，速度平方变为原来的 $2^2 = 4$ 倍，动能为：$K_2 = \frac{1}{2}(4\text{ kg})(6\text{ m/s})^2 = 72\text{ J}$。

因此，速度变为原来的 $2$ 倍时，动能变为原来的 $4$ 倍（$72\text{ J} \div 18\text{ J} = 4$）。此外，动能是标量（scalar），只有大小没有正负方向。

#### reflection
做能量题时一定要先在草稿纸上写出完整的 $K = \frac{1}{2}mv^2$，检查系数 $\frac{1}{2}$ 和速度的平方项，绝对不能和动量 $p = mv$ 混用。

---

### Learning record — 2026-11-09 — Lesson 1: Gravitational potential energy & reference height

#### question
一个 2 kg 的物体从高度 8 m 移动到高度 3 m，取 g = 9.8 m/s²，重力势能变化是多少？如果我把地面以下的地下室当成参考零点（h = 0），势能差会不会跟着变？

#### respond
**初始思路：** 我起初只算了末位置 $3\text{ m}$ 处的势能 $2 \times 9.8 \times 3 = 58.8\text{ J}$，误以为这就是势能变化量，而且觉得参考点一变、差值也会变。

**订正解答：** 计算重力势能变化量必须用“末态减初态”（$\Delta U_g = U_{gf} - U_{gi}$）：

$$\Delta U_g = mg(h_f - h_i) = (2\text{ kg})(9.8\text{ m/s}^2)(3\text{ m} - 8\text{ m}) = -98\text{ J}$$

负号表示物体的重力势能减少了 $98\text{ J}$。参考零点的选择会改变单个位置势能的绝对数值，但高度差 $(h_f - h_i)$ 始终是 $-5\text{ m}$，因此**重力势能的变化量 $\Delta U_g$ 完全不依赖参考零点的选择**。

#### reflection
这让我分清了“某一高度处的势能数值”和“两个高度之间的势能变化量”。在能量守恒计算中，真正起作用的是能量的变化量 $\Delta U_g$。

---

### Learning record — 2026-11-10 — Lesson 1: Elastic potential energy in springs

#### question
弹簧压缩或者拉伸的时候储存的弹性势能，和重力势能有什么区别？如果把一根弹簧压缩量加倍（比如从 2 cm 压到 4 cm），它储存的弹性势能也是加倍吗？

#### respond
**解答过程：** 重力势能与弹性势能都属于势能（储存的能量），但来源不同：重力势能源于物体在重力场中的高度位置，而弹性势能源于弹性体发生形变（压缩或拉伸）。弹簧的弹性势能公式为：

$$U_e = \frac{1}{2}kx^2$$

因为公式中形变量 $x$ 也是**平方项**，所以当压缩量 $x$ 变为原来的 $2$ 倍时，储存的弹性势能会变为原来的 $2^2 = 4$ 倍，而不是 $2$ 倍。

#### reflection
动能公式 $\frac{1}{2}mv^2$ 和弹性势能公式 $\frac{1}{2}kx^2$ 在数学结构上非常对称——速度 $v$ 和形变量 $x$ 都是平方关系，加倍都会让能量变成原来的 $4$ 倍。

---

### Learning record — 2026-11-10 — Lesson 2: Positive, negative, and zero work & Work-Energy theorem

#### question
提着重箱子在平地上匀速走 10 米、推一堵墙推不动、还有刹车时摩擦力对车，这三种情况分别做正功、负功还是不做功？一辆 1200 kg 的汽车以 15 m/s 行驶，在 30 m 内刹车停下，怎么用功能定理算平均制动力？

#### respond
**解答过程：**
1. **做功正负判断（$W = Fd\cos\theta$）：**
   - **推墙未动（零功）：** 位移 $d = 0$，做功 $W = 0$。
   - **提箱子平走（零功）：** 竖直拉力与水平位移夹角 $\theta = 90^\circ$，做功 $W = 0$。
   - **刹车摩擦力（负功）：** 摩擦力与位移反向（$\theta = 180^\circ$），做负功将动能耗散为内能。
2. **功能定理计算制动力：**

$$W_{\text{net}} = \Delta K = 0 - \frac{1}{2}(1200\text{ kg})(15\text{ m/s})^2 = -135{,}000\text{ J}$$

由 $W_{\text{net}} = -f_{\text{avg}} d$ 得平均制动力大小为：

$$f_{\text{avg}} = \frac{135{,}000\text{ J}}{30\text{ m}} = 4{,}500\text{ N}$$

#### reflection
用功能定理解决涉及“力、距离、速度变化”的题目，不需要先求加速度 $a$ 和时间 $t$，一步就能直接把能量变化和平均作用力联系起来。

---

### Learning record — 2026-11-11 — Lesson 2: Work vs. power

#### question
一台机器在 20 s 内把 600 J 的能量传递给负载，平均功率是多少？如果同样的 600 J 在 10 s 内完成，做功总量没变，功率会变吗？

#### respond
**初始思路：** 我起初容易把功率和功混为一谈，觉得既然都是传递了 $600\text{ J}$ 的能量，功率应该是一样的。

**订正解答：** 功（Work）衡量能量转移的**总量**（单位 $\text{J}$），而功率（Power）衡量能量转移的**速率**（单位 $\text{W} = \text{J/s}$），公式为 $P = \frac{W}{\Delta t}$：
- 用时 $20\text{ s}$ 完成时，平均功率为：$P_1 = \frac{600\text{ J}}{20\text{ s}} = 30\text{ W}$。
- 用时缩短为 $10\text{ s}$ 完成同样 $600\text{ J}$ 的功时，平均功率为：$P_2 = \frac{600\text{ J}}{10\text{ s}} = 60\text{ W}$。

因此，做功总量不变时，所需时间减半，平均功率加倍。

#### reflection
遇到求功率的题目，第一反应要去找时间变量 $\Delta t$，并检查最终单位是否写成了瓦特（$\text{W}$）而不是焦耳（$\text{J}$）。

---

### Learning record — 2026-11-11 — Lesson 3: Mechanical energy conservation & thermal dissipation

#### question
一个 2 kg 的小车从离地 5 m 高处由静止释放，忽略摩擦到最低点高度 h = 0 时动能是多少？但如果现实中有摩擦，一个 3 kg 木块从 4 m 高斜坡滑下到底端速度只有 6 m/s（取 g = 9.8 m/s²），少掉的能量是被摩擦力消灭了吗？

#### respond
**初始思路：** 看到最低点高度 $h = 0$ 时我曾误以为能量归零，解释摩擦时也曾笼统写成“能量被摩擦力消耗掉了”。

**订正解答：**
1. **无摩擦自由下落：** 能量并未消失，初始重力势能 $U_{gi} = mgh = (2)(9.8)(5) = 98\text{ J}$ 在最低点全部转化为动能 $K_f = 98\text{ J}$。
2. **有摩擦斜坡滑行：** 摩擦力并没有“消灭”能量，而是将部分机械能转化为木块、斜坡和空气的**内能（热能，Thermal Energy）与声能**，孤立系统总能量依然守恒：

$$\Delta E_{\text{thermal}} = E_i - E_f = mgh - \frac{1}{2}mv_f^2 = (3)(9.8)(4) - \frac{1}{2}(3)(6)^2 = 117.6\text{ J} - 54\text{ J} = 63.6\text{ J}$$

#### reflection
以后在问答题中解释摩擦影响时，不能只写“能量损失了”，要准确写出“机械能转化为内能（thermal energy）和声能，系统总能量依然守恒”。

---

### Learning record — 2026-11-12 — Lesson 4 Engineering Activity: Initial roller-coaster prototype derailment

#### question
搭泡沫管过山车轨道时（总长 3.6 m，0.020 kg 钢珠小车，起点高度上限 1.00 m），我把第一个竖直圆环的顶点设在 0.65 m 高——明明比 1.00 m 的起点低了 35 cm，为什么钢珠冲到圆环顶端约 0.58 m 处就减速脱轨掉下来了？

#### respond
**第一轮测试观察与物理归因：**
1. **圆环顶点不能速度为零（向心力阈值约束）：** 钢珠爬升到普通山丘顶点时速度可以接近零，但通过半径 $R$ 的**竖直圆环最高点**时，必须保持足够的切向速度（$v_{\text{top}} \ge \sqrt{gR}$）才能维持圆周运动而不脱离轨道。仅在无摩擦理想情况下，通过直径 $D_1 = 0.65\text{ m}$ 的圆环顶点就至少需要起点高度 $h_0 \ge 1.25 D_1 = 0.8125\text{ m}$（此时到达顶点还保留 $0.1625\text{ m}$ 高度对应的最小动能）。
2. **泡沫管滚动摩擦与弯道形变耗散：** 实际测试中，钢珠沿 U 型泡沫管滚动摩擦以及圆环底部急转弯处轨道晃动，消耗了超过 $25\%$ 的初始机械能（总能量预算仅 $0.196\text{ J}$），导致钢珠根本达不到临界速度，在顶部脱轨掉落。

#### reflection
第一轮试跑失败让我明白：工程设计不能只按“顶点高度低于起点”来算，必须为圆环顶点的最小动能需求和泡沫管摩擦损耗留出充足的能量裕度。

---

### Learning record — 2026-11-13 — Lesson 4 Engineering Activity: Track redesign, re-testing & performance comparison

#### question
把过山车轨道的竖直圆环直径从 0.65 m 缩小到 0.42 m、后续山丘从 0.55 m 降到 0.32 m，并用胶带固定支架、在末端 0.40 m 铺设薄海绵条之后，第二轮 5 次试跑的通过率和能量预算分配情况怎么样？

#### respond
**改进结构测试结果与前后对比：**
通过缩小圆环直径降低临界高度阈值、加固支架减少晃动摩擦损耗，并在末端利用海绵摩擦力做负功实现安全制动，第二轮连续 $5$ 次试跑全部成功。

| 测试项目 | Design 1（初版设计） | Design 2（改进设计） | 工程与物理机制解释 |
| --- | --- | --- | --- |
| 起点高度（总能量预算） | $1.00\text{ m}$（$0.196\text{ J}$） | $1.00\text{ m}$（$0.196\text{ J}$） | 严格遵守材料与高度上限约束 |
| 竖直圆环顶点高度 | $0.65\text{ m}$（过高达不到临界速度） | **$0.42\text{ m}$** | 留足动能余量（$K_{\text{top}} > \frac{1}{2}mgR$），稳固贴轨通过 |
| 第二山丘高度 | $0.55\text{ m}$（未到达） | **$0.32\text{ m}$** | 扣除前段摩擦损耗后仍有剩余机械能翻越 |
| 全程完成率（连续 5 次测试） | $0/5$（全部在圆环顶部掉落） | **$5/5$（$100\%$ 顺利完成并平稳制动）** | 能量预算分配合理，兼顾刺激度与安全性 |

#### reflection
这次完整的过山车设计与迭代过程把 Unit 5 的所有核心概念都用上了：初始高度定总能量预算、圆环与山丘高度递减留出摩擦热损耗裕度、末端海绵摩擦将剩余动能转化为内能安全制动。

---

### Learning record — 2026-11-13 — Practice check: Multi-stage roller coaster calculation

#### question
一辆 500 kg 的过山车从 40 m 高的坡顶静止滑下，经过最低点后又爬上一个 25 m 高的第二个坡顶（取 g = 9.8 m/s²）。如果忽略摩擦，最低点速度多大？如果滑到 25 m 坡顶时因轨道摩擦消耗了 20,000 J 机械能，它还能顺利翻过第二个坡顶吗？

#### respond
**解答过程：**
1. **忽略摩擦时的最低点最大速度：** 初始重力势能全部转化为动能：

$$mgh_1 = \frac{1}{2}mv_{\max}^2 \implies v_{\max} = \sqrt{2gh_1} = \sqrt{2 \times 9.8 \times 40} = \sqrt{784} = 28\text{ m/s}$$

2. **有摩擦时在 $25\text{ m}$ 坡顶的剩余动能：**

$$K_2 = mg(h_1 - h_2) - E_{\text{thermal}} = (500)(9.8)(40 - 25) - 20{,}000\text{ J} = 73{,}500\text{ J} - 20{,}000\text{ J} = 53{,}500\text{ J}$$

因为 $K_2 = 53{,}500\text{ J} > 0$，过山车在 $25\text{ m}$ 坡顶仍具有向前的速度（约 $14.6\text{ m/s}$），能够顺利翻过第二个坡顶。

#### reflection
把摩擦耗散项 $E_{\text{thermal}}$ 直接放进能量守恒账本里，就能定量判断实际过山车能否爬过后续的坡顶，这与我在泡沫管过山车实验中的调整逻辑完全一致。

---

### Learning record — 2026-11-13 — Khan Academy Unit 5 test review

#### question
两辆不同质量的过山车小车（一辆空载 300 kg，一辆满载 500 kg）从同一座 30 m 高的坡顶静止滑下，忽略摩擦和空气阻力时，哪一辆到达坡底的速度更快？如果轨道有相同的动摩擦因数，情况又会怎样？

#### respond
**解答过程：**
1. **忽略摩擦时：** 由机械能守恒 $mgh = \frac{1}{2}mv^2$，小车质量 $m$ 在方程两边完全约去，得到 $v = \sqrt{2gh}$。因此**两辆车到达坡底的速度完全相同**（均约为 $24.2\text{ m/s}$），重车并不会滑得更快。
2. **存在滑动摩擦时：** 摩擦力做负功 $W_f = -\mu_k mg\cos\theta \cdot d$，代入能量方程 $mgh - \mu_k mg\cos\theta \cdot d = \frac{1}{2}mv^2$，质量 $m$ 依然约去，理论滑行速度仍相同（实际大型过山车因空气阻力占总重力比例更小，重车往往略快）。

核对完这道高频易错概念题后，我独立完成了 Khan Academy Physics Unit 5 的单元测试，最终取得 **10/10 correct（100%）**，单元总掌握度（Unit mastery）达到 **100%**。

#### reflection
单元测试拿到满分证明我已经掌握了本单元的核心公式与能量转化规律。在接下来的物理学习中，我会继续保持“先界定系统与参考高度、再追踪能量流向、最后检查守恒方程”的解题习惯。

## Concepts to revisit

- 用具体数值对比速度变化与动能变化的平方关系（$K = \frac{1}{2}mv^2$），避免与动量公式混淆。
- 区分某一位置的势能数值与两个位置之间的重力势能变化量 $\Delta U_g = mg(h_f - h_i)$。
- 在实际系统分析中，准确写出机械能向内能（thermal energy）和声能的转移，保持总能量守恒的严谨表述。
- 在过山车等工程应用题中，同时结合初始能量预算、摩擦损耗、临界速度约束和乘客安全进行综合解释。

## Mistakes and corrections

| Date | Topic | Mistake | Correction |
| --- | --- | --- | --- |
| 2026-11-09 | Kinetic energy | 曾把动量公式 $p = mv$ 混用到动能计算中，误以为速度加倍动能也加倍。 | 使用 $K = \frac{1}{2}mv^2$，速度变为 $2$ 倍时，速度平方变为 $4$ 倍，动能变为原来的 $4$ 倍。 |
| 2026-11-09 | Potential energy change | 计算高度下降时的势能变化，误把末位置势能直接当成变化量，并认为改变参考零点会改变差值。 | 使用 $\Delta U_g = mg(h_f - h_i)$ 计算变化量；参考零点只改变绝对数值，不改变高度差与势能差。 |
| 2026-11-11 | Work vs. power | 曾忽略时间因素，把相同做功总量误认为相同功率。 | 功率是能量转移速率 $P = \frac{W}{\Delta t}$，完成相同功用时减半，平均功率加倍。 |
| 2026-11-11 | Mechanical energy | 看到物体落到参考零点 $h = 0$ 时，误以为能量随之归零消失。 | 势能降为零的同时等量转化为动能（忽略摩擦时 $K_f = U_{gi}$），能量并未消失。 |
| 2026-11-12 | Roller-coaster prototype | 初版过山车圆环直径过大（$0.65\text{ m}$），忽略了圆环顶点所需最小动能及泡沫摩擦损耗，导致全部脱轨。 | 将圆环直径降至 $0.42\text{ m}$、后续山丘降至 $0.32\text{ m}$ 并增设末端海绵制动，连续 $5/5$ 试跑成功。 |
