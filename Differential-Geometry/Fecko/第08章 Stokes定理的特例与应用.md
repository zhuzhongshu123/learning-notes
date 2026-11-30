---
title: 第 08 章 Stokes定理的特例与应用
aliases:
  - Stokes定理的特例与应用
  - Gauss 定理
  - 散度定理
  - Green 恒等式
tags:
  - 微分几何
  - Fecko
  - Stokes
  - Gauss
  - Green
  - 向量分析
chapter: 8
source: Fecko, Differential Geometry and Lie Groups for Physicists
created: 2026-11-17
---

> [!info] 本章体例
> 中文正文，术语首次出现给中英对照。**每条定理都按「动机 → 条件 → 完整证明 → 算例 → 常见错误」展开**；习题除特别简单者外一律分步推导，几何题配图。

# 第 08 章 Stokes 定理的特例与应用

**一句话**：Stokes 定理 $\int_{\partial c}\omega=\int_c d\omega$ 是一把总钥匙；本章把它拧向各个方向，得到**散度定理（Gauss）**、**Green 恒等式**、**Cauchy 定理**，以及向量分析的 grad/curl/div 三件套。

**本章要解决什么**：第 7 章的 Stokes 定理是抽象的。物理与工程里用的是它的具体形态：通过闭曲面的通量等于内部散度的积分；全纯函数的回路积分为零；分部积分在流形上怎么写。本章把这些形态逐个推出来，并给出可计算的例子。

**读完能做到**：

1. 用 $d$ 写出散度、旋度、梯度，并证明 Gauss 定理；
2. 证明「不可压缩 ⇔ 保体积」，并解释 $1/r^2$ 场的通量；
3. 用余微分 $\delta$ 与 Laplace–de Rham 算子统一向量分析；
4. 证明 Green 第一恒等式，用它证明 Poisson 方程解的唯一性；
5. 用 $d(f\,dz)=0$ 证明 Cauchy 定理；
6. 算球面、球壳、立方体的通量。

> [!note] 读前须知：本章记号
>
> | 记号 | 含义 |
> |---|---|
> | $\omega_g$ | 度规体积形式 |
> | $\tilde V=V^\flat$ | 向量对应的 1-形式 |
> | $\operatorname{div}V$ | 散度 |
> | $\delta$ | 余微分 |
> | $\Delta$ | Laplace–de Rham 算子 |
> | $\partial_n$ | 沿外法向的方向导数 |

## 目录与学习路径

> 下表把**原书小节**与本文一一对应，并写明每一节的学习目标。**建议严格按原书顺序（自上而下）阅读**；§0 只是读前直觉，可先扫一眼，正文从 §1 开始。

| 原书小节 | 本文章节 | 学完这一节能做什么 |
|---|---|---|
| 8.1 基本情形 | §1 | 0-形式积分即求值；低维 Stokes 对照 |
| 8.2 向量场的散度与 Gauss 定理 | §2 | $\operatorname{div}=*d*$；Gauss 定理；不可压缩 $\Leftrightarrow$ 保体积 |
| 8.3 余微分与 Laplace–de Rham 算子 | §3 | $\delta$、$\Delta$、调和形式 |
| 8.4 Green 恒等式 | §4 | 分部积分；Poisson 方程解的唯一性 |
| 8.5 $E^3$ 中的向量分析 | §5 | grad/curl/div 字典；曲线坐标；电磁学形式版本 |
| 8.6 复变量函数 | §6 | Cauchy 定理、Cauchy 积分公式、留数 |
| 延伸（非原书） | §7 | 离散外微分、有限元、格点规范 |
| 收尾 | §8 | 公式速查、常见错误、自检 |

## 0. 先建立直觉：源与通量

### 0.1 一个水箱

水箱里有一个注水口（源）。单位时间从闭曲面 $\partial D$ 流出的水量，等于内部源强度之和：

$$
\oint_{\partial D}\mathbf V\cdot d\mathbf S=\int_D\operatorname{div}\mathbf V\,dV .
$$

**左边是穿过边界的通量，右边是内部的源密度。** 这就是 Gauss 定理（严格陈述与证明见 §2）。

### 0.2 三个层次

- **通量**：$(n-1)$-形式在边界上积分；
- **散度**：$d$ 作用后再用 Hodge 星变回函数；
- **不可压缩**：通量为零对一切闭曲面 ⇔ 散度为零 ⇔ 流保体积。

### 0.3 本章地图与边界

**主线**：Stokes → 散度/Gauss → 余微分/Laplace → Green → 向量分析 → 复分析。

**能**：把经典场论公式翻译成形式语言；算通量；证唯一性。

**不能**：处理带奇点区域而不挖洞（$\mathbb{R}^3\setminus\{0\}$ 的 $1/r^2$ 场要用第 9 章的上同调解释）。

## 1. 基本情形

### 定理 1（0-形式积分即求值）

**动机**：Stokes 定理在 0 维要能退化为「微积分基本定理」$f(Q)-f(P)=\int_P^Qdf$。

> **定理**　对 0-形式 $f$ 与 0-单形 $(P)$，$\int_{(P)}f=f(P)$；且
> $$
> f(Q)-f(P)=\int_{(P,Q)}df .
> $$

**证明**：

**第一步：定义。** $\int_{(P)}f:=f(P)$。

**第二步：1 维 Stokes。** 取链 $(P,Q)$，$\partial(P,Q)=(Q)-(P)$。由 Stokes，

$$
f(Q)-f(P)=\int_{\partial(P,Q)}f=\int_{(P,Q)}df .
$$

**第三步：读法。** 这是 Stokes 定理的 $p=0$ 特例。$\square$

### 习题 8.1.1　0-形式积分

**题目**：说明 0-形式在 0-单形上的积分就是求值，并写出 1 维基本定理。

**解答**：见定理 1。$\square$

### 习题 8.1.4　二维分部积分

**题目**：$D\subset\mathbb{R}^2$ 有光滑边界，$f,g$ 光滑。证明 $\int_D f g_x\,dx\,dy=\oint_{\partial D}fg\,dy-\int_D f_xg\,dx\,dy$。

**解答**：

**第一步：外微分。**

$$
d(fg\,dy)=d(fg)\wedge dy=(f_xg+fg_x)dx\wedge dy .
$$

**第二步：Stokes。**

$$
\oint_{\partial D}fg\,dy=\int_Dd(fg\,dy)=\int_D(f_xg+fg_x)dx\,dy .
$$

**第三步：移项。** 得所求。$\square$

> **含义**：分部积分 = Leibniz + Stokes，不是独立技巧。

### 例（三个维度的 Stokes 对照）

**0 维**：$f(1,1)-f(0,0)=\int_{(0,0)\to(1,1)}df$。取 $f=x^2+y^2$，$df=2x\,dx+2y\,dy$，沿对角线 $t\mapsto(t,t)$：

$$
\int_0^1(2t+2t)dt=2=f(1,1)-f(0,0)\ ✓
$$

**1 维（Green）**：$\oint_{\partial D}x\,dy=\iint_Ddx\wedge dy$。单位圆盘：左边 $\pi$，右边 $\pi$ ✓。

**2 维（Gauss）**：$\oint_{\partial B}*\tilde V=\int_Bd(*\tilde V)$。单位球、$V=(x,y,z)$：左边 $4\pi$，右边 $3\cdot\frac{4\pi}{3}=4\pi$ ✓。

