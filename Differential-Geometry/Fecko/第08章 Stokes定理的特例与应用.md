---
title: 第 08 章 Stokes 定理的特例与应用
aliases:
  - Stokes 定理的特例与应用
  - Particular cases and applications of Stokes' theorem
  - 散度定理与 Green 定理
tags:
  - 微分几何
  - Fecko
  - Stokes定理
  - 散度定理
  - Green定理
  - 微分形式
  - Hodge星号
chapter: 8
source: Fecko, Differential Geometry and Lie Groups for Physicists
created: 2026-11-15
---

# 第 08 章 Stokes 定理的特例与应用

> [!info] 本章位置
> **前置**：[[第07章 形式的积分]]（积分与边界）
> **后续**：[[第09章 庞加莱引理与上同调]]（闭/恰当形式的整体障碍）
> **相关**：[[第06章 形式的微分]]、[[第14章 哈密顿力学与辛流形]]、[[第15章 平行移动与线性联络]]

> [!abstract] 开宗明义
> 微积分里那四条定理——**Newton–Leibniz、Green、Gauss、经典 Stokes**——其实是**同一条定理的四个维度投影**：
> $$\int_{\partial M}\omega=\int_M d\omega$$
> 变的只有一件事：$\omega$ 是几次形式。
>
> 第 7 章把这条定理交到你手上，这一章教你**用它说话**。具体目标是建立一张**翻译表**：
>
> $$\text{向量微积分}\ \longleftrightarrow\ \text{形式语言}$$
>
> 表建好之后，你会看到一个有点"祛魅"的事实：**grad、curl、div 不是三个算子，而是同一个 $d$ 在三种次数上的三个长相**；而四条定理不是四条，是一条。物理里的 Maxwell 方程组、流体的连续性方程、图形学里的网格体积公式，全部是这张表上的某一行。

这一章在全书中是"回收站"：第 5 章的外代数、第 6 章的内乘与 Cartan 公式、第 7 章的 Stokes 定理，都在这里被兑现成具体公式。它同时是第 9 章（上同调）的入口——一旦你开始问"闭形式什么时候恰当"，Stokes 定理就变成了拓扑工具。

---

## 0. 先把"一条定理"看清楚

### 0.1 定理的准确陈述

> [!important] Stokes 定理（Fecko 7.6.7）
> 设 $M$ 是带边界的 $m$ 维**定向**流形，$\omega$ 是 $M$ 上紧支集的 $(m-1)$-形式，$\partial M$ 按"**外法线优先**"的约定定向，则
> $$\int_M d\omega=\int_{\partial M}\omega$$

三个技术条件各管一件事，值得逐条说清楚，因为后面每条"特例"都要靠它们：

| 条件 | 作用 | 违反了会怎样 |
| --- | --- | --- |
| $M$ 定向 | 积分有正负号 | 换定向两边同时变号，等式仍成立（所以定理其实不"需要"定向，是我们需要） |
| $\omega$ 是 $m-1$ 次 | 次数刚好差 1 | 次数不对，$d\omega$ 与 $\omega$ 不在同一个流形上积分 |
| 紧支集（或 $M$ 紧、或衰减够快） | 保证积分收敛、边界项不"漏" | 无穷远边界项不消失，等式多一项 |

> [!tip] 一句话理解三个条件
> $d$ 把次数升高 1，$\partial$ 把维数降低 1。**积分把"形式 + 区域"变成一个数，于是 $d$ 与 $\partial$ 在这个数上互为"逆"**。其余条件只是保证这两个动作都做得下去。

### 0.2 四个投影：只看一张表就够

<div style="width:100%;box-sizing:border-box;padding:18px 16px;background:#ffffff;color:#222;font-family:system-ui,'Microsoft YaHei',sans-serif;font-size:14px;line-height:1.6;">
  <div style="font-size:16px;font-weight:700;margin-bottom:4px;">四条定理 = 同一条定理的四个维度投影</div>
  <div style="font-size:12px;color:#777;margin-bottom:12px;">同一句话：∫<sub>∂M</sub> ω = ∫<sub>M</sub> dω，变的只有 ω 的次数</div>
  <div style="display:grid;grid-template-columns:66px 1.1fr 1.25fr 1.3fr;gap:6px;">
    <div style="background:#fafafa;border:1px solid #ddd;border-radius:6px;padding:6px 8px;font-weight:700;font-size:12px;text-align:center;">次数</div>
    <div style="background:#fafafa;border:1px solid #ddd;border-radius:6px;padding:6px 8px;font-weight:700;font-size:12px;">定理</div>
    <div style="background:#fafafa;border:1px solid #ddd;border-radius:6px;padding:6px 8px;font-weight:700;font-size:12px;">边界上的 ω</div>
    <div style="background:#fafafa;border:1px solid #ddd;border-radius:6px;padding:6px 8px;font-weight:700;font-size:12px;">内部的 dω</div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:6px;padding:6px 8px;text-align:center;font-weight:700;">0 → 1</div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:6px;padding:6px 8px;">Newton–Leibniz</div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:6px;padding:6px 8px;">f，在两点上取值</div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:6px;padding:6px 8px;">f′ dx</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;text-align:center;font-weight:700;">1 → 2</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;">Green（平面）</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;">f dx + g dy</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;">(∂<sub>x</sub>g − ∂<sub>y</sub>f) dx∧dy</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;text-align:center;font-weight:700;">1 → 2</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;">Stokes（空间）</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;">A · dr</div>
    <div style="background:#fff3e0;border:1px solid #f5a623;border-radius:6px;padding:6px 8px;">(curl A) · dS</div>
    <div style="background:#e8f2fc;border:1px solid #4a90d9;border-radius:6px;padding:6px 8px;text-align:center;font-weight:700;">2 → 3</div>
    <div style="background:#e8f2fc;border:1px solid #4a90d9;border-radius:6px;padding:6px 8px;">Gauss（散度）</div>
    <div style="background:#e8f2fc;border:1px solid #4a90d9;border-radius:6px;padding:6px 8px;">B · dS</div>
    <div style="background:#e8f2fc;border:1px solid #4a90d9;border-radius:6px;padding:6px 8px;">(div B) dV</div>
  </div>
  <div style="font-size:12px;color:#777;margin-top:10px;">Green 与经典 Stokes 都落在 1 → 2 这一层：Green 是平面里的特例，Stokes 是空间里的版本（曲面不必平）。</div>
</div>

> [!note] 图 8-1
> 四行表其实只有一个变量：$\omega$ 的次数。0 次给出两点之差，1 次给出环量，$m-1$ 次给出通量。所谓"四条定理"，是因为本科课程按"维数"而不是按"形式次数"来命名它们。

### 0.3 本章地图

<div style="width:100%;box-sizing:border-box;padding:18px 16px;background:#ffffff;color:#222;font-family:system-ui,'Microsoft YaHei',sans-serif;font-size:14px;line-height:1.6;">
  <div style="font-size:16px;font-weight:700;margin-bottom:4px;">本章路线：从最低维出发，一路把维度加上去</div>
  <div style="font-size:12px;color:#777;margin-bottom:12px;">每一站都只做一件事：把 ∫<sub>M</sub> dω = ∫<sub>∂M</sub> ω 具体化</div>
  <div style="display:flex;justify-content:center;margin-bottom:10px;">
    <span style="background:#e6f7e9;border:2px solid #3cb371;border-radius:8px;padding:8px 20px;font-weight:700;">∫<sub>∂M</sub> ω = ∫<sub>M</sub> dω</span>
  </div>
  <div style="display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-bottom:10px;">
    <span style="background:#fafafa;border:1px solid #3cb371;border-radius:6px;padding:6px 10px;font-size:13px;text-align:center;">§1　0 → 1<br/>Newton–Leibniz</span>
    <span style="background:#fafafa;border:1px solid #f5a623;border-radius:6px;padding:6px 10px;font-size:13px;text-align:center;">§2　1 → 2<br/>Green</span>
    <span style="background:#fafafa;border:1px solid #4a90d9;border-radius:6px;padding:6px 10px;font-size:13px;text-align:center;">§3　2 → 3<br/>Gauss</span>
    <span style="background:#fafafa;border:1px solid #f5a623;border-radius:6px;padding:6px 10px;font-size:13px;text-align:center;">§4　1 → 2<br/>Stokes</span>
  </div>
  <div style="display:flex;gap:8px;flex-wrap:wrap;justify-content:center;">
    <span style="background:#f2f2f2;border:1px solid #bbb;border-radius:6px;padding:6px 10px;font-size:13px;">§5　定向：符号从哪来</span>
    <span style="background:#f2f2f2;border:1px solid #bbb;border-radius:6px;padding:6px 10px;font-size:13px;">§6　翻译表 + δ + Green 恒等式</span>
    <span style="background:#f2f2f2;border:1px solid #bbb;border-radius:6px;padding:6px 10px;font-size:13px;">§7　电磁 / 流体 / 网格 / 复分析</span>
    <span style="background:#f2f2f2;border:1px solid #bbb;border-radius:6px;padding:6px 10px;font-size:13px;">§8　收尾：速查、FAQ、练习</span>
  </div>
</div>

> [!note] 图 8-2
> 四个定理不是四座山，而是同一条山脊上的四个高度。学这一章的正确顺序不是"背四条定理"，而是"盯着一个换元公式，看 $\omega$ 的次数怎么把它变成不同的名字"。

### 0.4 为什么它们"必然"是同一条

有一个证明策略可以解释这个"必然性"，而且它对所有版本都通用：

1. **切**。把 $M$ 切成许多小方块（cube decomposition，第 7 章的"链"语言）。
2. **在每个小方块上用 1 维基本定理**。一个 $m$ 维小方块 $[0,h]^m$ 上，$\omega$ 只有一项是非零的（因为次数是 $m-1$，必有一个方向缺 $dx$），于是 $d\omega$ 在那一个方向上变成"对某个变量求导"，积分后变成"两端点值之差"。
3. **内部面两两抵消**。相邻两个小方块共享一个面，这个面在两边定向相反，于是两份贡献相消；只有最外层剩下的面活下来——那就是 $\partial M$。

> [!important] 这一节的"元定理"
> **所有"两个积分相等、积分区域差一维"的定理，证明骨架都是"切块 + 内部抵消"。** 你在电磁学里看到的立体角、在复分析里看到的留数定理、在图形学里看到的离散散度公式，都是这个骨架穿了不同的衣服。

明白了这一点，剩下的工作就是三件琐事：

- 把 $\omega$ 写成坐标式（决定你得到哪条定理）；
- 把 $d\omega$ 用 $\operatorname{grad},\operatorname{curl},\operatorname{div}$ 翻译出来（§6 的翻译表）；
- 把边界定向写对（§5 的符号）。

---

## 1. 最低的一维：Newton–Leibniz（Fecko 8.1.1）

### 1.1 0-形式的积分：把定义"凑"成定理

$0$ 维流形就是一个点（或有限个点）。$0$-形式就是函数。$0$ 维区域没有"体积"可分，最自然的积分定义只有一个：

$$
\int_P f:=f(P)
$$

> [!important] 关键定义
> 对 $0$-链 $\sum_i n_iP_i$（$n_i\in\mathbb{Z}$，$P_i$ 是点），令
> $$\int_{\sum_i n_iP_i}f:=\sum_i n_i f(P_i)$$
> 特别地 $\int_P 1=1$（点的"体积"规定为 1）。

这个定义看起来"什么都没做"，但它正是让整条定理链条能降到最低维的那块砖。Fecko 在脚注 111 里点破了这件事：**"0-形式积分的定义被扩展成使定理成立的样子"**——某种意义上这是同义反复，但这是数学里极常见、极有效的一招（Lebesgue 积分、分布理论都这么干）。

### 1.2 定理怎么"掉"出来

取 $M=[a,b]\subset\mathbb{R}$，定向取正方向，$\omega=f$ 是 $0$-形式，则 $d\omega=f'(x)dx$，而

$$
\partial[a,b]=\{b\}-\{a\}
$$

那个**减号就是定向**：$b$ 处是"出口"（外法线 $+1$），$a$ 处是"入口"（外法线 $-1$）。于是

