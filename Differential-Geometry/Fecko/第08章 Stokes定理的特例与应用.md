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

## 0. 先建立直觉：源与通量

### 0.1 一个水箱

水箱里有一个注水口（源）。单位时间从闭曲面 $\partial D$ 流出的水量，等于内部源强度之和：

$$
\oint_{\partial D}\mathbf V\cdot d\mathbf S=\int_D\operatorname{div}\mathbf V\,dV .
$$

**左边是穿过边界的通量，右边是内部的源密度。** 这就是 Gauss 定理。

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

### 3.2 函数上的 Laplace 算子

对函数 $f$，$\delta f=0$，故 $\Delta f=-\delta df$。在 $\mathbb{R}^3$ 笛卡尔坐标下 $\delta df=-\operatorname{div}\nabla f$，于是

$$
\Delta f=\operatorname{div}\nabla f=f_{,xx}+f_{,yy}+f_{,zz}.
$$

**读法**：$\Delta f$ 是「梯度的散度」，衡量某点的值比周围平均高还是低。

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

### 5.5 电磁学的形式版本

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

### 6. 复变量：Cauchy 定理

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

### 习题 8.6.5　Cauchy（完整）

**题目**：证明定理 7。

**解答**：即定理 7 的四步。**关键**：$d(f\,dz)=\partial_{\bar z}f\,d\bar z\wedge dz$；全纯 ⇔ $\partial_{\bar z}f=0$。$\square$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 270" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <ellipse cx="220" cy="135" rx="120" ry="85" fill="#f7fbff" stroke="#31708e" stroke-width="1.6"/>
  <path d="M220 50 A85 85 0 1 1 219 50" fill="none" stroke="#c0392b" stroke-width="2.4" marker-end="url(#cz1)"/>
  <circle cx="220" cy="135" r="16" fill="#fff" stroke="#c77700" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="220" y="140" text-anchor="middle" font-size="11" fill="#c77700">奇点</text>
  <text x="220" y="258" text-anchor="middle" font-size="13" fill="#444">全纯区内的闭路积分 = 0</text>
  <text x="480" y="120" font-size="13" fill="#444">洞里的奇点决定积分值</text>
  <text x="480" y="148" font-size="12" fill="#777">这就是留数定理的几何来源</text>
  <defs>
    <marker id="cz1" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#c0392b"/></marker>
  </defs>
</svg>
</div>

> **图 8-6**　Cauchy 定理：在全纯区域内，回路积分绕一圈为零；一旦区域里有奇点（挖洞），积分就不再为零。**「洞」是第 9 章上同调的主角。**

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

## 7. 收尾

### 7.1 三句话

1. **Gauss 定理 = Stokes + 散度定义**：$\int_D\operatorname{div}V\omega_g=\int_{\partial D}*\tilde V$。
2. **$\delta$ 是 $d$ 的伴随**，$\Delta=-(d\delta+\delta d)$；函数上 $\Delta f=\operatorname{div}\nabla f$。
3. **Green 是分部积分**；它给出唯一性；**Cauchy 是它在复平面的特例**。

### 7.2 公式速查

| 对象 | 公式 | 备注 |
|---|---|---|
| 散度 | $\operatorname{div}V=*d(*\tilde V)$ | 形式定义 |
| Gauss | $\int_D\operatorname{div}V\omega_g=\int_{\partial D}*\tilde V$ | 通量 |
| 不可压缩 | $\operatorname{div}V=0$ | 保体积 |
| 径向场 | $\operatorname{div}(f\partial_r)=\frac1{r^2}(r^2f)'$ | — |
| 余微分 | $\delta=(-1)^{np+n+1}*d*$ | 降次 |
| Laplace | $\Delta=-(d\delta+\delta d)$ | $\Delta f=\operatorname{div}\nabla f$ |
| Green | $\int_D(u\Delta v+\langle du,dv\rangle)=\int_{\partial D}u\partial_nv$ | 分部积分 |
| 唯一性 | $\Delta u=0,u|_{\partial}=0\Rightarrow u=0$ | 正定 |
| Cauchy | $\oint_{\partial D}f\,dz=0$ | 全纯 |

### 7.3 十个常见问题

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

### 7.4 自检七问

1. **散度定义？** $*d(*\tilde V)$。
2. **Gauss 定理？** 见 7.2。
3. **不可压缩三说法？** 见 7.3。
4. **径向场散度？** $\frac1{r^2}(r^2f)'$。
5. **$\delta$ 与 $\Delta$？** 见 7.2。
6. **Green 第一恒等式？** 见 7.2。
7. **Cauchy 证明？** 全纯 ⇒ $d(f\,dz)=0$ ⇒ Stokes。

## 延伸阅读

- [[第07章 形式的积分]]：Stokes 定理与链。
- [[第09章 庞加莱引理与上同调]]：闭而不恰当与「洞」。
- [[第15章 平行移动与线性联络]]：弯曲空间中的散度。