| 维数 | 定理 | 形式 |
|---|---|---|
| 0 | 微积分基本定理 | $f(Q)-f(P)=\int df$ |
| 1 | Green | $\oint=\iint d\omega$ |
| 2 | Gauss | $\oint_{\partial D}*\tilde V=\int_D\operatorname{div}V$ |

**读法**：三条定理不是三个公式，而是同一个 $\int_{\partial c}\omega=\int_c d\omega$ 在 $p=0,1,2$ 的展开。

> **顺序提示**：本例只是预览，只用到第 7 章的 Stokes 定理；Green 与 Gauss 的正式陈述分别在 §4 与 §2，证明也在那里给出。

## 2. 散度与 Gauss 定理

### 2.1 散度的形式定义

> **定义**：$\operatorname{div}V:=*d(*\tilde V)$。

**为什么是这个式子**：$*\tilde V$ 是「通量形式」；$d$ 给出「源密度」（$n$-形式）；再用 $*$ 变回函数。

**坐标核对（笛卡尔）**：$\tilde V=V_xdx+V_ydy+V_zdz$，

$$
*\tilde V=V_xdy\wedge dz+V_ydz\wedge dx+V_zdx\wedge dy,
$$

$$
d(*\tilde V)=(V_{x,x}+V_{y,y}+V_{z,z})dx\wedge dy\wedge dz,
$$

故 $\operatorname{div}V=V_{x,x}+V_{y,y}+V_{z,z}$。

### 定理 2（Gauss）

**动机**：要把「闭曲面上的通量」换成「体积分」，否则无法用源密度局部判断。

> **定理**　设 $D$ 是定向黎曼流形中的区域，$\partial D$ 光滑，则
> $$
> \int_D\operatorname{div}V\,\omega_g=\int_{\partial D}*\tilde V .
> $$

**条件**：$V$ 光滑；$D$ 紧致、边界分片光滑。

**证明**：

**第一步：左边改写。**

$$
\operatorname{div}V\,\omega_g=*d(*\tilde V)\,\omega_g=d(*\tilde V)
$$

（因为 $*1=\omega_g$ 且 $**$ 在相应次数上为 $1$）。

**第二步：Stokes。**

$$
\int_Dd(*\tilde V)=\int_{\partial D}*\tilde V .
$$

$\square$

**算例（单位球）**：$V=x\partial_x+y\partial_y+z\partial_z$。$\operatorname{div}V=3$，体积分 $=3\cdot\frac{4\pi}3=4\pi$；球面上 $V\cdot n=1$，通量 $=4\pi$ ✓。

**常见错误**：把 $*\tilde V$ 与 $\tilde V$ 混用。通量是 $(n-1)$-形式，不是 1-形式。

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 290" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <ellipse cx="220" cy="150" rx="130" ry="90" fill="#f7fbff" stroke="#31708e" stroke-width="1.8"/>
  <circle cx="220" cy="150" r="14" fill="#c0553d"/>
  <text x="220" y="155" text-anchor="middle" font-size="11" fill="#fff">源</text>
  <g stroke="#c77700" stroke-width="2" marker-end="url(#gs3)">
    <line x1="220" y1="120" x2="220" y2="78"/>
    <line x1="220" y1="180" x2="220" y2="222"/>
    <line x1="180" y1="150" x2="138" y2="150"/>
    <line x1="260" y1="150" x2="302" y2="150"/>
    <line x1="193" y1="123" x2="163" y2="93"/>
    <line x1="247" y1="177" x2="277" y2="207"/>
  </g>
  <text x="220" y="268" text-anchor="middle" font-size="13" fill="#444">闭曲面 ∂D 上的通量 = 内部散度的积分</text>
  <text x="500" y="120" font-size="13" fill="#444">∮∂D V·dS = ∫D div V dV</text>
  <text x="500" y="150" font-size="12" fill="#777">「源」产生向外通量</text>
  <text x="500" y="178" font-size="12" fill="#777">散度 = 单位体积净流出</text>
  <defs>
    <marker id="gs3" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#c77700"/></marker>
  </defs>
</svg>
</div>

> **图 8-1**　散度的几何：内部有源（红点），闭曲面上通量向外；通量总量等于「源强度 × 体积」。

### 例（点电荷的高斯定律）

设在原点有电荷 $Q$，电场

$$
\mathbf E=\frac{Q}{4\pi r^2}\,\partial_r .
$$

**第一步：散度。** 由习题 8.2.5，$f=Q/(4\pi r^2)$，

$$
\operatorname{div}\mathbf E=\frac1{r^2}\frac{d}{dr}\Big(r^2\cdot\frac{Q}{4\pi r^2}\Big)=0
\qquad(r\ne0).
$$

**第二步：通量。** 半径 $R$ 的球面上，

$$
\oint_{S_R}\mathbf E\cdot d\mathbf S=4\pi R^2\cdot\frac{Q}{4\pi R^2}=Q .
$$

**第三步：与 Gauss 对照。** 若把电荷包在内部，$\int_D\operatorname{div}\mathbf E$ 看似为零，却得到通量 $Q$——矛盾。原因：$\operatorname{div}\mathbf E$ 在原点是一个 **δ 函数**，不在普通函数范围内。

**第四步：球壳。** 若 $a<R<b$ 且电荷在原点，球壳 $D_{a,b}$ 内无电荷；内外通量都等于 $Q$，差为零，与 $\operatorname{div}\mathbf E=0$ 一致。

**读法**：Gauss 定理对「有奇点的场」仍成立，但要把奇点单独处理（挖去小球再取极限）。**这就是第 9 章「洞」的物理版本。**

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 270" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <circle cx="240" cy="130" r="90" fill="#f7fbff" stroke="#31708e" stroke-width="1.8"/>
  <circle cx="240" cy="130" r="5" fill="#c0392b"/>
  <text x="240" y="118" text-anchor="middle" font-size="12" fill="#c0392b">Q</text>
  <g stroke="#c77700" stroke-width="1.8" marker-end="url(#gs4)">
    <line x1="240" y1="115" x2="240" y2="55"/>
    <line x1="240" y1="145" x2="240" y2="205"/>
    <line x1="225" y1="130" x2="165" y2="130"/>
    <line x1="255" y1="130" x2="315" y2="130"/>
  </g>
  <text x="240" y="258" text-anchor="middle" font-size="13" fill="#444">通量 = Q，与球半径无关</text>
  <text x="470" y="110" font-size="13" fill="#444">E = Q/(4πr²) ∂ᵣ</text>
  <text x="470" y="138" font-size="13" fill="#444">div E = 0（r ≠ 0）</text>
  <text x="470" y="166" font-size="12" fill="#777">原点处是 δ 源</text>
  <defs>
    <marker id="gs4" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#c77700"/></marker>
  </defs>
</svg>
</div>

> **图 8-2**　点电荷的高斯定律：任意半径球面的通量都是 $Q$；球壳内外通量相等，故壳内「看起来无源」。**源集中在原点，是 δ 函数，不是普通散度。**

### 例（半球通量）

取上半球 $S^2_+$ 与 $V=z\partial_z$。

**第一步：散度。** $\operatorname{div}V=1$。

**第二步：半球的直接计算。** 在单位球面上 $V\cdot n=z^2=\cos^2\vartheta$，故

