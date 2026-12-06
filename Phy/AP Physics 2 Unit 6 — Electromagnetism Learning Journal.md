---
layout: default
title: AP Physics 2 Unit 6 — Electromagnetism Learning Journal
permalink: /physics/ap-physics-2-unit-6-electromagnetism-journal/
section: Physics
summary: Learning journal for voltage and current, magnetic fields, magnetic forces, electric motors, electromagnetic induction, and generators.
journal_type: unit_learning_journal
learning_platform: khan-academy
subject: Physics
unit: "AP Physics 2 Unit 6: Electromagnetism"
---

# AP Physics 2 Unit 6 — Electromagnetism Learning Journal

## Unit purpose

本单元系统学习电磁学（Electromagnetics），核心就一句话：“电生磁，磁生电”。主要研究电荷流动怎么产生磁场、载流导线在磁场里怎么受力（电动机原理），以及反过来，磁场的变化怎么“逼”出感应电流（发电机原理）。这个单元极其考验空间想象力，各种 Right-Hand Rule 和 Left-Hand Rule 满天飞，一不小心手就扭成了鸡爪。重点在于搞懂这几种“手势”对应的物理场景，并且熟练运用 Faraday's law 和 Lenz's law 解释电磁感应的“傲娇”本质（敌进我退，敌退我追）。

  

## Progress dashboard

|**Topic**|**Last updated**|**Next step**|
|---|---|---|
|**6.1 Voltage and current**|2026-12-06|搞清 $I=Q/t$ 和 $V=E/Q$ 的本质。下一步：结合欧姆定律 $V=IR$ 分析电路里各变量的动态变化。|
|**6.2 Magnetic field (straight wire)**|2026-12-06|直导线安培定则（右手拇指规则）。下一步：多画画俯视图和截面图（$\odot$ 和 $\otimes$），防脑残看错方向。|
|**6.3 Magnetic field (coils)**|2026-12-06|线圈的磁极判断。下一步：复习螺线管（Solenoid）内部磁场均匀的特点及公式。|
|**6.4 Force on a current in B-field**|2026-12-06|懂了 $F=BIL\sin\theta$。下一步：记住当导线和磁场平行时受力为零（大坑，必考）。|
|**6.5 Electric motors**|2026-12-06|明白了换向器的作用。下一步：推导线圈转到不同角度时力矩（Torque）大小的变化图。|
|**6.6 Electromagnetic induction**|2026-12-06|法拉第定律和楞次定律。下一步：做几道磁铁穿过金属环时加速度变化的受力分析综合题。|
|**6.7 Electric generators**|2026-12-06|AC 和 DC 发电机的区别。下一步：弄清楚电动机（左手）和发电机（右手）在同一题里混考时怎么应对。|

## Key knowledge and vocabulary

|**Concept or term**|**My current explanation**|**Example or connection**|
|---|---|---|
|**Current ($I$) & Voltage ($V$)**|电流 $I = Q/t$ 是电荷跑得多快；电压 $V = E/Q$ 是电池给每个电荷塞了多少能量。|20 C 的电荷 5 秒跑完，相当于 1 秒跑 4 C，也就是 4 A 的电流。|
|**Right-hand grip rule**|专门用来判“电生磁”。大拇指指电流方向，四指弯曲的方向就是磁场方向。|抓着一根导线，大拇指朝上，四指逆时针绕，说明磁场是逆时针的圆圈。|
|**Fleming's Left-Hand Rule**|专门管“磁生力”（电动机）。食指指磁场(B)，中指指电流(I)，大拇指就是受力方向(F)。|记住 FBI：Thumb(F), Index(B), Middle(I)。必须是左手！|
|**Fleming's Right-Hand Rule**|专门管“动生电”（发电机）。食指磁场(B)，大拇指运动方向(Motion)，中指就是感应电流(I)。|发电机用右手。一样是 FBI 的手势。|
|**Split-ring commutator**|直流电动机里的换向器。像个被劈成两半的铜环。|它的作用是在线圈转过垂直位置时，自动反转电流方向，确保线圈一直往一个方向转。|
|**Faraday's Law**|磁通量（穿过线圈的磁感线数量）变化越快，感应出来的电压（电动势 EMF）就越大。|磁铁插得越快，电表指针偏转越猛。|
|**Lenz's Law**|感应电流总要产生一个磁场，去“反抗”原来磁通量的变化。超级傲娇。|N 极插进线圈，线圈就激发出一个 N 极去顶它（同名相斥）。|