$$
\int_{[a,b]}df=\int_a^b f'(x)dx,\qquad
\int_{\partial[a,b]}f=f(b)-f(a)
$$

Stokes 定理 $\int_M d\omega=\int_{\partial M}\omega$ 立刻给出

$$
\boxed{\ \int_a^b f'(x)\,dx=f(b)-f(a)\ }
$$

> [!tip] 记忆法
> 不要把它记成"基本定理是 Stokes 的特例"，反过来记：**Stokes 定理就是"基本定理在每一维上的版本"，而基本定理告诉你 $d$ 与 $\partial$ 是一对**。$\partial$ 在 0 维上给出的"$+/-$"符号，与 $\partial$ 在 $m$ 维上给出的"外法线朝向"是同一件事。

### 1.3 例 1：把数字代进去，确认符号

取 $f(x)=x^3-2x$，$[a,b]=[-1,2]$。

**第一步：算 $d\omega$ 一侧**

$$
f'(x)=3x^2-2,\qquad
\int_{-1}^{2}(3x^2-2)\,dx=\Big[x^3-2x\Big]_{-1}^{2}
$$

**第二步：算 $\partial M$ 一侧**

$$
f(2)=8-4=4,\qquad f(-1)=-1+2=1,\qquad f(2)-f(-1)=3
$$

**第三步：核对**

$$
\int_{[-1,2]}df=\Big[x^3-2x\Big]_{-1}^{2}=4-1=3=f(2)-f(-1)
$$

两边是同一个 $3$，符号也一致：上限取 $+$、下限取 $-$。这正是 $\partial[a,b]=\{b\}-\{a\}$ 里那个减号在起作用。

（方括号里的"上下限代入"就是"把 $d\omega$ 积出来、在边界上取值"，与 $f(b)-f(a)$ 是同一件事的两个写法。）

**第四步：向量版**

把 $df$ 用度规认回向量，$df=\langle\nabla f,\cdot\rangle$，于是同一条定理写成

$$
\int_C(\nabla f)\cdot dr=f(B)-f(A)\qquad(\text{Fecko 8.5.6(i)})
$$

这就是"保守力做功只与端点有关"。**它之所以成立，不是因为力场特殊，而是因为 $\omega=df$ 是[[第09章 庞加莱引理与上同调|恰当形式]]**——这句话在第 9 章会变成一个严格的判据。

> [!warning] 常见误解
> "$\int_a^b f'=f(b)-f(a)$ 太显然了，不算定理。" 它显然，是因为你已经在用"原函数"这个概念，而原函数的存在性本身来自 $d$ 与 $\partial$ 的对偶。真正的内容在**高维**：$m$ 维时 $\omega$ 不必是 $df$，$d\omega$ 也不必是"某个东西的导数"，但等式照样成立。

---

## 2. 平面：Green 定理（Fecko 8.1.4）

### 2.1 从 Stokes 推出来，只要两行

取 $M=D\subset\mathbb{R}^2$，$\omega=f\,dx+g\,dy$（$f,g$ 是函数），则

$$
d\omega=df\wedge dx+dg\wedge dy
=\Big(\frac{\partial f}{\partial x}dx+\frac{\partial f}{\partial y}dy\Big)\wedge dx
+\Big(\frac{\partial g}{\partial x}dx+\frac{\partial g}{\partial y}dy\Big)\wedge dy
$$

用 $dx\wedge dx=0$、$dy\wedge dy=0$、$dy\wedge dx=-dx\wedge dy$：

$$
d\omega=\frac{\partial f}{\partial y}\,dy\wedge dx+\frac{\partial g}{\partial x}\,dx\wedge dy
=\Big(\frac{\partial g}{\partial x}-\frac{\partial f}{\partial y}\Big)dx\wedge dy
$$

于是

$$
\boxed{\ \oint_{\partial D}\big(f\,dx+g\,dy\big)=\int_D\Big(\frac{\partial g}{\partial x}-\frac{\partial f}{\partial y}\Big)dx\wedge dy\ }
$$

其中 $\partial D$ 取**逆时针**方向（区域在行进方向左侧）。

> [!important] Green 定理的"内容"
> 左边是**沿边界的环量**，右边是**内部的"旋转密度"之和**。学过的版本常写成 $\oint(Pdx+Qdy)=\iint(Q_x-P_y)dA$，与上式逐字相同，只是把 $(f,g)$ 换成了 $(P,Q)$。
>
> 请注意：**这个式子里没有度规**。$dx\wedge dy$ 是面积形式，不是"$\sqrt{g}$ 乘面积"——平面标准坐标下两者恰好一致。这一点在曲面上会分道扬镳（见 §6.3）。

### 2.2 例 2：用 Green 定理算面积（三种算法互相对账）

**（a）面积公式的来历**

取 $f=0$、$g=x$：

$$
\oint_{\partial D}x\,dy=\int_D\Big(\frac{\partial x}{\partial x}-0\Big)dx\wedge dy=\int_D dx\wedge dy=\operatorname{Area}(D)
$$

所以

$$
\operatorname{Area}(D)=\oint_{\partial D}x\,dy
$$

**（b）半径为 $R$ 的圆，直接算**

$x=R\cos t,\ y=R\sin t,\ dy=R\cos t\,dt$：

$$
\oint x\,dy=\int_0^{2\pi}R\cos t\cdot R\cos t\,dt=R^2\int_0^{2\pi}\cos^2t\,dt=R^2\cdot\pi=\pi R^2\ \checkmark
$$

**（c）三角形 $(0,0)\to(1,0)\to(1,1)\to(0,0)$，直接算**

- 边 1：$y=0$，$dy=0$，贡献 $0$；
- 边 2：$x=1$，$y:t\mapsto t$（$t:0\to1$），$\oint x\,dy=\int_0^1 1\,dt=1$；
- 边 3：从 $(1,1)$ 回 $(0,0)$，取 $x=1-t,\ y=1-t$，$dy=-dt$，贡献 $\int_0^1(1-t)(-dt)=-\tfrac12$。

合计 $1-\tfrac12=\tfrac12$，正是三角形面积 $\tfrac12\cdot1\cdot1$。$\checkmark$

**（d）另外两个常用变体**

取 $f=y,\ g=0$ 得 $\oint y\,dx=-\operatorname{Area}$；取平均得

$$
\operatorname{Area}(D)=\frac12\oint_{\partial D}\big(x\,dy-y\,dx\big)
$$

在圆上验证：$\tfrac12\int_0^{2\pi}(R^2\cos^2t+R^2\sin^2t)dt=\tfrac12\cdot2\pi R^2=\pi R^2$。$\checkmark$

> [!note] 为什么有三个面积公式？
> $dx\wedge dy$ 有很多"原函数"：$-y\,dx$、$x\,dy$、$\tfrac12(x\,dy-y\,dx)$。Stokes 定理允许你任选一个，**选哪个只影响计算的难易，不影响结果**。这解释了 Fecko 8.1.2 的那个"二重化"疑问：曲线下面积既能算 $\int_a^b f(x)dx$，也能算 $\iint_D dx\,dy$，原因是
> $$dx\wedge dy=d(-y\,dx)$$
> 沿边界积 $-y\,dx$ 时，底边（$y=0$）与两条竖边都贡献零，只剩曲线段 $\int_b^a(-f)dx=\int_a^b f\,dx$。**"同一个面积有两种算法"，根源就是"同一个 $d\omega$ 有不同的 $\omega$"。**

### 2.3 副产品：分部积分（Fecko 8.1.3）

设 $\alpha$ 是 $p$ 形式、$\beta$ 是 $q$ 形式，$p+q+1=n$。由 $d(\alpha\wedge\beta)=d\alpha\wedge\beta+(-1)^p\alpha\wedge d\beta$ 与 Stokes：

$$
\int_D d\alpha\wedge\beta=(-1)^{p+1}\int_D\alpha\wedge d\beta+\int_{\partial D}\alpha\wedge\beta
\qquad(\deg\alpha=p)
$$

一维时 $p=q=0$，$\alpha=f$、$\beta=g$，取 $D=[a,b]$：

$$
\int_a^b f'g\,dx=-\int_a^b fg'\,dx+\big[fg\big]_a^b
$$

这就是分部积分。**它也是 Stokes 定理的一条投影**——只是这条投影太常用，大家忘了它的出身。

---

## 3. 散度与 Gauss 定理（Fecko 8.2）

### 3.1 散度的定义：一个"没有坐标"的定义

设 $(M,g,o)$ 是定向黎曼流形，$\omega_g$ 是度规体积形式（$n$ 形式）。$n$ 形式空间是一维的（局部只有一个基 $\omega_g$），所以任何 $n$ 形式都是"某个函数 × $\omega_g$"。特别地

$$
L_V\omega_g=(\text{某个函数})\times\omega_g
$$

> [!important] 定义（Fecko 8.2.1）
> $$\boxed{\ L_V\omega_g=:(\operatorname{div}V)\,\omega_g\ }$$

这个定义只用到了流、度规和定向，**没有用坐标，也没有用"通量"**。它说的是：**散度 = 流把体积形式拉歪的比例**。

由 Cartan 公式 $L_V=d\,i_V+i_Vd$，而 $d\omega_g=0$（最高次形式的[[第06章 形式的微分|外微分]]为零），立刻得到

$$
L_V\omega_g=d(i_V\omega_g)
$$

再由 $i_V\omega_g=\ast_g\tilde V$（$\tilde V=\flat_gV$，把向量降成 1-形式再取 Hodge 星号，得到 $n-1$ 形式）：

$$
\boxed{\ \operatorname{div}V=\ast_g^{-1}d\ast_g\tilde V=\operatorname{sgn}(g)\,\ast_g d\ast_g\tilde V\ }
$$

坐标下（右手系）：

$$
\operatorname{div}V=\frac{1}{\sqrt{|g|}}\big(\sqrt{|g|}\,V^k\big)_{,k}
$$

> [!tip] 这三个式子各回答一个问题
> - $L_V\omega_g=(\operatorname{div}V)\omega_g$：**散度是什么**（几何定义）；
> - $d(i_V\omega_g)$：**散度怎么进 Stokes**（散度定理的来源）；
> - $\frac{1}{\sqrt{|g|}}(\sqrt{|g|}V^k)_{,k}$：**散度怎么算**（计算式）。

### 3.2 散度的两张脸

**脸一：体积的相对变化率（Fecko 8.2.2）**

设 $\phi_t$ 是 $V$ 的流，$D(t)=\phi_t(D)$。由 $\phi_t^\ast\omega_g=\big(1+tL_V+\tfrac{t^2}{2}L_V^2+\cdots\big)\omega_g$：

$$
\operatorname{vol}D(\varepsilon)=\operatorname{vol}D+\varepsilon\int_D(\operatorname{div}V)\omega_g+\cdots
=\operatorname{vol}D\Big(1+\varepsilon\langle\operatorname{div}V\rangle_D\Big)+\cdots
$$

所以

$$
\langle\operatorname{div}V\rangle_D=\left.\frac{d}{dt}\right|_{t=0}\frac{\operatorname{vol}D(t)}{\operatorname{vol}D}
$$

即：**区域 $D$ 上散度的平均值 = 该区域体积的相对膨胀率**。取 $D$ 缩到一点，就得到"点 $x$ 处散度 = 该点邻域体积的相对膨胀率"。

**脸二：边界通量密度（Fecko 8.2.9）**

$$
\langle\operatorname{div}V\rangle_D=\frac{\displaystyle\oint_{\partial D}V\cdot dS}{\operatorname{vol}D}
=\frac{\text{流出 }\partial D\text{ 的通量}}{\text{体积}}
$$

两张脸通过 Gauss 定理相等，而 Gauss 定理就是 Stokes 定理。**所以"散度=膨胀率"与"散度=通量密度"的等价性，本质上是 Stokes 定理。**

### 3.3 Gauss 定理：两种写法，一种永远能用

**写法 A（永远能用，Fecko 8.2.7）**

取 $\alpha=i_V\omega_g=V^id\Sigma_i$（$n-1$ 形式），则 $d\alpha=(\operatorname{div}V)\omega_g$，Stokes 给出

$$
\boxed{\ \int_D(\operatorname{div}V)\,\omega_g=\int_{\partial D}V^i\,d\Sigma_i\ }
$$

这里 $d\Sigma_i:=\frac{1}{(n-1)!}\sqrt{|g|}\,\varepsilon_{i\,j\cdots k}dx^j\wedge\cdots\wedge dx^k$（三维时就是 $dS_i=\tfrac12\varepsilon_{ijk}dx^j\wedge dx^k$）。

**写法 B（需要单位外法线存在，Fecko 8.2.8）**

若 $\partial D$ 上处处有单位外法线 $n$（$g(n,n)=1$），且边界上的诱导度规 $\hat g$ 非退化，则

$$
\boxed{\ \int_D(\operatorname{div}V)\,\omega_g=\oint_{\partial D}(V\cdot n)\,\omega_{\hat g}\equiv\oint_{\partial D}V\cdot dS\ }
$$

推导的关键一步是取正交标架 $e_1=n,e_2,\dots,e_n\parallel\partial D$，则

$$
\omega_g=\tilde n\wedge e^2\wedge\cdots\wedge e^n,\qquad
\omega_{\hat g}=(e^2\wedge\cdots\wedge e^n)\big|_{\partial D}
$$

于是 $i_V\omega_g=(n\cdot V)e^2\wedge\cdots\wedge e^n-\tilde n\wedge i_V(e^2\wedge\cdots\wedge e^n)$，限制到 $\partial D$ 时第二项含 $\tilde n|_{\partial D}=0$，只剩

$$
(i_V\omega_g)\big|_{\partial D}=(n\cdot V)\,\omega_{\hat g}
$$

> [!warning] 写法 B 会失效的情形
> 伪黎曼情形下，边界上可能出现"类光方向"（长度为零的向量），此时没有单位法线，$\hat g$ 退化——Fecko 的脚注举了二维 Minkowski 平面里三角形边 $CA$ 的例子。**正定的情形永远安全；混合号差要小心。**
>
> 实用结论：**写论文/写代码时用写法 A（$V^id\Sigma_i$）最保险**，它不需要除法（不需要 $|n|$），也不怕退化。

**"俗人写法"对照表（Fecko 8.2 末尾）**

| 高雅写法 | 俗人写法 |
| --- | --- |
| $\omega_g$ | $d\Omega\equiv\sqrt{|g|}\,d^nx$ |
| $\omega_{\hat g}$ | $dS$ |
| $d\Sigma_i$ | $dS_i$ |

于是 Gauss 定理平常的样子：

$$
\int_D(\operatorname{div}V)\,d\Omega=\int_D(\operatorname{div}V)\sqrt{|g|}\,d^nx=\oint_{\partial D}(V\cdot n)\,dS=\oint_{\partial D}V\cdot dS
$$

> [!warning] 记号陷阱
> 这里的 $d\Omega$、$dS$、$dS_i$ 里的 "$d$" **不是外微分**，只是"infinitesimal"的传统写法。$d\Omega$ 不是任何东西的 $d$，$dS_i$ 也不是。**看到这种 $d$，先问一句"它是不是外微分"，能省掉一半困惑。**

### 3.4 例 3：$F=(x^2,xy,z)$ 的散度与单位立方体通量（两边各算一次）

这是本章第一个"两边各算一次"的完整对账。（补充）

**第一步：算散度**

Cartesian 坐标 $g=I$，$\sqrt{|g|}=1$：

$$
\operatorname{div}F=\partial_x(x^2)+\partial_y(xy)+\partial_z(z)=2x+x+1=3x+1
$$

**第二步：体积分**

单位立方体 $D=[0,1]^3$：

$$
\int_D(3x+1)\,dV=\int_0^1\!\!\int_0^1\!\!\int_0^1(3x+1)\,dx\,dy\,dz
=\int_0^1(3x+1)dx=\frac32+1=\frac52
$$

**第三步：逐面算通量**（六个面，外法线一律朝外）

| 面 | 外法线 $n$ | $F\cdot n$ 在该面上 | 面积 | 贡献 |
| --- | --- | --- | --- | --- |
| $x=1$ | $(1,0,0)$ | $x^2=1$ | 1 | $1$ |
| $x=0$ | $(-1,0,0)$ | $-x^2=0$ | 1 | $0$ |
| $y=1$ | $(0,1,0)$ | $xy=x$，$\int_0^1x\,dx=\tfrac12$ | 1 | $\tfrac12$ |
| $y=0$ | $(0,-1,0)$ | $-xy=0$ | 1 | $0$ |
| $z=1$ | $(0,0,1)$ | $z=1$ | 1 | $1$ |
| $z=0$ | $(0,0,-1)$ | $-z=0$ | 1 | $0$ |

合计

$$
\Phi=1+0+\tfrac12+0+1+0=\frac52\ \checkmark
$$

**第四步：用形式语言再走一遍（这才是本章的正题）**

$$
\omega:=\ast\flat F=x^2\,dy\wedge dz+xy\,dz\wedge dx+z\,dx\wedge dy
$$

（这是通量 2-形式，$F\cdot dS$ 的形式版。）取外微分：

$$
d\omega=\big(\partial_x(x^2)+\partial_y(xy)+\partial_z(z)\big)dx\wedge dy\wedge dz=(3x+1)\,dV
$$

于是

$$
\int_D d\omega=\int_D(3x+1)dV=\frac52=\int_{\partial D}\omega\ \checkmark
$$

> [!important] 这一步的意义
> Gauss 定理不是"另一个定理"，而是 **Stokes 定理作用在 $(n-1)$ 形式 $\omega=\ast\flat F$ 上**。散度之所以出现，是因为 $d\ast\flat$ 这个组合恰好等于"散度乘体积形式"。

**第五步：用 $d\Sigma_i$ 写法核对（不用单位法线）**

$\int_{\partial D}V^id\Sigma_i$ 中，$V^1=x^2$，而 $d\Sigma_1=dy\wedge dz$ 在 $x=1$ 面上积分为 $+1$（定向正确），在 $x=0$ 面上积分为 $-1$；$x^2$ 在这两个面上分别取值 $1$ 和 $0$，所以

$$
\int V^1d\Sigma_1=1\cdot1-0\cdot1=1
$$

同理 $V^2$ 给 $\tfrac12$，$V^3$ 给 $1$。合计 $\tfrac52$。$\checkmark$ **注意：这里从头到尾没有出现 $|n|$，也没有出现归一化——定向信息全在 $d\Sigma_i$ 里。**

### 3.5 例 4：球面通量，$F=r$ 与 $F=r/|r|^3$ 的对比（补充）

**（a）$F=r=(x,y,z)$**

$\operatorname{div}F=1+1+1=3$，故

$$
\oint_{S_R}F\cdot dS=\int_{B_R}3\,dV=3\cdot\frac{4\pi R^3}{3}=4\pi R^3
$$

直接算：球面上 $n=r/R$，$F\cdot n=R$，

$$
\oint_{S_R}R\,dS=R\cdot4\pi R^2=4\pi R^3\ \checkmark
$$

通量随 $R^3$ 长大——因为"源"均匀铺满整个球。

**（b）$F=r/|r|^3=\dfrac{(x,y,z)}{(x^2+y^2+z^2)^{3/2}}$**

先算散度（$r\neq0$）。用球坐标公式，$V^r=1/r^2$，其余分量为零：

$$
\operatorname{div}F=\frac{1}{r^2}\frac{\partial}{\partial r}\Big(r^2\cdot\frac{1}{r^2}\Big)=\frac{1}{r^2}\frac{\partial}{\partial r}(1)=0
$$

直接验算 Cartesian 更有说服力：$\partial_xx/r^3=(r^3-3x^2r)/r^6$，三项相加得 $(3r^3-3r^2\cdot r)/r^6=0$。

**散度处处为零，但通量不为零。** 球面上 $F\cdot n=(1/r^2)$：

$$
\oint_{S_R}F\cdot dS=\frac{1}{R^2}\cdot4\pi R^2=4\pi
$$

**与 $R$ 无关！**

> [!important] 为什么"散度为零"与"通量不为零"不矛盾
> 因为 $F$ 在原点**不光滑**（发散），而 Gauss 定理要求被积对象在 $D$ 内处处光滑。对不含原点的区域，Gauss 定理完全成立，且通量为零；对含原点的球，定理的前提失效，必须"挖洞"处理：
> $$\int_{B_R\setminus B_\varepsilon}(\operatorname{div}F)\,\omega_g=\oint_{S_R}F\cdot dS-\oint_{S_\varepsilon}F\cdot dS=4\pi-4\pi=0\ \checkmark$$
> （内球面的外法线指向原点，所以出现减号——这就是 §5 的定向规则在起作用。）
>
> 于是"含原点的球"上的通量恒为 $4\pi$，可以形式地写成 $\int_{B_R}(\operatorname{div}F)\,dV=4\pi$，即 $\operatorname{div}(r/r^3)=4\pi\delta^3(r)$。**这就是点电荷、点质量、点涡的几何来源**，也是第 16 章 Green 函数与第 9 章上同调（$r/r^3$ 的通量形式是"闭而不恰当"的原型）的伏笔。

> [!note] 几何视角：$\ast F$ 就是立体角形式
> 在球坐标下 $\ast\flat F=\sin\vartheta\,d\vartheta\wedge d\varphi=-d(\cos\vartheta)\wedge d\varphi$，这正是立体角元 $d\Omega$。它只依赖"方向"，所以在任何以原点为中心的球面上积分都得 $4\pi$。**"$4\pi$"不是算出来的，是"整个方向空间的总面积"。**

### 3.6 不可压缩：$\operatorname{div}V=0$ 的三重等价

由 §3.1 与 §3.2 立刻得到（Fecko 8.2.3）：

$$
\operatorname{div}V=0
\iff L_V\omega_g=0
\iff \phi_t\text{ 保持所有区域体积}
\iff \oint_{\partial D}V\cdot dS=0\ (\forall D)
$$

流体力学里，$V$ 是速度场时这就是**不可压缩条件**。注意连续方程 $\partial_t\rho+\operatorname{div}(\rho V)=0$ 中若 $\rho$ 为常数，立刻退化为 $\operatorname{div}V=0$。

> [!example] 两个 30 秒的检验
> - $V=(y,0,0)$（剪切流）：$\operatorname{div}V=0$，保体积——它把方块剪成平行四边形，面积不变。✓
> - $V=(x,0,0)$（拉伸流）：$\operatorname{div}V=1$，体积按 $e^{t}$ 膨胀。✓

---

## 4. 经典 Stokes 定理（Fecko 8.5.4–8.5.6）

### 4.1 从 1-形式推出来

取 $\omega=A\cdot dr=A_i\,dx^i$（1-形式），$S$ 是 $\mathbb{E}^3$ 中的二维曲面：

$$
d\omega=\partial_jA_i\,dx^j\wedge dx^i
=\frac12\big(\partial_jA_i-\partial_iA_j\big)dx^j\wedge dx^i
$$

而 $\operatorname{curl}$ 的分量是 $(\operatorname{curl}A)^i=\varepsilon^{ijk}\partial_jA_k$，两者通过 Hodge 星号对应（§6.2 会给精确的算子表达式）：

$$
\ast\,d(A\cdot dr)=(\operatorname{curl}A)\cdot dS
$$

于是

$$
\boxed{\ \oint_{\partial S}A\cdot dr=\int_S(\operatorname{curl}A)\cdot dS\ }
$$

### 4.2 例 5：$A=(-y,x,0)$ 的环量与旋度

**第一步：算旋度（坐标公式）**

$$
(\operatorname{curl}A)_x=\partial_yA_z-\partial_zA_y=0-0=0
$$

$$
(\operatorname{curl}A)_y=\partial_zA_x-\partial_xA_z=0-0=0
$$

$$
(\operatorname{curl}A)_z=\partial_xA_y-\partial_yA_x=1-(-1)=2
$$

所以 $\operatorname{curl}A=(0,0,2)$，是一个常向量场。

**第二步：圆盘上的通量**

半径 $R$、位于 $z=0$ 平面的圆盘，$dS=(0,0,dx\,dy)$，故

$$
\int_S(\operatorname{curl}A)\cdot dS=\int_S 2\,dx\,dy=2\pi R^2
$$

**第三步：直接算边界环量**

$C$：$x=R\cos t,\ y=R\sin t$，$dr=(-R\sin t,R\cos t,0)dt$，$A=(-R\sin t,R\cos t,0)$：

$$
A\cdot dr=R^2\sin^2t+R^2\cos^2t=R^2
$$

$$
\oint_CA\cdot dr=\int_0^{2\pi}R^2\,dt=2\pi R^2\ \checkmark
$$

**第四步：用形式语言核对**

$$
\flat A=-y\,dx+x\,dy
$$

$$
d(\flat A)=-dy\wedge dx+dx\wedge dy=2\,dx\wedge dy
$$

$$
\ast(2\,dx\wedge dy)=2\,dz,\qquad \sharp(2\,dz)=2\,\partial_z
$$

而 $\ast d\flat A$ 正是"$(\operatorname{curl}A)\cdot dS$"这个 2-形式，$\sharp$ 把它认回向量 $(0,0,2)$。$\checkmark$

> [!tip] 环量密度 = 旋度
> 对任意小面元 $S$，由 Stokes 定理与积分中值定理：
> $$(\operatorname{curl}A)\cdot n=\lim_{\operatorname{Area}S\to0}\frac{1}{\operatorname{Area}S}\oint_{\partial S}A\cdot dr$$
> 这就是"旋度是单位面积的环量"。**它不是定义，是 Stokes 定理的推论**（在 Fecko 的体系里，旋度的定义是 $\operatorname{curl}=\sharp\ast d\flat$，而这条极限公式是被推出的）。

**第五步：换一个曲面，答案不变**

取同一圆周 $C$ 张成的上半球面 $S'$（而非平面圆盘）。由于 $\operatorname{curl}A=(0,0,2)$ 是常向量场，

$$
\int_{S'}(\operatorname{curl}A)\cdot dS'=2\int_{S'}dz\wedge(\cdots)=2\cdot(\text{投影面积})=2\pi R^2
$$

投影面积仍是 $\pi R^2$。**这是 Stokes 定理"只依赖边界"的直观版本**：只要两个曲面共享边界且定向一致，通量相同。（严格说法：$\operatorname{curl}A$ 无散，故通过两者的通量相等——而这又用了一次 Gauss。）

---

## 5. 定向：符号到底从哪来

### 5.1 外法线优先原则

$\partial M$ 的定向**不是**随便规定的，而是由 $M$ 的定向通过一条规则导出：

> [!important] 定向规则
> 取 $\partial M$ 上的**外法线** $n$（指向 $M$ 之外），要求
> $$\omega_g=\tilde n\wedge\omega_{\hat g}$$
> 等价说法：**"外法线在前"**。二维时它退化为"沿边界走，区域在左手边"（逆时针）。

这条规则有三个直接后果：

1. 三维区域的外表面，法线一律朝外；
2. 区域若带**内腔**（如球壳），内表面的"外法线"指向**腔体内部**（因为那里才是 $M$ 的外面）；
3. 把定向反过来，等式两边同时变号，**所以"符号错"永远不会让你得到矛盾的等式，只会让你得到错误的具体数值**——这正是它危险的地方。

### 5.2 例 6：一个"边界定向搞反"的反例（补充）

取 $D=$ 上半单位球（$x^2+y^2+z^2\le1,\ z\ge0$），$\partial D=$ 上半球面 $\cup$ 平面圆盘。取

$$
F=(0,0,1)
$$

**第一步：散度一侧**

$$
\operatorname{div}F=0\implies\int_D(\operatorname{div}F)\,dV=0
$$

**第二步：正确的外法线**

上半球面：$n=(x,y,z)$ 是单位外法线（指向球外），$F\cdot n=z=\cos\vartheta$：

$$
\int_{\text{上半球}}z\,dS=\int_0^{2\pi}\!\!\int_0^{\pi/2}\cos\vartheta\sin\vartheta\,d\vartheta\,d\varphi
=2\pi\cdot\frac12=\pi
$$

平面圆盘（$z=0$）：$D$ 在它**上方**，所以 $D$ 的外法线是 $n=(0,0,-1)$，$F\cdot n=-1$：

$$
\int_{\text{圆盘}}(-1)\,dS=-\pi
$$

合计 $\pi-\pi=0$。$\checkmark$ 与散度积分一致。

**第三步：把圆盘法线搞反（错误做法）**

若"想当然"地取圆盘法线为 $+e_z$（因为它"朝上"，看起来更自然），则贡献变成 $+\pi$，总通量 $2\pi\ne0$。**为了迁就这个错误结果，你就得编造一个"$D$ 里有源"的结论——物理图像全错。**

**第四步：二维对照**

同一件事在平面上更容易看清。取单位圆盘，

$$
\oint_{\text{逆时针}}x\,dy=+\pi,\qquad
\oint_{\text{顺时针}}x\,dy=-\pi
$$

而 $\int_D dx\wedge dy=+\pi$。**符号唯一的来源是"走圈的方向"，而方向由"区域在左手边"这条规则定。**

> [!warning] 三条实用口诀
> 1. **法线永远离开区域**，哪怕区域是个壳、是个管、是个带洞的板；
> 2. 有内腔时，**内表面的法线指向腔**，所以内表面积分前要加负号；
> 3. 算完检查量纲与符号：**通量 > 0 意味着"净流出"**，如果你算出一个"净流入"却声称区域内有正源，那一定是定向错了。

---

## 6. 翻译表：向量微积分 $\leftrightarrow$ 形式语言

这一节是本章的核心产出。Fecko 8.5 的全部内容可以压缩成两张表。

### 6.1 对象表：谁能被翻译

前提：三维、有度规 $g$、有定向 $o$。此时 $\sharp,\flat,\ast$ 三个同构可用，于是

$$
\mathfrak{X}(\mathbb{E}^3)\ \underset{\sharp}{\overset{\flat}{\rightleftarrows}}\ \Omega^1(\mathbb{E}^3)
\ \underset{\ast^{-1}}{\overset{\ast}{\rightleftarrows}}\ \Omega^2(\mathbb{E}^3),
\qquad
\Omega^0(\mathbb{E}^3)\ \underset{\ast^{-1}}{\overset{\ast}{\rightleftarrows}}\ \Omega^3(\mathbb{E}^3)
$$

**只有三维才行**：一般情况下 $p$ 形式与向量场无法一一对应（中间次数的形式"没有向量长相"）；三维恰好没有"中间次数"（次数只有 0,1,2,3，而 1 与 2 互补、0 与 3 互补）。

| 向量微积分对象 | 形式 | 次数 | 基 |
| --- | --- | --- | --- |
| 标量场 $f$ | $f$ | 0 | $1$ |
| 向量场 $A$ | $A\cdot dr=A_i\,dx^i=\flat A$ | 1 | $dx^i$ |
| 向量场 $B$ | $B\cdot dS=B_i\,dS_i=\ast\flat B$ | 2 | $dS_i=\tfrac12\varepsilon_{ijk}dx^j\wedge dx^k$ |
| 标量场 $h$ | $h\,dV$ | 3 | $dV=dx\wedge dy\wedge dz=\omega_g$ |

其中（Fecko 8.5.3）

$$
\ast f=f\,dV,\quad \ast(h\,dV)=h,\quad
\ast(B\cdot dS)=B\cdot dr,\quad \ast(A\cdot dr)=A\cdot dS
$$

> [!important] "通量形式"与"环量形式"是一对 Hodge 对偶
> $\ast$ 在 $\Omega^1$ 与 $\Omega^2$ 之间来回切换。所以"$A\cdot dr$"与"$A\cdot dS$"是**同一个向量的两种打扮**：前者适合沿曲线积分（环量），后者适合沿曲面积分（通量）。记住这一点，Gauss 与 Stokes 的差别就只剩"你对谁取 $d$"。

### 6.2 算子表：grad、curl、div 都是 $d$

<div style="width:100%;box-sizing:border-box;padding:18px 16px;background:#ffffff;color:#222;font-family:system-ui,'Microsoft YaHei',sans-serif;font-size:14px;line-height:1.6;">
  <div style="font-size:16px;font-weight:700;margin-bottom:4px;">同一个 d，三种长相：grad / curl / div</div>
  <div style="font-size:12px;color:#777;margin-bottom:12px;">0、3 次对应标量，1、2 次对应向量——这件事只在三维成立</div>
  <div style="display:flex;align-items:center;justify-content:center;gap:6px;flex-wrap:wrap;">
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:8px;padding:8px 12px;text-align:center;font-weight:700;">f<br/><span style="font-size:12px;font-weight:400;color:#555;">0-形式 · 标量</span></div>
    <div style="display:flex;flex-direction:column;align-items:center;font-size:12px;color:#4a90d9;white-space:nowrap;"><span>—— d →</span><span style="color:#c77700;font-weight:700;">grad</span></div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:8px;padding:8px 12px;text-align:center;font-weight:700;">A · dr<br/><span style="font-size:12px;font-weight:400;color:#555;">1-形式 · 向量 A</span></div>
    <div style="display:flex;flex-direction:column;align-items:center;font-size:12px;color:#4a90d9;white-space:nowrap;"><span>—— d →</span><span style="color:#c77700;font-weight:700;">curl</span></div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:8px;padding:8px 12px;text-align:center;font-weight:700;">B · dS<br/><span style="font-size:12px;font-weight:400;color:#555;">2-形式 · 向量 B</span></div>
    <div style="display:flex;flex-direction:column;align-items:center;font-size:12px;color:#4a90d9;white-space:nowrap;"><span>—— d →</span><span style="color:#c77700;font-weight:700;">div</span></div>
    <div style="background:#e6f7e9;border:1px solid #3cb371;border-radius:8px;padding:8px 12px;text-align:center;font-weight:700;">h dV<br/><span style="font-size:12px;font-weight:400;color:#555;">3-形式 · 标量</span></div>
  </div>
  <div style="margin-top:12px;font-size:12px;color:#777;">三次 d，就是三个经典算子。把 d 的结果「认回」向量/标量，需要 ♭、♯ 与 ∗ 帮忙——但 d 本身永远是同一个。</div>
</div>

> [!note] 图 8-3
> 上排是形式，箭头是 $d$；下排的名字是从"翻译回去"之后才出现的。**如果一开始就用形式语言，世界上只有 $d$。**

写成公式（Fecko 8.5.4）：

$$
\boxed{\ \operatorname{grad}=\sharp\,d,\qquad
\operatorname{curl}=\sharp\ast d\,\flat,\qquad
\operatorname{div}=\ast\,d\ast\flat\equiv-\delta\flat\ }
$$

| 算子 | 形式表达 | 读法 |
| --- | --- | --- |
| $\operatorname{grad}f$ | $\sharp\,df$ | 求导（$d$），再用度规把余向量认成向量（$\sharp$） |
| $\operatorname{curl}A$ | $\sharp\ast d\flat A$ | 降指标（$\flat$）→ 求导（$d$）→ 转成 2-形式（$\ast$）→ 升指标（$\sharp$） |
| $\operatorname{div}A$ | $\ast d\ast\flat A$ | 降指标 → 转 2-形式 → 求导得 3-形式 → 用 $\ast$ 变成函数 |

坐标形式：

$$
\operatorname{grad}f=(g^{ij}f_{,j})\partial_i,\qquad
(\operatorname{curl}A)^i=\varepsilon^{ijk}(g_{kl}A^l)_{,j},\qquad
\operatorname{div}A=\frac{1}{\sqrt{|g|}}\big(\sqrt{|g|}A^i\big)_{,i}
$$

在 Cartesian 坐标下退化为熟悉的

$$
\nabla f=(\partial_xf,\partial_yf,\partial_zf),\quad
(\nabla\times A)_x=\partial_yA_z-\partial_zA_y,\quad
\nabla\cdot A=\partial_xA_x+\partial_yA_y+\partial_zA_z
$$

### 6.3 Hodge 星号到底在哪一步介入

这是初学者最容易含混的一点，说清楚只需一句话：

> [!important] 一句话
> **$d$ 不需要度规，$\sharp$、$\flat$、$\ast$ 需要。** 翻译表里所有"度规信息"都由这三个同构供给，$d$ 本身是纯拓扑的。

具体到三条算子：

| 步骤 | grad | curl | div |
| --- | --- | --- | --- |
| 起点降指标 $\flat$ | — | ✓（用 $g$） | ✓（用 $g$） |
| 外微分 $d$ | ✓（**不用度规**） | ✓（**不用度规**） | ✓（**不用度规**） |
| Hodge $\ast$ | — | ✓（用 $g$ 与定向） | **✓✓（用两次！）** |
| 终点升指标 $\sharp$ | ✓（用 $g$） | ✓（用 $g$） | — |

由此立刻读出三个结论：

1. **$\operatorname{div}$ 用了两次 $\ast$**（把 1-形式变 2-形式、再把 3-形式变 0-形式），所以它"最依赖度规"；
2. **$\operatorname{curl}$ 用了一次 $\ast$**，所以它在二维/三维才特别"像向量"（因为 $\ast$ 在中间次数上才能把 2-形式送回 1-形式）；
3. **$\operatorname{grad}$ 完全不用 $\ast$**，只要 $d$ 与 $\sharp$。

再回到 Gauss 定理：

$$
(\operatorname{div}V)\omega_g=d(i_V\omega_g)=d(\ast\tilde V)
$$

**定理本身（$\int_{\partial D}\omega=\int_Dd\omega$）一个度规符号都没有；度规只出现在"把向量 $V$ 翻译成 $(n-1)$-形式 $\ast\tilde V$"这一步。** 这就是为什么 Stokes 定理在任意光滑流形上都成立，而"散度定理"必须先有度规。

### 6.4 通量、环量与 $d^2=0$

<div style="width:100%;box-sizing:border-box;padding:18px 16px;background:#ffffff;color:#222;font-family:system-ui,'Microsoft YaHei',sans-serif;font-size:14px;line-height:1.6;">
  <div style="font-size:16px;font-weight:700;margin-bottom:4px;">通量 vs 环量：同一条定理的两个面</div>
  <div style="font-size:12px;color:#777;margin-bottom:12px;">一个把体积换成边界，一个把曲面换成边界曲线</div>
  <div style="display:flex;gap:10px;flex-wrap:wrap;">
    <div style="flex:1 1 240px;background:#e8f2fc;border:1px solid #4a90d9;border-radius:8px;padding:10px 12px;">
      <div style="font-weight:700;margin-bottom:6px;color:#2c5f8f;">通量 Φ（Gauss）</div>
      <div style="font-size:13px;">Φ = ∮<sub>∂D</sub> V · dS = ∫<sub>D</sub> (div V) dV</div>
      <div style="font-size:13px;margin-top:6px;">ω 是 (n−1)-形式：ω = i<sub>V</sub>ω<sub>g</sub></div>
      <div style="font-size:13px;">dω 是 n-形式（最高次，必为函数×ω<sub>g</sub>）</div>
      <div style="font-size:12px;color:#555;margin-top:6px;">区域降一维：体 → 面</div>
    </div>
    <div style="flex:1 1 240px;background:#fff3e0;border:1px solid #f5a623;border-radius:8px;padding:10px 12px;">
      <div style="font-weight:700;margin-bottom:6px;color:#a86900;">环量 Γ（Stokes）</div>
      <div style="font-size:13px;">Γ = ∮<sub>∂S</sub> A · dr = ∫<sub>S</sub> (curl A) · dS</div>
      <div style="font-size:13px;margin-top:6px;">ω 是 1-形式：ω = A · dr</div>
      <div style="font-size:13px;">dω 是 2-形式（可以再被 ∗ 认回向量）</div>
      <div style="font-size:12px;color:#555;margin-top:6px;">曲面降一维：面 → 线</div>
    </div>
  </div>
  <div style="margin-top:12px;font-size:12px;color:#777;">两者都靠「d 升一次、∂ 降一维」；差别只在于你停在哪一层。</div>
</div>

> [!note] 图 8-4
> 通量与环量不是两类现象，而是同一条等式在"最高次"与"中间次"上的两个停靠站。物理上之所以看起来完全不同，是因为"面"与"线"给人的直观不同。

**$d^2=0$ 的三行推论**

由 $d\,d=0$：

$$
\operatorname{curl}\operatorname{grad}f=\sharp\ast d\flat\sharp df=\sharp\ast d\,df=0
$$

$$
\operatorname{div}\operatorname{curl}A=\ast d\ast\flat\sharp\ast d\flat A=\ast d\,d(\ast\flat A)=0
$$

（中间用了 $\flat\sharp=1$、$\ast\ast=1$（三维）等恒等式。）

> [!important] 这两条不是"巧合"，是上同调的第一课
> $\nabla\times\nabla f=0$ 与 $\nabla\cdot(\nabla\times A)=0$ 在本科是"算出来的恒等式"，在形式的语言里是 **$d^2=0$ 的一句废话**。更重要的反问题是：**"无旋的场一定是梯度场吗？""无散的场一定是旋度场吗？"** 这两个问题的答案依赖区域的**拓扑**（有没有洞），正是第 9 章 de Rham 上同调的主题。本章只留下伏笔：$\mathbb{R}^3$ 单连通时答案是"是"（Poincaré 引理），挖掉一条线就不一定。

### 6.5 副产品一：余微分 $\delta$ 与 Laplace–deRham 算子

Fecko 用"伴随"来定义 $\delta$：在形式空间上定义内积

$$
\langle\alpha,\beta\rangle:=\int_D\alpha\wedge\ast\beta=\int_D\frac{1}{p!}\alpha_{a\cdots b}\beta^{a\cdots b}\,\omega_g
$$

（注意：这个 $\langle\cdot,\cdot\rangle$ 与"向量吃余向量"的配对不是一回事，只是记号撞车。）

要求 $\langle d\alpha,\beta\rangle=\langle\alpha,\delta\beta\rangle$（忽略边界项），得到

$$
\boxed{\ \delta:=\ast^{-1}d\ast\hat\eta\ }
$$

其中 $\hat\eta$ 是 Fecko 在 6.2.5 引入的**符号算子**：它在 $p$ 形式上乘一个由 $p$ 决定的 $\pm1$。你不需要记它的具体指数——在所有具体计算里它只贡献一个 $\pm$，而那个 $\pm$ 已经被"$\delta\tilde V=-\operatorname{div}V$"这条恒等式吸收掉了。核心恒等式（Fecko 8.3.2）是：

$$
d\alpha\wedge\ast\beta=\alpha\wedge\ast\delta\beta+d(\alpha\wedge\ast\beta)
$$

积分后：

$$
\langle d\alpha,\beta\rangle=\langle\alpha,\delta\beta\rangle+\int_{\partial D}\alpha\wedge\ast\beta
$$

**边界项消失时，$\delta$ 就是 $d$ 的伴随。** 三种常见的消失理由：形式上在 $\partial D$ 为零；$M$ 紧无边界；形式在无穷远衰减够快。

于是定义 Laplace–deRham 算子

$$
\boxed{\ \Delta_g:=-(\delta d+d\delta)\ }
$$

它自伴、且与 $d$、$\delta$ 都对易。在函数上它退化为 Laplace–Beltrami 算子：

$$
\Delta f=\frac{1}{\sqrt{|g|}}\big(\sqrt{|g|}g^{ij}f_{,j}\big)_{,i}
$$

> [!tip] 记忆法
> $\delta$ 是"**带负号的散度**"：$\delta\tilde V=-\operatorname{div}V$。所以 $\Delta f=-\delta df=\operatorname{div}\operatorname{grad}f$——这就是你熟悉的那条"散度乘以梯度"。**整条 Hodge 理论只是把"分部积分"这件事做到了极致。**

### 6.6 例 7：$\delta$ 与 $\operatorname{div}$ 的手算对照（补充）

取 $F=(x^2,xy,z)$（同例 3），$\alpha=\flat F=x^2dx+xy\,dy+z\,dz$。

**（a）用 $\delta$ 的坐标公式**

Cartesian 坐标 $g^{ij}=\delta^{ij}$、$\sqrt{|g|}=1$：

$$
\delta\alpha=-\frac{1}{\sqrt{|g|}}\big(\sqrt{|g|}g^{ij}\alpha_j\big)_{,i}
=-(\partial_xx^2+\partial_y(xy)+\partial_zz)=-(2x+x+1)=-(3x+1)
$$

**（b）用恒等式 $\delta\tilde V=-\operatorname{div}V$**

$$
\delta\alpha=-\operatorname{div}F=-(3x+1)\ \checkmark
$$

**（c）再验证 $\Delta f=\operatorname{div}\operatorname{grad}f$**

取 $f=x^2y$：$\Delta f=\partial_x^2(x^2y)+\partial_y^2(x^2y)+\partial_z^2(x^2y)=2y$。
另一边：$\operatorname{grad}f=(2xy,x^2,0)$，$\operatorname{div}\operatorname{grad}f=\partial_x(2xy)+\partial_y(x^2)=2y$。$\checkmark$

> [!note] 为什么 $\delta$ 要带负号
> 因为 $\Delta=-\delta d$（在函数上）要是**正**算子：$\langle\Delta f,f\rangle=\langle df,df\rangle\ge0$。若 $\delta=+\operatorname{div}$，符号就反了。这与"分部积分 $\int f''g=-\int f'g'$"里的负号是同一个负号。

### 6.7 副产品二：Green 恒等式（Fecko 8.4.1）

在 Stokes 定理里取 $\alpha=u$、$\beta=dv$（或等价地取 $V=u\nabla v$ 用 Gauss），得到

$$
\boxed{\ \langle du,dv\rangle+\langle u,\Delta v\rangle=\int_{\partial D}u\ast dv\ }
$$

（"普通" Green 恒等式。）把 $u,v$ 互换再相减，两个体积分侧的 $\langle du,dv\rangle$ 相消，边界侧留下 $u\ast dv-v\ast du$：

$$
\boxed{\ \langle u,\Delta v\rangle-\langle v,\Delta u\rangle=\int_{\partial D}\big(u\ast dv-v\ast du\big)\ }
$$

（"对称" Green 恒等式。）有单位外法线时，$\ast dv|_{\partial D}=\frac{\partial v}{\partial n}\omega_{\hat g}$，于是写成经典形式：

$$
\int_D\big(\nabla u\cdot\nabla v+u\Delta v\big)d\Omega=\oint_{\partial D}u\frac{\partial v}{\partial n}\,dS
$$

$$
\int_D\big(u\Delta v-v\Delta u\big)d\Omega=\oint_{\partial D}\Big(u\frac{\partial v}{\partial n}-v\frac{\partial u}{\partial n}\Big)dS
$$

### 6.8 例 8：Green 恒等式的数值对账（Fecko 8.4.2(ii) 完整版，补充）

取 $D=\{x^2+y^2\le1,\ 0\le z\le1\}$（单位圆柱），$u=2x^2$、$v=x^2+z^2$，验证普通 Green 恒等式。

**第一步：算左边的被积函数**

$$
\nabla u=(4x,0,0),\qquad \nabla v=(2x,0,2z),\qquad \nabla u\cdot\nabla v=8x^2
$$

$$
\Delta u=4,\qquad \Delta v=2+2=4,\qquad u\Delta v=8x^2
$$

被积函数 $8x^2+8x^2=16x^2$。

**第二步：左边的体积分**

$$
\int_D16x^2\,dV=16\int_0^1dz\int_{\text{圆盘}}x^2\,dA
=16\cdot1\cdot\frac{\pi}{4}=4\pi
$$

其中用到 $\int_{\text{单位圆盘}}x^2dA=\int_0^{2\pi}\!\!\int_0^1r^2\cos^2\varphi\,r\,dr\,d\varphi=\frac14\cdot\pi=\frac{\pi}{4}$。

**第三步：右边的边界积分，分三片**

**顶面** $z=1$（$n=e_z$）：$\partial_nv=\partial_zv=2z=2$，$u=2x^2$：

$$
\oint_{\text{顶}}u\,\partial_nv\,dS=\int_{\text{圆盘}}2x^2\cdot2\,dA=4\cdot\frac{\pi}{4}=\pi
$$

**底面** $z=0$（$n=-e_z$）：$\partial_nv=-\partial_zv=-2z=0$，贡献 $0$。

**侧面** $r=1$（$n=e_r$）：$\partial_nv=\partial_r(r^2\cos^2\varphi+z^2)=2r\cos^2\varphi=2\cos^2\varphi$，$u=2\cos^2\varphi$：

$$
\oint_{\text{侧}}u\,\partial_nv\,dS=\int_0^{2\pi}\!\!\int_0^1 4\cos^4\varphi\,dz\,d\varphi
=4\cdot\frac{3\pi}{4}=3\pi
$$

**第四步：合计**

$$
\pi+0+3\pi=4\pi\ \checkmark
$$

> [!tip] 这类题的正确心态
> Green 恒等式不是用来"算积分"的，而是用来"换一个更难/更简单的积分"的。本题两边都能算，所以适合当练习；实际用的时候（比如有限元弱形式），你总是希望把二阶导从 $u$ 身上"搬"到 $v$ 身上——这就是 $\langle u,\Delta v\rangle$ 变成 $\oint u\partial_nv-\langle\nabla u,\nabla v\rangle$ 的意义。

---

## 7. 算法与物理：这张表能干什么

### 7.1 电磁学：Maxwell 方程组的两套写法

这是本章最有说服力的应用。（补充：Fecko 只在 8.2.9 提了一句"电动力学里算电场的通量"，没有展开。）

**（a）四个积分方程**

$$
\oint_S E\cdot dS=\frac{Q}{\varepsilon_0},\qquad
\oint_S B\cdot dS=0
$$

$$
\oint_C E\cdot dr=-\frac{d}{dt}\int_S B\cdot dS,\qquad
\oint_C B\cdot dr=\mu_0\int_S j\cdot dS+\mu_0\varepsilon_0\frac{d}{dt}\int_S E\cdot dS
$$

**（b）用 Gauss / Stokes 逐条"下放"到微分形式**

**① 电通量。** 取 $V=E$、用 Gauss（写法 B）：

$$
\int_D\operatorname{div}E\,dV=\frac{1}{\varepsilon_0}\int_D\rho\,dV
\ \Longrightarrow\ \operatorname{div}E=\frac{\rho}{\varepsilon_0}
$$

（最后一步用了"对任意 $D$ 成立 ⇒ 被积函数相等"。）

**② 磁通量。** 同理 $\operatorname{div}B=0$。**"磁单极不存在"就是这一句**；若存在磁荷，右边非零，$dB=0$ 失效，第 9 章的上同调立刻接管（Dirac 弦）。

**③ Faraday。** 取 $A=E$、用 Stokes：

$$
\int_S(\operatorname{curl}E)\cdot dS=-\frac{d}{dt}\int_S B\cdot dS
\ \Longrightarrow\ \operatorname{curl}E=-\partial_tB
$$

（对"固定不动的曲面 $S$"成立。若 $S$ 在动，会多出 $v\times B$ 项——那是"动生电动势"，因为对动曲面不能直接把 $d/dt$ 搬进积分号。）

**④ Ampère–Maxwell。** 取 $A=B$、用 Stokes：$\operatorname{curl}B=\mu_0j+\mu_0\varepsilon_0\partial_tE$。

**（c）为什么位移电流"必须"加**

拿第四式的微分版取散度，用 $\operatorname{div}\operatorname{curl}\equiv0$（即 $d^2=0$）：

$$
0=\operatorname{div}\operatorname{curl}B=\mu_0\operatorname{div}j+\mu_0\varepsilon_0\,\partial_t(\operatorname{div}E)
$$

代入第一式 $\operatorname{div}E=\rho/\varepsilon_0$：

$$
0=\mu_0\Big(\operatorname{div}j+\partial_t\rho\Big)
$$

这**恰好是电荷守恒**（连续性方程）。也就是说：

> [!important] 位移电流的作用
> 如果第四式右边只有 $\mu_0j$，取散度会强制 $\operatorname{div}j=0$，即"电荷不能在某处堆积"——这与"给电容器充电时极板电荷在变"直接矛盾。加上 $\mu_0\varepsilon_0\partial_tE$ 之后，$\operatorname{div}j+\partial_t\rho=0$ 自动成立。
>
> **所以位移电流不是"为了对称而加的装饰"，而是 $d^2=0$ 逼出来的**。这是本章最深刻的一句话：**一条纯拓扑的恒等式（$d^2=0$）规定了物理定律的形式。**

**（d）反向：微分 ⇒ 积分**

反过来，把 $\operatorname{div}E=\rho/\varepsilon_0$ 乘 $\omega_g$ 在 $D$ 上积分，用 Gauss 立刻回到第一式。**两套写法不是两个假设，是同一个陈述的两种积分层次。** 这也解释了为什么 Maxwell 方程组有"积分形式"和"微分形式"两种教科书讲法：它们由 Gauss/Stokes 定理连接，而不是各自独立地"实验总结"。

**（e）四维协变写法（补充，仅为预告）**

把 $A=(\phi,A)$ 组成 1-形式，$F=dA$（2-形式，$F=E\wedge dt+B$），则

$$
dF=0\ \Longleftrightarrow\ (\text{无磁单极})+(\text{Faraday}),\qquad
d\ast F\propto\ast J\ \Longleftrightarrow\ (\text{Gauss})+(\text{Ampère–Maxwell})
$$

**整个电动力学 = 一个 2-形式 + 两个外微分方程。** 这里 $F=dA$ 自动给出 $dF=0$，又是 $d^2=0$。第 16 章会把这件事推广到 Yang–Mills。

### 7.2 流体：质量守恒的积分形式

设 $\rho$ 是密度、$v$ 是速度场、$D$ 是固定控制体。质量

$$
m(t)=\int_D\rho\,\omega_g
$$

变化只能靠"流过边界"：

$$
\frac{dm}{dt}=-\oint_{\partial D}\rho\,v\cdot dS
$$

（负号：流出为正，质量减少。）用 Gauss：

$$
\int_D\partial_t\rho\,\omega_g=-\int_D\operatorname{div}(\rho v)\,\omega_g
$$

对任意 $D$ 成立 ⇒

$$
\boxed{\ \partial_t\rho+\operatorname{div}(\rho v)=0\ }
$$

> [!note] 这条式子的三层意思
> 1. **微分形式**：$\partial_t\rho+\operatorname{div}j=0$（$j=\rho v$）；
> 2. **积分形式**：$\dfrac{d}{dt}\displaystyle\int_D\rho\,dV=-\displaystyle\oint_{\partial D}j\cdot dS$，即"控制体内质量的变化率 = 净流入"；
> 3. **形式语言**：在四维时空里它是 $d\ast J=0$（$J$ 是质量流 4-向量对应的 3-形式），与电荷守恒同构。
>
> 不可压时 $\rho=$ 常数 ⇒ $\operatorname{div}v=0$ ⇒ 由 §3.6，流保持体积 ⇒ $L_v\omega_g=0$。**"不可压缩"在几何上就是"流是体积保持的"。**

### 7.3 计算几何 / 图形学：网格上的散度定理

这是本章最"工程"的一段。（补充）

**（a）体积公式**

取 $F=r$（位置向量），$\operatorname{div}F=3$，对封闭曲面 $S=\partial D$：

$$
3\operatorname{Vol}(D)=\oint_S r\cdot n\,dS
\ \Longrightarrow\
\boxed{\ \operatorname{Vol}(D)=\frac13\oint_S r\cdot n\,dS\ }
$$

在三角网格上离散化：

$$
\operatorname{Vol}\approx\frac13\sum_{f}(c_f\cdot n_f)\,A_f
$$

其中 $c_f$ 是三角形重心、$n_f$ 是单位外法线、$A_f$ 是面积。**这就是每个渲染器里"用散度定理算网格体积"的公式。**

**（b）例 9：单位立方体的具体求和**

把 $[0,1]^3$ 的六个面各剖成两个三角形（共 12 片）。

| 面 | 三角形重心 $c_f$ | $n_f$ | $c_f\cdot n_f$ | $A_f$ | 贡献 |
| --- | --- | --- | --- | --- | --- |
| $x=1$ | $(1,\tfrac23,\tfrac13)$ | $(1,0,0)$ | $1$ | $\tfrac12$ | $\tfrac12$ |
| $x=1$ | $(1,\tfrac13,\tfrac23)$ | $(1,0,0)$ | $1$ | $\tfrac12$ | $\tfrac12$ |
| $y=1$ | $(\tfrac23,1,\tfrac13)$ | $(0,1,0)$ | $1$ | $\tfrac12$ | $\tfrac12$ |
| $y=1$ | $(\tfrac13,1,\tfrac23)$ | $(0,1,0)$ | $1$ | $\tfrac12$ | $\tfrac12$ |
| $z=1$ | $(\tfrac23,\tfrac13,1)$ | $(0,0,1)$ | $1$ | $\tfrac12$ | $\tfrac12$ |
| $z=1$ | $(\tfrac13,\tfrac23,1)$ | $(0,0,1)$ | $1$ | $\tfrac12$ | $\tfrac12$ |
| $x=0,y=0,z=0$ 六个三角形 | 坐标含 $0$ | 相应负向 | $0$ | $\tfrac12$ | $0$ |

合计 $\sum(c_f\cdot n_f)A_f=6\times\tfrac12=3$，故

$$
\operatorname{Vol}=\frac13\times3=1\ \checkmark
$$

**（c）法线一致性检查：一个非常实用的判据**

对**任何**封闭曲面，取常向量场 $e$，Gauss 给出

$$
\oint_S e\cdot n\,dS=\int_D\operatorname{div}e\,dV=0
$$

对三个方向都成立 ⇒

$$
\boxed{\ \sum_f n_fA_f=0\ }
$$

这是网格水密且法线一致的必要条件。立方体上：三对相对面的法线相消，和为 $0$ ✓。若把上面表格中**第一片**三角形的法线翻成 $(-1,0,0)$：

$$
\sum_f n_fA_f=(0,0,0)-2\cdot(1,0,0)\cdot\tfrac12=(-1,0,0)\ne0
$$

同时体积变成

$$
\operatorname{Vol}=\frac13\Big(3-2\times\tfrac12\Big)=\frac{2}{3}
$$

**体积从 1 掉到 $2/3$，范数和从 0 变成 1。** 这两个数就是"反了一片法线"的指纹。实际代码里通常还会检查 $|\sum n_fA_f|/\sum A_f$ 是否小于某个阈值。

**（d）有限体积法（FVM）：本质就是"每个单元用一次散度定理"**

对控制体 $K$ 与守恒律 $\partial_tu+\operatorname{div}\mathcal F=S$：

$$
\frac{d}{dt}\Big(u_K|K|\Big)+\sum_{f\subset\partial K}\mathcal F_f\cdot n_f\,|f|=S_K|K|
$$

推导只需一步：在 $K$ 上积分并用 Gauss 把 $\int_K\operatorname{div}\mathcal F$ 换成 $\oint_{\partial K}\mathcal F\cdot n$。

> [!important] 为什么 FVM "天生守恒"
> 相邻两个单元共享一个面 $f$，两边的**外法线恰好相反**（$n_f^{(1)}=-n_f^{(2)}$），所以同一个数值通量在两边的方程里符号相反，**求和时精确抵消**。这是离散版的"内部面两两抵消"——正是 §0.4 那个证明骨架。**FVM 的守恒性不是调参调出来的，是拓扑保证的。** 同理，网格上的"离散 Stokes 定理"（把环量写成面元之和）也自动精确成立，这是"离散外微分"（DEC）这门学问的起点。

### 7.4 复分析：Cauchy 定理也是 Stokes

（Fecko 8.6 的压缩版，补充部分理解为"为什么 $f(z)dz$ 是闭的"。）

把 $\mathbb{C}\simeq\mathbb{R}^2$，$f=u+iv$，$dz=dx+i\,dy$：

$$
f(z)\,dz=(u\,dx-v\,dy)+i\,(u\,dy+v\,dx)=\alpha+i\beta
$$

**（a）闭性 $\Leftrightarrow$ Cauchy–Riemann**

$$
d\alpha=-(u_y+v_x)\,dx\wedge dy,\qquad
d\beta=(u_x-v_y)\,dx\wedge dy
$$

$d\alpha=0=d\beta$ 就是 $u_x=v_y,\ v_x=-u_y$，即 C-R 方程。所以**全纯 $\Leftrightarrow$ $f\,dz$ 闭**。

**（b）Cauchy 定理**

$f$ 在 $D$ 内全纯 ⇒ $d(f\,dz)=0$ ⇒

$$
\oint_{\partial D}f(z)\,dz=\int_D d(f\,dz)=0
$$

**（c）留数定理的雏形**

若 $D$ 内有极点，在 $D$ 挖去小圆盘 $B_\varepsilon$，在 $D\setminus B_\varepsilon$ 上用 Cauchy 定理：

$$
0=\oint_{\partial D}f\,dz-\oint_{\partial B_\varepsilon}f\,dz
\ \Longrightarrow\
\oint_{\partial D}f\,dz=\oint_{\partial B_\varepsilon}f\,dz
$$

（负号来自内圆的外法线指向极点。）对 $f=1/z$：$\oint_{|z|=\varepsilon}\frac{dz}{z}=\int_0^{2\pi}\frac{i\varepsilon e^{i\theta}}{\varepsilon e^{i\theta}}d\theta=2\pi i$。

> [!important] 这里藏着第 9 章
> $dz/z$ 在 $\mathbb{C}^\times$ 上**闭**（$d(dz/z)=0$），但**不恰当**（不存在单值 $g$ 使 $dg=dz/z$，否则绕一圈积分为零）。"闭而不恰当"的存在性由区域的洞决定——**这就是 de Rham 上同调**。Stokes 定理是这台机器的引擎：它把"$d\omega=0$"翻译成"沿任意闭链积分只依赖同调类"。

---

## 8. 收尾

### 8.1 三句话总结

1. **四条定理是一条**：$\int_{\partial M}\omega=\int_M d\omega$，$\omega$ 取 0 次给 Newton–Leibniz，取 1 次给 Green/Stokes，取 $n-1$ 次给 Gauss。
2. **三个算子是同一个**：$\operatorname{grad}=\sharp d$、$\operatorname{curl}=\sharp\ast d\flat$、$\operatorname{div}=\ast d\ast\flat$；$d$ 无度规，$\sharp,\flat,\ast$ 有度规——翻译表的全部内容就是这一句。
3. **符号来自定向，定理来自 $d^2=0$**：外法线优先原则决定每一次积分的正负；而 $d^2=0$ 决定了"无旋必是梯度""无散必是旋度"（在单连通区域），也决定了 Maxwell 方程组必须带位移电流。

### 8.2 翻译速查表

| 向量微积分 | 形式语言 | 备注 |
| --- | --- | --- |
| $f$ | $f\in\Omega^0$ | 0 次 |
| $A\cdot dr$ | $A_i\,dx^i=\flat A$ | 1 次，需度规 |
| $B\cdot dS$ | $B_i\,dS_i=\ast\flat B$ | 2 次，需度规+定向 |
| $h\,dV$ | $h\,\omega_g$ | 3 次 |
| $\operatorname{grad}f$ | $\sharp\,df$ | 不用 $\ast$ |
| $\operatorname{curl}A$ | $\sharp\ast d\,\flat A$ | 用一次 $\ast$ |
| $\operatorname{div}A$ | $\ast\,d\ast\flat A=-\delta\flat A$ | 用两次 $\ast$ |
| $\nabla\times\nabla f=0$ | $d^2=0$ | 恒等式 |
| $\nabla\cdot(\nabla\times A)=0$ | $d^2=0$ | 恒等式 |
| $\oint_C\nabla f\cdot dr=f(B)-f(A)$ | $\int_{\partial c}df=\int_c df$ | 恰当形式 |
| $\oint_{\partial S}A\cdot dr=\int_S(\operatorname{curl}A)\cdot dS$ | $\int_{\partial S}\omega=\int_S d\omega$ | 1-形式 |
| $\oint_{\partial D}B\cdot dS=\int_D(\operatorname{div}B)\,dV$ | $\int_{\partial D}\alpha=\int_D d\alpha$ | $(n-1)$-形式 |
| $\operatorname{Area}=\oint x\,dy$ | $\int_D dx\wedge dy=\int_{\partial D}x\,dy$ | $dx\wedge dy=d(x\,dy)$ |
| $d\Omega=\sqrt{|g|}d^nx$ | $\omega_g$ | 体积形式 |
| $dS_i$ | $\tfrac1{(n-1)!}\sqrt{|g|}\varepsilon_{ij\cdots k}dx^j\wedge\cdots$ | 面元形式 |
| $\delta$ | $\ast^{-1}d\ast\hat\eta$ | 余微分 |
| $\Delta$ | $-(\delta d+d\delta)$ | Laplace–deRham |
| $\Delta f$ | $\operatorname{div}\operatorname{grad}f$ | Laplace–Beltrami |

### 8.3 初学者常见问题（FAQ）

> [!question] 1. 四条定理真能"一条"吗？维数都不一样，怎么可能是同一个式子？
> 因为定理里唯一"随维数变"的东西是 $\omega$ 的**次数**，而区域维数是被 $\omega$ 的次数自动决定的：要在 $m$ 维区域上积 $m$ 形式，就得取 $m-1$ 形式的 $\omega$。所以"换维数" = "换 $\omega$ 的次数"，而式子一个字没变。

> [!question] 2. 为什么 Newton–Leibniz 也算？$0$ 维积分不是硬凑的吗？
> 是"按定理来定义"的（Fecko 脚注 111）。数学里这叫**定义扩张**：先有一个想让它成立的公式，再反过来定义对象使公式成立。$\int_P f:=f(P)$ 不是"凑"，而是唯一能让 0 维情形成立、且与"点体积为 1"相容的定义。同理，Lebesgue 积分、分布、δ 函数都是这么来的。

> [!question] 3. $d\omega$ 的 $d$ 和 $dV$、$dS$ 里的 $d$ 是一回事吗？
> 不是。$d\omega$ 里的 $d$ 是外微分（把次数加 1）；$dV$、$dS$、$d\Omega$ 里的 $d$ 只是"infinitesimal"的传统记号，它们**不是任何东西的外微分**。Fecko 专门提醒过这一点。混淆这两个 $d$ 是初学阶段最常见的困惑来源。

> [!question] 4. 为什么"形式的 Stokes 定理"不需要度规，而"散度定理"需要？
> 定理 $\int_{\partial M}\omega=\int_Md\omega$ 只用到流形结构与定向（$d$ 与 $\partial$ 都是拓扑性的）。散度定理要把"向量场"翻译成"$(n-1)$-形式"，这一步用 $\ast$ 与 $\flat$，必须要有度规。**度规只在翻译这一步进场，定理本身不需要它。**

> [!question] 5. Hodge 星号到底在翻译表的哪一步介入？要记几次？
> 三条算子：$\operatorname{grad}=\sharp d$（0 次 $\ast$）、$\operatorname{curl}=\sharp\ast d\flat$（1 次）、$\operatorname{div}=\ast d\ast\flat$（2 次）。记法：**次数越高（越"靠右"），$\ast$ 用得越多**；因为 $\ast$ 负责在 $\Omega^p$ 与 $\Omega^{n-p}$ 之间来回搬运，而 $\operatorname{div}$ 要把结果搬回 0 次。

> [!question] 6. 为什么 $\nabla\times\nabla f=0$、$\nabla\cdot(\nabla\times A)=0$？
> 都是 $d^2=0$ 的坐标投影。前者：$d(df)=0$；后者：$d(d(\ast\flat A))=0$。在形式语言里它们是"零成本"的恒等式；在向量语言里要展开成九个偏导相消，才显得"神奇"。**换语言能把证明变短，这是学形式的第一个回报。**

> [!question] 7. 边界定向到底怎么定？为什么老是差一个符号？
> 规则只有一条：**外法线在前**，即 $\omega_g=\tilde n\wedge\omega_{\hat g}$。二维等价于"沿边界走，区域在左手边"。差符号的三大来源：（i）忘了某个面的法线要朝里（内腔）；（ii）把"区域在左手边"记成"右手边"；（iii）$\ast$ 作用在不同次数上产生 $(-1)^{k}$ 的符号。**自检法：算完通量，问一句"正的通量是不是意味着净流出"**。

> [!question] 8. 为什么 $\oint x\,dy=+\text{面积}$，而 $\oint y\,dx=-\text{面积}$？
> 因为 $d(x\,dy)=dx\wedge dy$，而 $d(y\,dx)=dy\wedge dx=-dx\wedge dy$。**原函数差一个负号，结果就差一个符号。** 两者都对，只是"面积形式"的两种原函数。想要对称版本就用 $\tfrac12(x\,dy-y\,dx)$。

> [!question] 9. $\delta$ 和 $\operatorname{div}$ 差一个负号，是约定还是必然？
> 是必然（在"$\Delta$ 要正"这个要求下）。因为 $\Delta=-\delta d$，若 $\delta=+\operatorname{div}$，则 $\Delta f=-\operatorname{div}\operatorname{grad}f$ 是负算子，与"$-\Delta$ 是正算子"矛盾。这个负号与分部积分 $\int f''g=-\int f'g'$ 里的负号同源。

> [!question] 10. $F=r/|r|^3$ 散度处处为零，为什么通量还是 $4\pi$？Gauss 定理失效了吗？
> 定理没失效，是**前提被违反**：$F$ 在原点不光滑，而定理要求在 $D$ 内处处光滑。处理办法是挖掉小球：在 $B_R\setminus B_\varepsilon$ 上用 Gauss，内外通量相消，得到"通量与 $R$ 无关"。于是可以说 $\operatorname{div}(r/r^3)=4\pi\delta^3(r)$——这不是定理失效，而是定理告诉你"源是奇异的、强度为 $4\pi$"。

> [!question] 11. 有限体积法为什么"自动守恒"？
> 因为对每个单元用一次散度定理后，内部面上的数值通量在相邻两单元中符号相反，求和时精确抵消，只剩边界通量。这是 §0.4"切块 + 内部抵消"的离散版本，是拓扑性质的，不依赖格式精度。

> [!question] 12. 复数里的 Cauchy 定理也是 Stokes？那留数定理呢？
> 是。$f$ 全纯 $\Leftrightarrow$ $f\,dz$ 闭（C-R 方程）$\Rightarrow$ $\oint_{\partial D}f\,dz=\int_Dd(f\,dz)=0$。有极点时在"挖洞区域"上用定理，外边界积分等于内边界积分，这就是留数定理的全部机制。**"闭而不恰当"这件事，正是第 9 章上同调的入口。**

### 8.4 练习（建议先动手，答案见 8.5）

1. 设 $S$ 是上半球面 $x^2+y^2+z^2=R^2,\ z\ge0$，与平面圆盘 $z=0$ 围成闭合曲面（上半球体）。分别对 $F=(x,y,z)$ 与 $F=(0,0,1)$ 计算 $\oint_S F\cdot dS$，先用 Gauss 再用直接积分，核对符号。
2. 取 $A=(z,x,y)$，三角形 $T$ 的顶点为 $P=(1,0,0)$、$Q=(0,1,0)$、$R=(0,0,1)$，定向取法线 $(1,1,1)/\sqrt3$。用 Stokes 定理算 $\oint_{\partial T}A\cdot dr$，再沿三条边直接算一次；然后把顶点顺序反过来，看符号怎么变。
3. （a）用 Green 定理证明椭圆 $x^2/a^2+y^2/b^2=1$ 的面积是 $\pi ab$。（b）计算 $\oint_C(y\,dx+x^2dy)$，$C$ 为单位圆逆时针。
4. 判定 $\omega=x\,dy\wedge dz+y\,dz\wedge dx+z\,dx\wedge dy$ 对应哪个向量场 $B$；算 $d\omega$；求它通过单位球面的通量。
5. 取 $F=r/|r|^3$，$D$ 为球壳 $a\le r\le b$。用 Gauss 算 $\oint_{\partial D}F\cdot dS$，注意内表面的法线方向，并解释结果。
6. 设 $V=f(r)\partial_r$（球坐标）。用 $i_V\omega_g$ 算 $\operatorname{div}V$；求使 $\operatorname{div}V=0$ 的 $f$；再算该场通过半径 $R$ 球面的通量。
7. 用 Green 恒等式证明：Poisson 方程 $\Delta u=f$ 在 $D$ 内、带 Dirichlet 或 Neumann 边界条件的解唯一（差一个常数）。

> [!success] 做完自检
> 能独立、无提示地做出第 1、2、3 题，说明你已经掌握"选 $\omega$、定定向、两边各算一次"的机械流程；能讲清第 5、6 题，说明你理解了"奇点要挖洞"与"$\ast$ 用两次"；第 7 题能讲清，说明你理解了 Green 恒等式是 Stokes 的"第二次求导"。

### 8.5 练习答案

> [!example] 第 1 题：上半球体的通量
> 记 $D=\{r\le R,\ z\ge0\}$，$\partial D=S_{\text{上}}\cup S_{\text{盘}}$。
> **（a）$F=(x,y,z)$**：$\operatorname{div}F=3$，故 $\int_D3\,dV=3\cdot\tfrac23\pi R^3=2\pi R^3$。
> 直接算：上半球面 $n=r/R$，$F\cdot n=R$，贡献 $R\cdot2\pi R^2=2\pi R^3$；圆盘上 $n=-e_z$、$F\cdot n=-z=0$，贡献 0。合计 $2\pi R^3$ ✓。
> **（b）$F=(0,0,1)$**：$\operatorname{div}F=0$，故总通量必为 0。直接核对：上半球面上单位法线 $n=r/R$，故 $F\cdot n=z/R=\cos\vartheta$（**不是 $R\cos\vartheta$——法线已经归一化过**），于是
> $$\int_{\text{上半球}}=\int_0^{2\pi}\!\!\int_0^{\pi/2}\cos\vartheta\cdot R^2\sin\vartheta\,d\vartheta\,d\varphi
> =2\pi R^2\cdot\frac12=\pi R^2$$
> 圆盘上 $n=-e_z$，$F\cdot n=-1$，面积为 $\pi R^2$，贡献 $-\pi R^2$。合计 $0$ ✓。
> **若圆盘法线错取 $+e_z$，会得到 $2\pi R^2$，这正是 §5 那个反例的定量版本。**

> [!example] 第 2 题：三角形上的 Stokes
> **（a）通量侧**：$\operatorname{curl}A=(\partial_yy-\partial_zx,\ \partial_zz-\partial_xy,\ \partial_xx-\partial_zy)=(1,1,1)$。
> 三角形面积：三边长均为 $\sqrt2$，故 $A_\triangle=\frac{\sqrt3}{4}(\sqrt2)^2=\frac{\sqrt3}{2}$。
> 单位法线 $n=(1,1,1)/\sqrt3$，$(\operatorname{curl}A)\cdot n=\sqrt3$。
> $$\int_T(\operatorname{curl}A)\cdot dS=\sqrt3\cdot\frac{\sqrt3}{2}=\frac32$$
> **（b）环量侧**：沿 $P\to Q\to R\to P$。
> - $P\to Q$：$r=(1-t,t,0)$，$dr=(-1,1,0)dt$，$A=(z,x,y)=(0,1-t,t)$，$A\cdot dr=1-t$，积分 $\frac12$。
> - $Q\to R$：$r=(0,1-t,t)$，$dr=(0,-1,1)dt$，$A=(t,0,1-t)$，$A\cdot dr=1-t$，积分 $\frac12$。
> - $R\to P$：$r=(t,0,1-t)$，$dr=(1,0,-1)dt$，$A=(1-t,t,0)$，$A\cdot dr=1-t$，积分 $\frac12$。
> 合计 $\frac32$ ✓（这个顺序给出的定向正好是 $n=(1,1,1)/\sqrt3$）。
> **（c）反向**：沿 $P\to R\to Q\to P$ 每条边贡献变号，得 $-\frac32$。注意没有"哪个更对"——定向是题目给的，定理只保证"边界定向与曲面定向匹配时取正号"。

> [!example] 第 3 题：Green 定理两则
> **（a）椭圆**：取 $f=0,g=x$，$\operatorname{Area}=\oint x\,dy$。参数化 $x=a\cos t,\ y=b\sin t$，$dy=b\cos t\,dt$：
> $$\operatorname{Area}=\int_0^{2\pi}a\cos t\cdot b\cos t\,dt=ab\int_0^{2\pi}\cos^2t\,dt=\pi ab\ \checkmark$$
> （顺便得到"椭圆面积 = $\pi\cdot$半长轴$\cdot$半短轴"，不用做二重积分的 Jacobian。）
> **（b）** $f=y$、$g=x^2$，故 $\partial_xg-\partial_yf=2x-1$。
> $$\oint_C(y\,dx+x^2dy)=\int_D(2x-1)\,dA=2\int_Dx\,dA-\int_DdA=0-\pi=-\pi$$
> 直接核对：$\oint y\,dx=-\pi$（第 2 节算过），$\oint x^2dy=\int_0^{2\pi}\cos^2t\cos t\,dt=0$，合计 $-\pi$ ✓。

> [!example] 第 4 题：形式的识别与通量
> $\omega=B_1dy\wedge dz+B_2dz\wedge dx+B_3dx\wedge dy$，故 $B=(x,y,z)=r$。
> $$d\omega=(\partial_xx+\partial_yy+\partial_zz)\,dx\wedge dy\wedge dz=3\,dV$$
> 单位球面通量 $=\int_{B_1}3\,dV=3\cdot\frac{4\pi}{3}=4\pi$。
> 直接核对：球面上 $B\cdot n=r\cdot r=1$，面积 $4\pi$，通量 $4\pi$ ✓。
> **要点**：$d\omega=(\operatorname{div}B)dV$，所以"$\omega$ 的外微分"就是"散度乘体积形式"，这正是 §3 的形式版。

> [!example] 第 5 题：球壳，内表面法线朝里
> $\operatorname{div}F=0$（$r\ne0$，壳内无奇点），故 $\oint_{\partial D}F\cdot dS=0$。
> 分片核对：外球面 $n=e_r$，$F\cdot n=1/b^2$，贡献 $4\pi b^2/b^2=4\pi$；内球面 $n=-e_r$（**指向腔体，即指向原点**），$F\cdot n=-1/a^2$，贡献 $-4\pi a^2/a^2=-4\pi$。合计 $0$ ✓。
> **意义**：$r/r^3$ 的"通量"完全由内部是否包住原点决定；球壳没包住（原点在腔里，不在壳材料内），所以净通量为零。这也说明"除原点外 $\operatorname{div}F=0$"与"球面通量 $4\pi$"不矛盾：前者说的是"局部无源"，后者说的是"整体有一个奇点源"。

> [!example] 第 6 题：$V=f(r)\partial_r$
> 球坐标下 $\omega_g=r^2\sin\vartheta\,dr\wedge d\vartheta\wedge d\varphi$。$i_{\partial_r}\omega_g=r^2\sin\vartheta\,d\vartheta\wedge d\varphi$（因为 $i_{\partial_r}dr=1$，其余项含 $dr$ 被吃掉），故
> $$i_V\omega_g=f(r)\,r^2\sin\vartheta\,d\vartheta\wedge d\varphi$$
> $$d(i_V\omega_g)=\frac{\partial}{\partial r}\big(fr^2\big)\sin\vartheta\,dr\wedge d\vartheta\wedge d\varphi
> =\frac{(fr^2)'}{r^2}\,\omega_g$$
> 于是
> $$\operatorname{div}V=\frac{(fr^2)'}{r^2}=f'(r)+\frac{2f(r)}{r}$$
> 令其为零：$(fr^2)'=0\Rightarrow f=k/r^2$，即 $V=k\,r/r^3$（正是例 4 的场，差一个常数）。
> 通量：球面上 $V\cdot n=k/R^2$，$\oint=4\pi R^2\cdot k/R^2=4\pi k$，与 $R$ 无关 ✓。
> **附加**：流 $\phi_t$ 满足 $\dot r=k/r^2$，即 $r^3=r_0^3+3kt$，故 $\phi_t:r\mapsto(r^3+3kt)^{1/3}$——Fecko 8.2.5 的答案。它"把球壳向外推"，但因为 $\operatorname{div}=0$，球壳体积不变（厚度变小、半径变大，恰好抵消）。

> [!example] 第 7 题：Poisson 解的唯一性
> 设 $u_1,u_2$ 是同一问题的两个解，$w=u_1-u_2$，则 $\Delta w=0$，且 $w|_{\partial D}=0$（Dirichlet）或 $\partial_nw|_{\partial D}=0$（Neumann）。
> 在普通 Green 恒等式 $\int_D(\nabla u\cdot\nabla v+u\Delta v)=\oint_{\partial D}u\,\partial_nv\,dS$ 中取 $u=v=w$：
> $$\int_D|\nabla w|^2\,d\Omega+\int_Dw\underbrace{\Delta w}_{=0}d\Omega=\oint_{\partial D}w\,\partial_nw\,dS$$
> - Dirichlet：$w|_{\partial D}=0$ ⇒ 右边 $0$；
> - Neumann：$\partial_nw|_{\partial D}=0$ ⇒ 右边 $0$。
> 两种情形都得到 $\int_D|\nabla w|^2=0$，正定度规下 ⇒ $\nabla w=0$ ⇒ $w=$ 常数。Dirichlet 时由边界值为零得 $w\equiv0$（**唯一**）；Neumann 时常数自由（**唯一到相差一个常数**，这与"方程只含导数"一致）。
> **这题的深远含义**：唯一性不是 PDE 技巧，而是"$\int|\nabla w|^2$ 是正定二次型"这一几何事实 + Stokes 定理。同样的论证在第 16 章会以"规范固定的唯一性"、"Hodge 分解"的形式再出现。

### 8.6 与后续章节的连接

- **第 9 章 上同调**：本章反复出现的"闭形式"（$d\omega=0$）与"恰当形式"（$\omega=d\alpha$）在第 9 章成为主角。Stokes 定理给出关键推论：**闭形式沿闭链的积分只依赖链的同调类**，于是"$\oint$ 的取值"成了探测区域"有几个洞"的工具。本章的 $dz/z$、$r/r^3$ 的立体角形式，都是"闭而不恰当"的标准例子。
- **第 16 章 场论与规范理论**：$dF=0$、$d\ast F=\ast J$ 的 Maxwell 写法会推广到 Yang–Mills（$F=dA+A\wedge A$，$d_AF=0$），作用量 $\int F\wedge\ast F$ 与本章的 $\langle\alpha,\beta\rangle=\int\alpha\wedge\ast\beta$ 是同一个内积。位移电流那一段"$d^2=0$ 规定物理"的论证，会在规范不变性里以"Bianchi 恒等式"的名字重演。
- **第 14 章 辛几何与流体**：$\operatorname{div}V=0$ 与"保体积流"的等价性，是哈密顿力学"保相体积"（Liouville）的几何原型；$\omega_g$ 换成[[第14章 哈密顿力学与辛流形|辛形式]] $\omega=dp\wedge dq$ 后，同一个论证给出"哈密顿流保持 $\omega$"。
- **第 15 章 联络**：本章的 $\delta$ 与 $\Delta$ 都依赖度规却都"自然"（与微分同胚协调，Fecko 8.3.8）。到第 15 章你会看到，$\delta$ 还能用[[第15章 平行移动与线性联络|协变导数]]写出来（Fecko 15.6.17），这把"形式语言"与"张量语言"彻底缝合。
- **第 7 章 积分**：本章所有结论都是 7.6.7 的系；回头再看一遍 7.5 节"为什么 $\int_M d\omega=\int_{\partial M}\omega$"的证明，会有完全不同的体会——那时你还不认识 grad/curl/div，现在它们全成了 $d$ 的影子。

---

> [!quote] 一句话带走
> **不要问"这是哪条定理"，要问"$\omega$ 是几次形式"。** 一旦次数定了，定理的名字、符号的来历、甚至物理定律的形状，都跟着定了。