$$
\int_{S^2_+}V\cdot dS=\int_0^{2\pi}\!\!\int_0^{\pi/2}\cos^2\vartheta\sin\vartheta\,d\vartheta\,d\varphi
=2\pi\cdot\frac13=\frac{2\pi}{3}.
$$

**第三步：用 Gauss 核对。** 上半球与圆盘围成半 ball $B_+$：

$$
\int_{B_+}\operatorname{div}V\,dV=\frac12\cdot\frac{4\pi}{3}=\frac{2\pi}{3}.
$$

圆盘上 $V=0$（因为 $z=0$），故边界通量全来自半球 ✓。$\square$

### 定理 3（不可压缩 ⇔ 保体积）

**动机**：流体力学说「不可压缩」；几何上它到底是什么意思？定理给出三种等价说法。

> **定理**　设 $\Phi_t$ 是 $V$ 的流，$D(t)=\Phi_t(D)$。则
> $$
> \operatorname{vol}D(t)=\operatorname{vol}D\ \forall t
> \iff \operatorname{div}V=0 .
> $$

**证明**：

**第一步：体积的导数。** 由第 4 章，$\dfrac{d}{dt}\operatorname{vol}D(t)=\int_D\operatorname{div}V\,\omega_g$。

**第二步：等价性。** 右边对一切 $D$ 为零 ⇔ 被积函数处处为零。

**第三步：读法。** $\operatorname{div}V=0$ 叫**无散**或**不可压缩**。$\square$

### 例题（立方体通量）

$V=(x^2,y^2,z^2)$，$D=[0,1]^3$。$\operatorname{div}V=2(x+y+z)$，

$$
\int_D\operatorname{div}V\,dV=2\cdot3\cdot\frac12=3 .
$$

面积分：每个「迎面」贡献 $1$，共 $3$ ✓。

### 习题 8.2.1　Gauss 定理（完整）

**题目**：证明 $\int_D\operatorname{div}V\,\omega_g=\int_{\partial D}*\tilde V$。

**解答**：即定理 2。要点：

**第一步：** $\operatorname{div}V\omega_g=d(*\tilde V)$；

**第二步：** 对 $(n-1)$-形式 $*\tilde V$ 用 Stokes。$\square$

### 习题 8.2.3　保体积（完整）

**题目**：证明 $\operatorname{vol}D(t)$ 恒定 ⇔ $\operatorname{div}V=0$。

**解答**：见定理 3；关键是把体积导数写成 $\int_D\operatorname{div}V$，再用「对一切 $D$ 为零」。$\square$

### 习题 8.2.6　球壳通量（完整）

**题目**：$V=f(r)\partial_r$，$D_{a,b}=\{a\le r\le b\}$。证明

$$
\int_{\partial D_{a,b}}*\tilde V=4\pi\big(b^2f(b)-a^2f(a)\big).
$$

**解答**：

**第一步：内球面。** 外法向 $-\partial_r$，贡献 $-4\pi a^2f(a)$。

**第二步：外球面。** 外法向 $+\partial_r$，贡献 $+4\pi b^2f(b)$。

**第三步：相加。** 得所求。

**第四步：特例 $f=1/r^2$。** 通量为零，而 $\operatorname{div}V=0$（$r\ne0$）——点电荷场正是此情形。$\square$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 270" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <circle cx="250" cy="135" r="100" fill="none" stroke="#31708e" stroke-width="1.8"/>
  <circle cx="250" cy="135" r="55" fill="none" stroke="#c77700" stroke-width="1.8"/>
  <circle cx="250" cy="135" r="3" fill="#c0392b"/>
  <text x="250" y="128" text-anchor="middle" font-size="11" fill="#c0392b">0</text>
  <text x="250" y="60" font-size="12" fill="#31708e">r = b</text>
  <text x="250" y="88" font-size="12" fill="#c77700">r = a</text>
  <text x="250" y="262" text-anchor="middle" font-size="13" fill="#444">球壳层：内表面流入、外表面流出</text>
  <text x="470" y="120" font-size="13" fill="#444">通量差 = 4π(b²f(b) − a²f(a))</text>
  <text x="470" y="148" font-size="12" fill="#777">f = 1/r² 时差为零：壳内无源</text>
</svg>
</div>

> **图 8-3**　球壳层：内表面法向朝里、外表面法向朝外，两个通量相减。**$f=1/r^2$ 时两者相等，正是「点电荷在原点」的高斯定律。**

### 习题 8.2.5　径向场的散度与通量

**题目**：$V=f(r)\partial_r$。证明

$$
\operatorname{div}V=\frac1{r^2}\frac{d}{dr}\big(r^2f(r)\big),\qquad
\int_{S_r}*\tilde V=4\pi r^2f(r).
$$

**解答**：

**第一步：通量形式。** $\tilde V=f\,dr$，$*\tilde V=f\,r^2\sin\vartheta\,d\vartheta\wedge d\varphi$。

**第二步：面积分。** 得 $4\pi r^2f(r)$。

**第三步：散度。** 对球 $B_r$ 用 Gauss：

$$
\int_{B_r}\operatorname{div}V\,\omega=4\pi r^2f(r).
$$

对 $r$ 求导并除以 $4\pi r^2$：

$$
\operatorname{div}V=\frac1{r^2}\frac{d}{dr}\big(r^2f\big).
$$

**第四步：核对。** $f=1/r^2$ 时散度为零；$f=r$ 时为 $3$。$\square$

### 习题 8.2.9　流体力学的连续性方程

**题目**：设 $\rho$ 是密度、$V$ 是速度。证明质量守恒可写成

$$
\partial_t\rho+\operatorname{div}(\rho V)=0 .
$$

**解答**：

**第一步：任意区域的质量。**

$$
M(t)=\int_{D(t)}\rho\,\omega .
$$

**第二步：求导。** 用第 4 章的体积导数（带密度）：

$$
\frac{dM}{dt}=\int_D\big(\partial_t\rho+\operatorname{div}(\rho V)\big)\omega .
$$

**第三步：守恒。** 对一切 $D$，$dM/dt=0$，故被积函数为零。$\square$

> **读法**：$\operatorname{div}(\rho V)$ 是「质量通量的散度」；方程说「密度的增加 = 流入的质量」。

### 例（球坐标验证 Gauss）

取 $V=r^2\partial_r$。

**第一步：散度。** 由习题 8.2.5，

$$
\operatorname{div}V=\frac1{r^2}\frac{d}{dr}(r^2\cdot r^2)=\frac1{r^2}\cdot4r^3=4r .
$$

**第二步：体积分。** 半径 $R$ 的球：

$$
\int_{B_R}4r\,\omega=\int_0^R4r\cdot4\pi r^2\,dr=16\pi\cdot\frac{R^4}{4}=4\pi R^4 .
$$

**第三步：面积分。** 球面上 $V\cdot n=R^2$，面积 $4\pi R^2$，故通量 $=4\pi R^4$。

**第四步：核对。** 两边相等 ✓。**这个例子说明：散度里的 $1/r^2$ 因子与球面积的 $4\pi r^2$ 正好配套。** $\square$

### 习题 8.2.4　单位球的通量

**题目**：$V=(x,y,z)$，$D$ 是单位球。用两种方法算通量。

**解答**：

**体积分**：$\operatorname{div}V=3$，$\int_D3\,dV=3\cdot\frac{4\pi}{3}=4\pi$。