## Learning records

### Learning record — 2026-12-06 — 6.1 Voltage and current (Q1)

#### question

题干说有 20 C 的电荷在 5 秒内“呼啦啦”穿过了导线的某个截面，问平均电流是多少。这电流的定义式是啥来着？



#### respond


解答过程：

电流的定义就是单位时间内通过导线截面的电荷量。

公式：$I = \frac{Q}{t}$

把数代进去：$I = \frac{20\ \mathrm{C}}{5\ \mathrm{s}} = 4\ \mathrm{A}$。

所以平均电流是 $4\ \mathrm{A}$。

#### reflection


送分题，别把除法记成乘法就行。记住单位 1 安培 (A) = 1 库仑/秒 (C/s)。

  

### Learning record — 2026-12-06 — 6.1 Voltage and current (Q2)

#### question

电池给电路里的电荷塞了 18 J 的能量，跑过去的电荷量是 3 C。这电池两端的电压怎么求？能量和电压到底啥关系？



#### respond


解答过程：

电压（电势差）的本质，就是电池给每 1 库仑电荷提供的能量。

公式：$V = \frac{E}{Q}$ （能量除以电荷量）。

代数：$V = \frac{18\ \mathrm{J}}{3\ \mathrm{C}} = 6\ \mathrm{V}$。

所以电压是 $6\ \mathrm{V}$。

#### reflection


平时老说几伏几伏的电池，原来 1 伏特 (V) 就是 1 焦耳/库仑 (J/C)。这公式比欧姆定律更触及电压的灵魂。

  

### Learning record — 2026-12-06 — 6.1 Voltage and current (Q3)

#### question

假设电路里的电压稳得一批（保持不变），但导线里的电流突然变大了。从欧姆定律来看，电路里肯定是啥玩意儿出状况了？



#### respond


解答过程：

根据欧姆定律 $I = \frac{V}{R}$。

既然 $V$ 没变，$I$ 却变大了，那分母 $R$（电阻）肯定是变小了。

可能是这几种情况：换了根更粗或者更短的导线；或者电路里并联了新的用电器（并联总电阻变小）；也有可能是短路了。

#### reflection


分析动态电路一定要先找“不变量”。电源电压通常是不变的，电流变大一定是因为阻力（电阻）减小了。

  

### Learning record — 2026-12-06 — 6.2 Magnetic field (straight wire) (Q1)

#### question

纸面上画了根直导线，里面标了个 $\odot$（电流垂直纸面向外射出来）。用大拇指比划一下，它周围的磁场是顺时针还是逆时针啊？



#### respond


解答过程：

用右手握住导线（Right-hand grip rule）。

电流向外，所以大拇指直指着我自己的脸（出纸面）。

这时候看剩下的四指是怎么自然弯曲的：四指是逆时针绕着大拇指的。

所以磁场方向是逆时针（Counter-clockwise）的同心圆。

#### reflection


千万别用左手！每次做这种题，监考老师都会看到底下学生在疯狂对手指。$\odot$ 像箭头的尖儿（出来），$\otimes$ 像箭头的尾巴羽毛（进去）。

  

### Learning record — 2026-12-06 — 6.2 Magnetic field (straight wire) (Q2)

#### question

电流保持不变，如果我拿着高斯计，从距离导线 $r$ 的地方退到了 $3r$ 的地方。测出来的磁场强度会变成原来的几分之几？



#### respond


解答过程：

长直导线周围的磁场强度跟距离成反比（$B \propto \frac{1}{r}$）。

距离变成了原来的 3 倍（$r \rightarrow 3r$），那么磁场就会衰减到原来的 $\frac{1}{3}$。

#### reflection


这个跟点电荷的电场或重力场不一样！点电荷是跟距离的平方成反比（$1/r^2$），长直导线只是跟距离的一次方成反比（$1/r$），这个巨容易记混。

  

### Learning record — 2026-12-06 — 6.2 Magnetic field (straight wire) (Q3)

#### question

一根竖着的导线，常规电流（conventional current）笔直朝下走。它东边（East side）的磁场往哪个方向指？空间感有点崩塌了。

#### respond


解答过程：

用右手！大拇指顺着电流方向笔直朝下指。

现在想象导线是一根柱子，你的四指在这个柱子周围绕圈。

在导线的东侧（也就是你的右侧），你的四指是往纸面里面戳进去的。

所以东侧的磁场方向是**垂直纸面向里（Into the page）**。