**面积分**：球面上 $V\cdot n=1$，面积 $4\pi$，故 $4\pi$ ✓。$\square$

### 例（柱坐标下的 Gauss）

取 $V=r\partial_r$（柱坐标），$D$ 是半径 $R$、高 $h$ 的圆柱。

**第一步：散度。** 柱坐标 $\operatorname{div}V=\frac1r\partial_r(r\cdot r)=2$。

**第二步：体积分。** $\int_D2\,dV=2\cdot\pi R^2h=2\pi R^2h$。

**第三步：面积分。** 侧面上 $V\cdot n=R$，侧面积 $2\pi Rh$，贡献 $2\pi R^2h$；上下底面 $V\cdot n=0$。合计 $2\pi R^2h$ ✓。

**读法**：柱坐标的 $1/r$ 因子与侧面积的 $2\pi R$ 配套；这是「散度公式必须用对坐标」的例证。$\square$

### 例（阿基米德浮力）

设流体压强 $p=p_0-\rho gz$，物体占区域 $D$，表面法向朝外。

**第一步：总压力。** 表面力 $\mathbf F=-\oint_{\partial D}p\,n\,dS$。

**第二步：用 Gauss（分量形式）。** $\oint p n_i\,dS=\int_D\partial_ip\,dV$。

**第三步：代入压强。** $\partial_xp=\partial_yp=0$，$\partial_zp=-\rho g$，故

$$
F_z=-\int_D(-\rho g)dV=\rho g\,\operatorname{Vol}(D).
$$

**第四步：结论。** 浮力等于排开流体的重量——阿基米德原理就是 Gauss 定理。$\square$

### 例（热传导与散度）

设热流 $\mathbf q=-k\nabla T$。

**第一步：能量守恒。** 任意区域 $D$ 内热量的变化率等于流入通量：

$$
\int_D\rho c\,\partial_tT\,dV=-\oint_{\partial D}\mathbf q\cdot d\mathbf S .
$$

**第二步：Gauss。** 右边 $=-\int_D\operatorname{div}\mathbf q\,dV$。

**第三步：对一切 $D$ 成立。**

$$
\rho c\,\partial_tT=-\operatorname{div}\mathbf q=\operatorname{div}(k\nabla T)=k\Delta T .
$$

**第四步：读法。** 热方程 $\partial_tT=\alpha\Delta T$ 是「守恒律 + Gauss + 本构关系」的三步产物。$\square$

## 3. 余微分与 Laplace–de Rham 算子

### 3.1 定义

$$
\delta:=(-1)^{np+n+1}*d*:\Omega^p\to\Omega^{p-1},\qquad
\Delta:=-(d\delta+\delta d).
$$

**直观**：$\delta$ 是 $d$ 的伴随。在无边紧流形上，

$$
\int_M\langle d\alpha,\beta\rangle\,\omega_g=\int_M\langle\alpha,\delta\beta\rangle\,\omega_g .
$$

**为什么需要它**：$d$ 升次，$\delta$ 降次；两者配合得到保持次数的 $\Delta$，才能谈「调和形式」与 Hodge 分解。

### 定理 4（$\delta^2=0$）

**动机**：$d^2=0$ 使上同调有定义；$\delta^2=0$ 使「余上同调」也有定义，并保证 $\Delta$ 是二阶算子。

> **定理**　$\delta^2=0$。

**证明**：

**第一步：写出复合。**

$$
\delta^2\propto *d**d* .
$$

**第二步：$**$ 是数乘。** 在 $p$-形式上 $**=\pm1$，可移到一边：

$$
\delta^2\propto *d^2* .
$$

**第三步：用 $d^2=0$。** 故 $\delta^2=0$。$\square$

### 例（余微分在 1-形式上的计算）

在 $\mathbb{R}^3$ 中，$\delta=(-1)^{3+3+1}*d*=-*d*$。

**例 1**：$\alpha=x\,dx$。

**第一步：$*\alpha$。** $*dx=dy\wedge dz$，故 $*\alpha=x\,dy\wedge dz$。

**第二步：$d$。** $d(x\,dy\wedge dz)=dx\wedge dy\wedge dz=\omega$。

**第三步：$*$ 与符号。** $*\omega=1$，故 $\delta\alpha=-1$。

**核对**：$\alpha$ 对应向量 $V=(x,0,0)$，$\operatorname{div}V=1$；$\delta\alpha=-\operatorname{div}V=-1$ ✓。

**例 2**：$\alpha=x\,dy$。

**第一步：$*\alpha$。** $*dy=dz\wedge dx$，故 $*\alpha=x\,dz\wedge dx$。

**第二步：$d$。** $d(x\,dz\wedge dx)=dx\wedge dz\wedge dx=0$。

**第三步：结论。** $\delta\alpha=0$。

**核对**：对应 $V=(0,x,0)$，$\operatorname{div}V=0$ ✓。

> **一般公式**：对 1-形式 $\alpha=\alpha_idx^i$，$\delta\alpha=-\operatorname{div}V$，其中 $V=\alpha^\sharp$。所以 $\delta$ 是「散度的形式版本」。

### 习题 8.3.5　$\delta$ 的分量公式

**题目**：在 $\mathbb{R}^3$ 笛卡尔坐标中，证明对 $\alpha=\alpha_idx^i$，

$$
\delta\alpha=-\big(\partial_x\alpha_x+\partial_y\alpha_y+\partial_z\alpha_z\big).
$$

**解答**：

**第一步：$*\alpha$。**

$$
*\alpha=\alpha_xdy\wedge dz+\alpha_ydz\wedge dx+\alpha_zdx\wedge dy .
$$

**第二步：$d$。** 只有「系数对本方向求导」的项存活：

$$
d(*\alpha)=(\partial_x\alpha_x+\partial_y\alpha_y+\partial_z\alpha_z)dx\wedge dy\wedge dz .
$$

**第三步：再取 $*$。** 得散度；乘符号 $-1$（$\delta=-*d*$）即得。$\square$

### 例（平面上的调和函数）

取 $f=\ln r$（$r=\sqrt{x^2+y^2}$），定义域 $\mathbb{R}^2\setminus\{0\}$。

**第一步：极坐标 Laplace。** 由 $\Delta f=\frac1r\partial_r(r\partial_rf)$：

$$
\partial_rf=\frac1r,\qquad r\partial_rf=1,\qquad \partial_r(1)=0 .
$$

故 $\Delta f=0$。

**第二步：几何意义。** $\ln r$ 是「二维点电荷势」；它在原点外调和。$\Delta f=0$ 说明「梯度的散度为零」——通量在任意包围原点的圆上都相等：

$$
\oint_{S_r}\partial_rf\,ds=\frac1r\cdot2\pi r=2\pi .
$$

**第三步：与三维对比。** 三维的 $1/r$ 对应二维的 $\ln r$；两者的通量都与 $r$ 无关，这是「高斯定律与维度无关」的体现。$\square$

### 习题 8.3.4　$\Delta$ 在函数上就是普通 Laplacian

**题目**：对 $f=x^2y$，用 $\Delta f=\operatorname{div}\nabla f$ 计算 $\Delta f$。

**解答**：

**第一步：梯度。** $\nabla f=(2xy,x^2,0)$。

**第二步：散度。** $\operatorname{div}(2xy,x^2,0)=2y+0+0=2y$。

**第三步：直接算。** $f_{xx}=2y$、$f_{yy}=0$、$f_{zz}=0$，和也是 $2y$ ✓。

**结论**：两种算法一致；$\Delta$ 在 0-形式上没有额外项。$\square$

### 3.2 函数上的 Laplace 算子

对函数 $f$，$\delta f=0$，故 $\Delta f=-\delta df$。在 $\mathbb{R}^3$ 笛卡尔坐标下 $\delta df=-\operatorname{div}\nabla f$，于是

$$
\Delta f=\operatorname{div}\nabla f=f_{,xx}+f_{,yy}+f_{,zz}.
$$

**读法**：$\Delta f$ 是「梯度的散度」，衡量某点的值比周围平均高还是低。


### 习题 8.3.12　$\delta$ 幂零

**题目**：证明 $\delta^2=0$。

**解答**：即定理 4：$\delta^2\propto *d^2*=0$。$\square$

## 4. Green 恒等式

### 定理 5（Green 第一恒等式）

**动机**：高维分部积分。它是椭圆方程理论（唯一性、能量估计）的入口。

> **定理**　设 $(M,g,o)$ 定向黎曼，$D$ 边界光滑，$u,v$ 光滑。则
> $$
> \int_D\big(u\Delta v+\langle du,dv\rangle\big)\omega_g
> =\int_{\partial D}u\,\partial_nv\,\omega_{g|_{\partial D}} .
> $$

**条件**：$D$ 紧致、边界分片光滑；$u,v$ 在 $\bar D$ 上光滑。

**证明**：

**第一步：散度公式。**

$$
\operatorname{div}(u\nabla v)=u\operatorname{div}\nabla v+\langle\nabla u,\nabla v\rangle
=u\Delta v+\langle du,dv\rangle .
$$

**第二步：对 $u\nabla v$ 用 Gauss。**

$$
\int_D\operatorname{div}(u\nabla v)\omega_g
=\int_{\partial D}(u\nabla v)\cdot n\,\omega_{g|_{\partial D}} .
$$

**第三步：法向分量。** $(u\nabla v)\cdot n=u\,\partial_nv$。

**第四步：合并。** 得所求。$\square$

**算例（单位圆盘）**：$u=v=r^2$。$\Delta v=4$，$\langle du,dv\rangle=4r^2$，故左边

$$
\int_0^{2\pi}\!\!\int_0^1(4r^2+4r^2)r\,dr\,d\varphi=8\cdot2\pi\cdot\frac14=4\pi .
$$

右边：在 $r=1$ 上 $\partial_nv=2$，$u=1$，故 $2\cdot2\pi=4\pi$ ✓。

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 280" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <ellipse cx="200" cy="150" rx="130" ry="85" fill="#f7fbff" stroke="#31708e" stroke-width="1.8"/>
  <text x="200" y="154" text-anchor="middle" font-size="15" fill="#2b4a66">D</text>
  <line x1="200" y1="150" x2="200" y2="70" stroke="#c77700" stroke-width="2.2" marker-end="url(#gr2)"/>
  <text x="208" y="76" font-size="13" fill="#c77700">u∇v</text>
  <text x="330" y="120" font-size="13" fill="#444">∫∂D u ∂ₙv</text>
  <text x="330" y="148" font-size="13" fill="#444">= ∫D (uΔv + ⟨du,dv⟩)</text>
  <text x="330" y="176" font-size="12" fill="#777">「分部积分」的流形版本</text>
  <text x="200" y="268" text-anchor="middle" font-size="12" fill="#555">边界上的法向导数 × u = 内部的「拉普拉斯 + 一阶项」</text>
  <defs>
    <marker id="gr2" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#c77700"/></marker>
  </defs>
</svg>
</div>

> **图 8-4**　Green 恒等式：对 $u\nabla v$ 用 Gauss，左边是边界通量 $u\partial_nv$，右边是内部 $\operatorname{div}(u\nabla v)$。

### 定理 6（Poisson 解的唯一性）

**动机**：如果解不唯一，数值解就不可信；这条定理是椭圆方程数值方法的理论基础。

> **定理**　设 $D$ 紧致，$u$ 满足 $\Delta u=0$ 于 $D$、$u|_{\partial D}=0$，则 $u\equiv0$。

**证明**：

**第一步：Green 取 $u=v$。**

$$
\int_D(u\Delta u+|du|^2)\omega=\int_{\partial D}u\,\partial_nu\,\omega .
$$

**第二步：逐项消去。** $u\Delta u=0$，$u|_{\partial D}=0$，故 $\int_D|du|^2\omega=0$。

**第三步：正定性。** $|du|^2\ge0$，积分为零 ⇒ $du=0$ ⇒ $u$ 常数；边界为零 ⇒ $u\equiv0$。$\square$

### 习题 8.4.1　Green 恒等式（完整）

**题目**：证明定理 5。

**解答**：即定理 5 的四步；核心是 $\operatorname{div}(u\nabla v)=u\Delta v+\langle du,dv\rangle$ 与 Gauss。$\square$

### 习题 8.4.3　唯一性（完整）

**题目**：证明定理 6。

**解答**：即定理 6；核心是取 $u=v$ 后 $u\Delta u=0$、边界项为零，得 $\int|du|^2=0$。$\square$

### 例（Dirichlet 能量最小）

设 $u$ 在 $D$ 内调和（$\Delta u=0$）、在边界取给定值 $g$。定义能量

$$
E(v):=\int_D|dv|^2\,\omega .
$$

**第一步：取任意 $v$，$v|_{\partial D}=g$。** 令 $w:=v-u$，则 $w|_{\partial D}=0$。

**第二步：展开能量。**

$$
E(v)=\int_D|du+dw|^2=E(u)+2\int_D\langle du,dw\rangle+E(w).
$$

**第三步：交叉项为零。** 由 Green 恒等式（取 $u$ 与 $w$）：

$$
\int_D\big(w\Delta u+\langle du,dw\rangle\big)=\int_{\partial D}w\,\partial_nu=0,
$$

因为 $\Delta u=0$、$w|_{\partial D}=0$。故交叉项 $=0$。

**第四步：结论。** $E(v)=E(u)+E(w)\ge E(u)$，等号仅当 $v=u$。**调和函数是 Dirichlet 能量的唯一极小元。** $\square$

## 5. $E^3$ 中的向量分析

### 5.1 字典

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 260" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <rect x="30" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="85" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω⁰</text>
  <text x="85" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">函数</text>
  <rect x="200" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="255" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω¹</text>
  <text x="255" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">旋度型</text>
  <rect x="370" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="425" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω²</text>
  <text x="425" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">通量型</text>
  <rect x="540" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="595" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω³</text>
  <text x="595" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">密度</text>
  <line x1="144" y1="117" x2="194" y2="117" stroke="#555" stroke-width="1.8" marker-end="url(#va2)"/>
  <line x1="314" y1="117" x2="364" y2="117" stroke="#555" stroke-width="1.8" marker-end="url(#va2)"/>
  <line x1="484" y1="117" x2="534" y2="117" stroke="#555" stroke-width="1.8" marker-end="url(#va2)"/>
  <text x="169" y="108" text-anchor="middle" font-size="11" fill="#31708e">grad</text>
  <text x="339" y="108" text-anchor="middle" font-size="11" fill="#31708e">curl</text>
  <text x="509" y="108" text-anchor="middle" font-size="11" fill="#31708e">div</text>
  <text x="350" y="196" text-anchor="middle" font-size="13" fill="#444">每一步都是 d；d²=0 就是 curl∘grad=0、div∘curl=0</text>
  <text x="350" y="224" text-anchor="middle" font-size="12" fill="#777">度规只用来把向量与形式互相翻译（♭/♯）</text>
  <defs>
    <marker id="va2" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#555"/></marker>
  </defs>