（如果是西侧，四指就是从纸面里钻出来的，向外）。

#### reflection


遇到这种东南西北加上下里外的 3D 题，直接把卷子当成一个平面：上北下南右东左西。大拇指朝下，手掌在右边（东）一抓，手指必定是戳破卷子的方向。

  

### Learning record — 2026-12-06 — 6.3 Magnetic field (coils) (Q1)

#### question

我盯着一个线圈的一端看，里面的电流是逆时针（Counter-clockwise）转的。那这一端对着我的是 N 极还是 S 极啊？



#### respond


解答过程：

有个超级好记的字母画图法：

把字母 N 的两个端点加上箭头，刚好是一个逆时针的圆；把字母 S 的两个端点加上箭头，刚好是顺时针的圆。

既然电流是逆时针，那这一端就是 **North pole（北极）**。

#### reflection


这个画字母的技巧绝了，比用右手去盘线圈还快。逆时针=N，顺时针=S。

  

### Learning record — 2026-12-06 — 6.3 Magnetic field (coils) (Q2)

#### question

如果线圈的大小圈数都不动，我把通进去的电流直接拉满到原来的两倍。它产生的磁场会咋样？



#### respond


解答过程：

线圈产生的磁场强度（$B$）与电流（$I$）成正比（公式 $B \propto I$）。

电流增大为两倍，产生的磁场强度也会跟着**变成原来的两倍**。

#### reflection


电磁铁的威力就靠两个东西：一个是绕的圈数多不多，另一个就是通的电流大不大。成正比，很直观。

  

### Learning record — 2026-12-06 — 6.3 Magnetic field (coils) (Q3)

#### question

要是我手欠，把线圈接在电池上的正负极反过来（电流方向反转）。线圈两端的磁极会发生啥变化？



#### respond


解答过程：

电流反转了，磁场方向必定完全反转。

原本是 N 极的那一端会变成 S 极，原本是 S 极的那一端会变成 N 极。整个电磁铁的磁极掉了个个儿。

#### reflection


这也是电磁铁比永久磁铁牛逼的地方，永久磁铁极性改不了，电磁铁只要把电线拔了反着插一下，极性立马对调。

  

### Learning record — 2026-12-06 — 6.4 Force on a current in B-field (Q1)

#### question

一段通电导线扔在磁场里，它里面的电流方向正好和磁场方向平行（顺着或者逆着都行）。它受到的磁力有多大？为啥？



#### respond


初始思路： $F = BIL$，只要有电流和磁场就有力。

订正解答：

受力为 **0**。

因为完整的公式是 $F = BIL\sin\theta$，这里的 $\theta$ 是电流方向和磁场方向的夹角。

当它们平行时，夹角是 $0^\circ$（或 $180^\circ$），$\sin(0) = 0$。导线完全不受力！



#### reflection


大坑，巨坑！千万别以为导线进了磁场就一定受力。必须得有垂直的切线分量。平行就是零，做题前先瞪大眼睛看角度。

  

### Learning record — 2026-12-06 — 6.4 Force on a current in B-field (Q2)

#### question

导线里的电流向右跑，磁场方向垂直纸面向里（全是叉叉 $\otimes$）。用左手定则怎么比划？导线往哪边受力？



#### respond


解答过程：

磁场生力，用**左手定则（Fleming's Left-Hand Rule）**。

  

- 食指（B）：指向磁场方向，也就是戳进纸面。
    
- 中指（I）：指向电流方向，也就是向右。 这时候看大拇指（F）：大拇指自然是指向**正上方（UP）**。 所以导线受力方向是向上。

#### reflection
 左手定则 FBI：食指 B（Field），中指 I（Current），大拇指 F（Force/Motion）。手腕子差点扭断，但这个方向绝对错不了。
    

### Learning record — 2026-12-06 — 6.4 Force on a current in B-field (Q3)

#### question

保持导线和磁场垂直（这就好办了），然后把电流加到原来的三倍。导线受到的磁力会变大几倍？



#### respond


解答过程：

垂直的情况下 $\sin(90^\circ) = 1$，直接套公式 $F = BIL$。$B$ 和 $L$ 没变，$I$ 变成了 3 倍。

那么算出来的受力 $F$ 也会变成原来的 **3 倍**。

#### reflection


纯正比关系。想让马儿跑（受力大），就得多喂草（通大电流）。

  

### Learning record — 2026-12-06 — 6.5 Electric motors (Q1)

#### question

电动机（Motor）的线圈通电后，放在磁场里为啥自己就会转起来？左右两边的力是怎么配合的？



#### respond


解答过程：

线圈是个矩形框，电流从一边进去，从另一边出来，所以左右两侧的电流方向刚好是**相反**的。

根据左手定则，处在同一个磁场里，电流相反，两边受到的磁力方向也就相反（比如左边受力向上，右边受力向下）。

这两个方向相反的力不在同一条直线上，就形成了一个**力矩（Torque）**，直接把线圈像方向盘一样拧得转了起来。

#### reflection


电动机的灵魂就在于这个“方向相反的受力产生的旋转扭矩”。如果两边受力同向，线圈就直接飞出去了，转不起来。

  

### Learning record — 2026-12-06 — 6.5 Electric motors (Q2)

#### question

电动机工作时，能量是怎么转化的？这里头的电流和外部的磁场各自充当了什么角色？



#### respond


解答过程：

  

- 能量转化：把**电能（Electrical energy）**转化成了**机械能/动能（Mechanical energy）**。
    
- 角色：电流（I）是提供跑动的电荷，外部磁场（B）是提供一个环境。当运动的电荷处在磁场中时，磁场就会对它们施加洛伦兹力的宏观表现（安培力 $F=BIL$），从而推着线圈动。

#### reflection
 电风扇、吹风机、电动车，里面全是用这套“电生磁、磁生力”的魔法在干活。
    

### Learning record — 2026-12-06 — 6.5 Electric motors (Q3)

#### question

直流电动机上那个切成两半的铜环（Split-ring commutator）到底是干啥用的？如果把它焊死，不让电流反向，线圈会怎样？



#### respond


解答过程：

  

- 作用：它是用来**自动反转线圈里的电流方向**的。每当线圈转过垂直位置（半圈）时，换向器正好跟电刷交换接触点，把流进线圈的电流掉个头。
    
- 如果不反向：线圈转过半圈后，受力方向也会跟着转过去，导致它受到一个反向的力矩，线圈就会在原地**来回摆动（Oscillate）**，或者直接卡在垂直位置停下，根本没法持续转圈。

#### reflection
 换向器简直是天才发明。它骗过了线圈，让线圈在转过半圈后，左侧的边永远受力向上，右侧的边永远受力向下，这样就能一直朝一个方向快乐地转下去了。
    

### Learning record — 2026-12-06 — 6.6 Electromagnetic induction (Q1)

#### question

磁铁静静地放在线圈旁边时，电压表一动不动；但只要我用力把磁铁往线圈里一捅，立马就有电流了。这到底咋回事？



#### respond


解答过程：

这是**法拉第电磁感应定律（Faraday's Law of Induction）**。

产生感应电动势（和电流）的根本原因，不是因为那里“有”磁场，而是因为穿过线圈的**磁通量（Magnetic flux）在发生变化**。

静止时，磁通量虽然有，但是个恒定值，变化率（$\Delta \Phi/\Delta t$）是 0，所以没电流。

往里推的时候，穿过线圈的磁感线越来越多，磁通量发生改变，这就会诱发（感应）出电动势，从而产生持续的电流。

#### reflection


关键词是“变化（Change）”。电磁感应只认“变化”。你放个再强的磁铁在旁边，只要不动，线圈理都不理你。

  

### Learning record — 2026-12-06 — 6.6 Electromagnetic induction (Q2)

#### question

还是把磁铁插进线圈，方向完全一样，但我这次插得特别快（暴力出奇迹）。感应出来的电动势会有啥变化？



#### respond


解答过程：

感应电动势（EMF）的大小正比于**磁通量变化的速率**（Rate of change of magnetic flux）。

插得越快，意味着在更短的时间（$\Delta t$ 变小）内完成了同样的磁通量变化（$\Delta \Phi$）。

所以变化率变大，感应出来的电动势（电压）就会**显著变大**，电流表指针偏转更猛。

#### reflection


手速决定电压。发电机转得越快，发出来的电越高，就是这个道理。

  

### Learning record — 2026-12-06 — 6.6 Electromagnetic induction (Q3)

#### question

按楞次定律（Lenz's law），如果我拿个磁铁的 N 极硬往线圈里怼，线圈靠近磁铁的那一端会变成什么极？它在反抗啥？



#### respond


解答过程：

楞次定律的核心就是“傲娇”（阻碍变化）。