</svg>
</div>

> **图 8-5**　向量分析三件套是同一个 $d$。**$d^2=0$ 就是「梯度的旋度为零」「旋度的散度为零」。**

### 习题 8.5.6　三个积分定理

**题目**：写出并证明 $E^3$ 中的 Gauss、Stokes、Green，说明它们同源。

**解答**：

**（i）Gauss**：定理 2。

**（ii）Stokes**：$\oint_{\partial S}\mathbf V\cdot d\boldsymbol\ell=\int_S(\nabla\times\mathbf V)\cdot d\mathbf S$。把 $\tilde V$ 当 1-形式，$d\tilde V$ 为 2-形式，用 Hodge 星翻译。

**（iii）Green**：定理 5 的二维情形。

**统一**：都是 $\int_{\partial c}\omega=\int_c d\omega$，只是 $\omega$ 的阶数不同。$\square$

### 习题 8.5.9　Lamé 系数

**题目**：求笛卡尔、柱、球坐标的 Lamé 系数 $h_i=\sqrt{g_{ii}}$。

**解答**：

**笛卡尔**：$g=\operatorname{diag}(1,1,1)$，$h=(1,1,1)$。

**柱坐标** $(r,\varphi,z)$：$g=\operatorname{diag}(1,r^2,1)$，$h=(1,r,1)$。

**球坐标** $(r,\vartheta,\varphi)$：$g=\operatorname{diag}(1,r^2,r^2\sin^2\vartheta)$，$h=(1,r,r\sin\vartheta)$。

**用途**：梯度 $\nabla f=\sum\frac1{h_i}\partial_if\,\hat e_i$；散度 $\operatorname{div}V=\frac1{h_1h_2h_3}\sum\partial_i(V^ih_jh_k)$。$\square$

### 习题 8.5.12　球坐标 Laplace

**题目**：写出 $\Delta f$ 的球坐标表达式。

**解答**：

**第一步：梯度。** $\nabla f=\partial_rf\,\partial_r+\frac1{r^2}\partial_\vartheta f\,\partial_\vartheta+\frac1{r^2\sin^2\vartheta}\partial_\varphi f\,\partial_\varphi$。

**第二步：散度。** $\sqrt g=r^2\sin\vartheta$，用 $\operatorname{div}V=\frac1{\sqrt g}\partial_i(\sqrt gV^i)$：

$$
\Delta f=\frac1{r^2}\partial_r(r^2\partial_rf)
+\frac1{r^2\sin\vartheta}\partial_\vartheta(\sin\vartheta\,\partial_\vartheta f)
+\frac1{r^2\sin^2\vartheta}\partial_\varphi^2f .
$$

$\square$

### 例（柱坐标下的向量分析）

柱坐标 $(r,\varphi,z)$ 的 Lamé 系数是 $h=(1,r,1)$。

**第一步：梯度。**

$$
\nabla f=\partial_rf\,\hat e_r+\frac1r\partial_\varphi f\,\hat e_\varphi+\partial_zf\,\hat e_z .
$$

**第二步：散度。** 用 $\operatorname{div}V=\frac1{h_1h_2h_3}\sum\partial_i(V^ih_jh_k)$：

$$
\operatorname{div}V=\frac1r\partial_r(rV^r)+\frac1r\partial_\varphi V^\varphi+\partial_zV^z .
$$

**第三步：Laplace。**

$$
\Delta f=\frac1r\partial_r(r\partial_rf)+\frac1{r^2}\partial_\varphi^2f+\partial_z^2f .
$$

**数值核对**：$f=r^2$。$\Delta f=\frac1r\partial_r(r\cdot2r)=4$；与笛卡尔下 $\Delta(x^2+y^2)=4$ 一致 ✓。

**读法**：$\frac1r$ 与 $r$ 因子全部来自 $h_2=r$；忘记它们是最常见的错误。$\square$

### 习题 8.5.11　三种坐标的显式公式

**题目**：写出笛卡尔、柱、球坐标下的梯度与散度。

**解答**：

**笛卡尔**：$\nabla f=(\partial_xf,\partial_yf,\partial_zf)$；$\operatorname{div}V=\partial_xV^x+\partial_yV^y+\partial_zV^z$。

**柱**：见上例。

**球**：

$$
\nabla f=\partial_rf\,\hat e_r+\frac1r\partial_\vartheta f\,\hat e_\vartheta+\frac1{r\sin\vartheta}\partial_\varphi f\,\hat e_\varphi,
$$

$$
\operatorname{div}V=\frac1{r^2}\partial_r(r^2V^r)+\frac1{r\sin\vartheta}\partial_\vartheta(\sin\vartheta\,V^\vartheta)+\frac1{r\sin\vartheta}\partial_\varphi V^\varphi .
$$

**核对**：$V=r\partial_r$ 时球坐标散度为 $\frac1{r^2}\partial_r(r^3)=3$ ✓。$\square$


### 5.2 电磁学的形式版本

在四维时空中，令 $F=\frac12F_{\mu\nu}dx^\mu\wedge dx^\nu$，$J=J_\mu dx^\mu$。

**第一步：齐次方程。**

$$
dF=0 .
$$

展开后给出「无磁单极」与法拉第定律（第 6 章例 4 已算过两个分量）。

**第二步：非齐次方程。**

$$
d{*}F=J .
$$

展开后给出高斯定律与安培–麦克斯韦定律。

**第三步：为什么用形式。** 四个方程压成两行；换坐标时自动保持形式；积分形式（Gauss、Faraday）直接由 Stokes 得到。

**第四步：规范势。** 局部上 $F=dA$（因为 $dF=0$ 且局部可缩）；$A$ 就是电磁势。**规范变换 $A\to A+d\chi$ 不改变 $F$**，这就是规范不变性的几何来源。

### 例（Maxwell 方程的两行形式）

**第一步：场强。** $F=-E_i\,dt\wedge dx^i+\frac12\epsilon_{ijk}B_k\,dx^i\wedge dx^j$。

**第二步：齐次。** $dF=0$ 给出 $\nabla\cdot B=0$ 与 $\partial_tB+\nabla\times E=0$。

**第三步：非齐次。** $d{*}F=J$ 给出 $\nabla\cdot E=\rho$ 与 $\partial_tE-\nabla\times B=-J$（取单位制）。

**第四步：积分形式。** 对 $d{*}F=J$ 用 Stokes：

$$
\oint_{\partial D}{*}F=\int_DJ .
$$

左边是电通量，右边是电荷——这就是高斯定律。**微分形式与积分形式只差一次 Stokes。** $\square$

### 习题 8.5.8　Gauss 的积分形式

**题目**：由 $d{*}F=J$ 推出 $\oint_{\partial D}E\cdot dS=Q_D$。

**解答**：

**第一步：Stokes。** $\int_Dd{*}F=\int_{\partial D}{*}F$。

**第二步：识别。** $*F$ 是 $(E,B)$ 的通量 2-形式；其边界积分就是电通量。

**第三步：右侧。** $\int_DJ=Q_D$。故电通量等于内部电荷。$\square$

## 6. 复变量：Cauchy 定理

### 定理 7（Cauchy）

**动机**：复分析的核心定理；用形式语言，它只是「$f\,dz$ 闭 + Stokes」。

> **定理**　设 $f$ 在 $D\subset\mathbb{C}$ 上全纯，则 $\oint_{\partial D}f\,dz=0$。

**条件**：$D$ 有分片光滑边界；$f$ 在 $\bar D$ 上全纯。

**证明**：

**第一步：复值 1-形式。** $dz=dx+i\,dy$，$f\,dz$ 是 $\mathbb{C}$-值 1-形式。

**第二步：算 $d$。** 用 $z=x+iy$、$\bar z=x-iy$：

$$
d(f\,dz)=\frac{\partial f}{\partial\bar z}\,d\bar z\wedge dz .
$$

**第三步：全纯。** $\partial f/\partial\bar z=0$，故 $d(f\,dz)=0$。

**第四步：Stokes。** $\oint_{\partial D}f\,dz=\int_Dd(f\,dz)=0$。$\square$

### 习题 8.6.5　Cauchy 定理（完整）

**题目**：$D\subset\mathbb{C}$ 带标准定向，$f$ 全纯。证明 $\oint_{\partial D}f\,dz=0$。

**解答**：

**第一步：实形式。** $z=x+iy$、$dz=dx+i\,dy$、$f=u+iv$：

$$
f\,dz=(u+iv)(dx+i\,dy)=(u\,dx-v\,dy)+i(v\,dx+u\,dy).
$$

**第二步：实部的外微分。**

$$
d(u\,dx-v\,dy)=-u_y\,dx\wedge dy-v_x\,dx\wedge dy=-(u_y+v_x)dx\wedge dy .
$$

**第三步：Cauchy–Riemann。** $u_x=v_y$、$u_y=-v_x$，故 $u_y+v_x=0$；实部的 $d$ 为零。

**第四步：虚部。** 同理 $d(v\,dx+u\,dy)=(v_x-u_y)dx\wedge dy=0$。

**第五步：Stokes。** $\oint_{\partial D}f\,dz=\int_D d(f\,dz)=0$。$\square$

> **含义**：Cauchy 定理 = Stokes + 全纯条件。它也解释了「洞」：在挖去奇点的区域上，$f\,dz$ 闭但不恰当（第 9 章）。

### 例（Cauchy 积分公式的来源）

设 $f$ 在圆盘 $D$ 上全纯，$a\in D$。考虑

$$
\omega=\frac{f(z)}{z-a}\,dz .
$$

**第一步：$\omega$ 在 $D\setminus\{a\}$ 上闭。** 由 $f$ 全纯与 $\frac1{z-a}$ 全纯，乘积全纯，故 $d\omega=0$。

**第二步：挖去小圆。** 在 $D\setminus\overline{B_\epsilon(a)}$ 上用 Stokes，内外边界积分相等。

**第三步：小圆上取极限。** $z=a+\epsilon e^{i\theta}$，$dz=i\epsilon e^{i\theta}d\theta$：

$$
\oint_{|z-a|=\epsilon}\frac{f(z)}{z-a}dz
=\int_0^{2\pi}f(a+\epsilon e^{i\theta})\,i\,d\theta
\longrightarrow 2\pi i\,f(a).
$$

**第四步：结论。**

$$
f(a)=\frac1{2\pi i}\oint_{\partial D}\frac{f(z)}{z-a}dz .
$$

**读法**：Cauchy 积分公式不是独立定理，而是「挖洞 + Stokes + 取极限」。洞里的奇点贡献 $2\pi i f(a)$。$\square$

### 例（留数定理）

设 $f$ 在 $a$ 附近有简单极点，$f(z)=\frac{g(z)}{z-a}$，$g$ 全纯。

**第一步：挖去小圆。** 在 $D\setminus\overline{B_\epsilon(a)}$ 上 $f$ 全纯，故

$$
\oint_{\partial D}f\,dz=\oint_{|z-a|=\epsilon}f\,dz .
$$

**第二步：小圆上展开。** $z=a+\epsilon e^{i\theta}$：

$$
\oint\frac{g(z)}{z-a}dz=\int_0^{2\pi}g(a+\epsilon e^{i\theta})i\,d\theta
\longrightarrow2\pi i\,g(a).
$$

**第三步：结论。**

$$
\oint_{\partial D}f\,dz=2\pi i\,\operatorname{Res}_{z=a}f .
$$

**读法**：留数定理 = Cauchy 定理 + 挖洞；洞里的奇点决定积分。$\square$

### 习题 8.6.6　$\oint dz/z$

**题目**：计算 $\oint_{|z|=1}\frac{dz}{z}$。

**解答**：

**第一步：参数化。** $z=e^{i\theta}$，$dz=ie^{i\theta}d\theta$。

**第二步：积分。**

$$
\int_0^{2\pi}\frac{ie^{i\theta}}{e^{i\theta}}d\theta=2\pi i .
$$

**第三步：与留数对照。** $\operatorname{Res}_{z=0}\frac1z=1$，故 $2\pi i\cdot1$ ✓。$\square$

## 7. 延伸话题：离散外微分与数值方法

**1. 有限元。** 把区域剖成单形，$p$-形式放在 $p$ 维单形上（自由度 = 单形数）；$d$ 就是「边界矩阵」。Stokes 定理变成矩阵恒等式，散度定理在离散层面严格成立。

**2. 离散外微分（DEC）。** 用链复形代替连续流形：$d$ 是关联矩阵，$*$ 是 Hodge 星矩阵。它保证「离散散度定理」无误差，比传统有限差分更保结构。

**3. 计算机图形学。** 网格上的法向、面积、体积都用 Hodge 星与楔积计算；「面元 ↔ 法向」就是 $*$。

**4. 规范场数值。** 格点规范理论把 $A$ 放在边上、$F$ 放在面上；Wilson 圈就是「沿闭合链的和」，Stokes 定理保证它与曲面积分一致。

### 习题 8.7.1　离散 Stokes

**题目**：设三角形网格中每个面 $f$ 的边界是三条边 $e_1,e_2,e_3$（定向相容）。证明「面上 $d\omega$ 的和 = 边界边的 $\omega$ 的和」，内部边相消。

**解答**：

**第一步：逐面 Stokes。** 每个面 $\int_fd\omega=\sum_{e\subset\partial f}\pm\int_e\omega$。

**第二步：求和。** 内部边被两个面共享，定向相反，贡献相消。

**第三步：结论。** 总和 = 外边界积分。$\square$

## 8. 收尾

### 8.1 三句话

1. **Gauss 定理 = Stokes + 散度定义**：$\int_D\operatorname{div}V\omega_g=\int_{\partial D}*\tilde V$。
2. **$\delta$ 是 $d$ 的伴随**，$\Delta=-(d\delta+\delta d)$；函数上 $\Delta f=\operatorname{div}\nabla f$。
3. **Green 是分部积分**；它给出唯一性；**Cauchy 是它在复平面的特例**。

### 8.2 公式速查