当你把 N 极靠近线圈时，线圈内部向右的磁通量在增加。线圈为了阻碍（Oppose）这个磁通量的增加，就会产生一个反向的感应电流。

这个感应电流会在靠近磁铁的那一端激发出一股 **N 极**的磁场。

N 极对 N 极，产生排斥力，试图把你的磁铁推回去。

#### reflection


楞次定律口诀：“来拒去留”。你靠近我，我就排斥你（N怼N）；你离开我，我就吸引你（变S极拉住你）。线圈就是个纯纯的杠精。

  

### Learning record — 2026-12-06 — 6.7 Electric generators (Q1)

#### question

发电机（Generator）一转就开始呼呼来电。它这是把啥能量转化成啥能量了？跟电动机是不是反过来了？



#### respond


解答过程：

完全是电动机的反过程！

发电机是靠外部力量（比如水力、风力、人力手摇）强行转动处在磁场中的线圈，通过切割磁感线产生感应电流。

所以它是把**机械能（Mechanical energy）**转化成了**电能（Electrical energy）**。

#### reflection


电动机：通电 $\rightarrow$ 转动（电变动）。发电机：转动 $\rightarrow$ 发电（动变电）。硬件结构长得一模一样，就看是插电还是拿手摇。

  

### Learning record — 2026-12-06 — 6.7 Electric generators (Q2)

#### question

题里说导体往上运动，磁场从左指到右。要判感应电流方向，这回该用哪只手？电流往哪流？



#### respond


解答过程：

发电机，必须用**右手定则（Fleming's Right-Hand Rule）**！

  

- 拇指（Motion）：运动方向，指向上方。
    
- 食指（B-field）：磁场方向，指向右边。 这时候看中指（I，感应电流）：中指是指向我自己的（也就是穿过纸面向外）。 所以感应电流的方向是**垂直纸面向外（Out of the page, 符号 $\odot$）**。

#### reflection
 口诀防混淆：Motor (M) 左手 (Left hand)？不，发电机有个 r 在 Generator， 右手也有个 r (Right)。记住发电机用右手！
    

### Learning record — 2026-12-06 — 6.7 Electric generators (Q3)

#### question

交流发电机（AC）和直流发电机（DC）出来的电流有啥不一样？直流发电机是怎么把电流方向给硬掰过来的？



#### respond


解答过程：

- 区别：AC 产生的电流方向是周期性来回变的（正弦波）；DC 输出的电流方向虽然大小脉动，但方向永远一致（比如一直为正）。
    
- 怎么改变的：DC 发电机用到了和直流电动机里一样的神器——**换向器（Split-ring commutator）**。线圈里感应出来的其实一直都是交流电，但每转半圈，换向器就自动把输出端子的正负极交换一下，使得在外部电路里，电流始终只能朝一个方向流（整流作用）。

#### reflection
 AC 发电机用的是两个完整的滑环（Slip rings），不改变接线；DC 发电机用的是劈成两半的换向器（Split-ring）。换向器就是个物理上的“绝对值”函数，把负的电流强行翻转成正的。
    

## Concepts to revisit

- **左手与右手的究极混淆**：大题里经常前一问是电动机受力（左手），后一问因为惯性断电继续转变成发电机（右手）。手忙脚乱容易切错模式，考前必须把两只手在空中多比划几次形成肌肉记忆。
    
- **Lenz's Law 的定量分析**：知道它是排斥或吸引，但遇到多重嵌套线圈，或者结合 $E = -N \frac{\Delta \Phi}{\Delta t}$ 计算 EMF 的正负号时，还是容易在代数符号上翻车，得找几道历年 FRQ 练练。
    

## Mistakes and corrections

|**Date**|**Topic**|**Mistake**|**Correction**|
|---|---|---|---|
|2026-12-06|Magnetic Force|看到导线放在磁场里，无脑直接套 $F=BIL$，算出一个数。|没看题干说导线和磁场是平行的。平行时 $\sin(0)=0$，受力直接就是 0，白算半天。以后先看夹角！|
|2026-12-06|Generators|遇到发电机求感应电流，顺手就举起左手开始比划。|发电机必须用右手（Fleming's Right-Hand Rule）！动生电用右手，电生力用左手。|
|2026-12-06|Induction|以为只要把强磁铁放在线圈里，线圈就会源源不断地产生电流。|没搞懂法拉第定律的本质。产生电流必须要磁通量发生“变化（Change）”，静止放着 EMF 就是 0。|