| 对象 | 公式 | 备注 |
|---|---|---|
| 散度 | $\operatorname{div}V=*d(*\tilde V)$ | 形式定义 |
| Gauss | $\int_D\operatorname{div}V\omega_g=\int_{\partial D}*\tilde V$ | 通量 |
| 不可压缩 | $\operatorname{div}V=0$ | 保体积 |
| 径向场 | $\operatorname{div}(f\partial_r)=\frac1{r^2}(r^2f)'$ | — |
| 余微分 | $\delta=(-1)^{np+n+1}*d*$ | 降次 |
| Laplace | $\Delta=-(d\delta+\delta d)$ | $\Delta f=\operatorname{div}\nabla f$ |
| Green | $\int_D(u\Delta v+\langle du,dv\rangle)=\int_{\partial D}u\partial_nv$ | 分部积分 |
| 唯一性 | $\Delta u=0,u\vert_{\partial}=0\Rightarrow u=0$ | 正定 |
| Cauchy | $\oint_{\partial D}f\,dz=0$ | 全纯 |

### 8.3 十个常见问题

**1. 散度为什么是 $*d*$？** $*\tilde V$ 是通量形式，$d$ 给源密度，$*$ 变回函数。

**2. Gauss 需要定向吗？** 需要，外法向依赖定向。

**3. 不可压缩的三种说法？** 通量为零、散度为零、保体积。

**4. $1/r^2$ 的散度为何在原点外为零？** 直接算 $\frac1{r^2}(r^2\cdot r^{-2})'=0$；源是 δ 函数。

**5. 球壳通量为何为零？** 内外球面通量相等相反。

**6. $\delta$ 与 $d$ 的关系？** 互为伴随（无边紧流形）。

**7. $\Delta$ 在函数上？** 梯度的散度。

**8. Green 怎么记？** 对 $u\nabla v$ 用 Gauss。

**9. Poisson 唯一性？** $\int|du|^2=0$。

**10. Cauchy 与 Stokes？** 全纯 ⇒ $f\,dz$ 闭。

### 8.4 自检七问

1. **散度定义？** $*d(*\tilde V)$。
2. **Gauss 定理？** 见 7.2。
3. **不可压缩三说法？** 见 7.3。
4. **径向场散度？** $\frac1{r^2}(r^2f)'$。
5. **$\delta$ 与 $\Delta$？** 见 7.2。
6. **Green 第一恒等式？** 见 7.2。
7. **Cauchy 证明？** 全纯 ⇒ $d(f\,dz)=0$ ⇒ Stokes。

### 8.5 五个常见错误

**1. 把 $*\tilde V$ 写成 $\tilde V$。** 通量是 $(n-1)$-形式；$\tilde V$ 是 1-形式。差一次 Hodge 星。

**2. 外法向方向搞反。** 外法向由定向决定；$*$ 的符号错，Gauss 定理就差一个负号。

**3. 对奇点直接用 Gauss。** $1/r^2$ 在原点不是普通函数；要先挖小球再取极限。

**4. $\delta$ 的符号弄反。** $\delta=(-1)^{np+n+1}*d*$；在 $\mathbb{R}^3$ 的 1-形式上是 $-*d*$。

**5. Green 恒等式漏项。** 左边是 $u\Delta v+\langle du,dv\rangle$；只写 $u\Delta v$ 会少一半。

### 8.6 三个补充例题

**例 A**：计算 $\oint_{S^1}(x\,dy-y\,dx)$。由 Green，$d(x\,dy-y\,dx)=2dx\wedge dy$，积分为 $2\pi$。

**例 B**：计算 $\int_{S^2}x\,dy\wedge dz$（单位球）。由对称性，三个同类积分相等；而 $d(x\,dy\wedge dz)=dx\wedge dy\wedge dz$ 在球内积分为 $\frac{4\pi}{3}$，故每个都是 $\frac{4\pi}{3}$。

**例 C**：$V=(x^2,y^2,z^2)$ 在 $(1,2,3)$ 处的散度：$2x+2y+2z=12$。

### 8.7 复习提纲（六问六答）

**1. Gauss 定理的两种写法？**
微分形式 $\int_D\operatorname{div}V\,\omega_g=\int_{\partial D}*\tilde V$；向量形式 $\oint\mathbf V\cdot d\mathbf S=\int_D\nabla\cdot\mathbf V\,dV$。前者坐标无关，后者便于计算。

**2. 散度为什么用 $*d*$？**
$*\tilde V$ 把向量变成「通量 $(n-1)$-形式」；$d$ 把它变成「源密度 $n$-形式」；再取 $*$ 变回函数。三步各司其职。

**3. 不可压缩的三种等价说法？**
任意闭曲面通量为零；$\operatorname{div}V=0$；流保持所有区域体积。三者由 Gauss 与体积导数公式互相推出。

**4. Green 恒等式怎么来的？**
对向量场 $u\nabla v$ 用 Gauss；左边是边界通量 $u\partial_nv$，右边是 $\operatorname{div}(u\nabla v)=u\Delta v+\langle du,dv\rangle$。

**5. 为什么 Poisson 解唯一？**
在 Green 中取 $u=v$，$u\Delta u=0$、边界项为零，得 $\int|du|^2=0$；正定性给出 $du=0$，再由边界条件定为零。

**6. Cauchy 定理与 Stokes 的关系？**
$f$ 全纯 ⇒ $f\,dz$ 闭（$\partial_{\bar z}f=0$）⇒ 回路积分为零。挖去奇点后，边界积分给出留数。

### 8.8 一道综合题

**题目**：$V=(x^3,y^3,z^3)$，求通过单位球面的通量。

**解答**：

**第一步：散度。**

$$
\operatorname{div}V=3(x^2+y^2+z^2)=3r^2 .
$$

**第二步：球坐标积分。**

$$
\int_B3r^2\,dV=\int_0^1 3r^2\cdot4\pi r^2\,dr=12\pi\cdot\frac15=\frac{12\pi}{5}.
$$

**第三步：直接核对（可选）。** 球面上 $V\cdot n=x^4+y^4+z^4$；由对称性等于 $3\int x^4\,dS$。用球坐标算同样得 $\frac{12\pi}{5}$。

**读法**：散度法把「曲面积分」变成「一维径向积分」，这是 Gauss 定理最实用的地方。$\square$

### 8.9 一句话小结

本章所有结果都可以浓缩成一句话：**「边界上的积分 = 内部 $d$ 的积分」**，再配合三种翻译——

- 把 $d$ 翻译成散度，得到 Gauss；
- 把 $d$ 翻译成旋度，得到 Stokes（向量形式）；
- 把 $d$ 用两次（一次 $d$、一次 $*$），得到 Green 与 Cauchy。

**做题时的顺序**：先判断形式阶数与区域维数是否匹配；再判断用微分形式还是向量形式；最后检查定向与符号。

**最后一句话**：如果只会一个公式，就记 $\int_{\partial c}\omega=\int_c d\omega$；其余全部是它在不同阶数、不同度规下的翻译。**判断用哪条定理时，先数维数，再看被积对象是向量还是形式，最后检查边界定向——三步走完，公式自然选对。** 如果三步都对了却算错，九成是漏了 $\sqrt{|g|}$ 或外法向的符号，值得回头逐项核对。

## 9. 延伸阅读

- [[第07章 形式的积分]]：Stokes 定理与链。
- [[第09章 庞加莱引理与上同调]]：闭而不恰当与「洞」。
- [[第15章 平行移动与线性联络]]：弯曲空间中的散度。
