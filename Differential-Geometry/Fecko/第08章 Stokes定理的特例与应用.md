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
> 中文正文，术语首次出现给中英对照；每个定义先讲「为什么需要它」，再给定义、例子与图；例题与习题一律「完整题目 + 分步解答 + 数值核对」。

# 第 08 章 Stokes 定理的特例与应用

**一句话**：Stokes 定理 $\int_{\partial c}\omega=\int_c d\omega$ 是一把总钥匙；本章把它拧向各个方向，得到**散度定理（Gauss）**、**Green 恒等式**、**Cauchy 定理**，以及向量分析的 grad/curl/div 三件套。

**本章要解决什么**：第 7 章的 Stokes 定理是抽象的。物理与工程里用的是它的具体形态：通过闭曲面的通量等于内部散度的积分；全纯函数的回路积分为零；分部积分在流形上怎么写。本章把这些形态逐个推出来，并给出可计算的例子。

**读完能做到**：

1. 用 $d$ 写出散度、旋度、梯度，并证明 Gauss 定理；
2. 解释「不可压缩」= $\operatorname{div}V=0$ = 流保持体积；
3. 用余微分 $\delta$ 与 Laplace–de Rham 算子统一向量分析；
4. 写出并证明 Green 第一恒等式，用它证明 Poisson 方程解的唯一性；
5. 用 $d(f\,dz)=0$ 证明 Cauchy 定理；
6. 算球面、球壳、立方体的通量。

> [!note] 读前须知：本章记号
>
> | 记号 | 含义 |
> |---|---|
> | $\omega_g$ | 度规体积形式（第 6 章） |
> | $\tilde V=V^\flat$ | 向量对应的 1-形式 |
> | $\operatorname{div}V$ | 散度 |
> | $\delta$ | 余微分 |
> | $\Delta$ | Laplace–de Rham 算子 $=-(d\delta+\delta d)$ |
> | $\partial_n$ | 沿外法向的方向导数 |
> | $\langle\alpha,\beta\rangle$ | 形式内积（第 5 章） |

## 0. 先建立直觉：源与通量

### 0.1 一个水箱

想象水箱里有一个小源（比如注水口）。单位时间从闭曲面 $\partial D$ 流出的水量，等于内部源的强度之和：

$$
\oint_{\partial D}\mathbf V\cdot d\mathbf S=\int_D\operatorname{div}\mathbf V\,dV .
$$

**左边是「穿过边界的通量」，右边是「内部的源密度」。** 这就是 Gauss 定理，也是 Stokes 定理在 $(n-1)$-形式上的特例。

### 0.2 三个层次

- **通量**：$n-1$ 形式在边界上积分；
- **散度**：$d$ 作用后再用 Hodge 星变回函数；
- **不可压缩**：通量为零对一切闭曲面 ⇔ 散度为零 ⇔ 流保持体积。

### 0.3 本章地图与边界

**主线**：Stokes → 散度/Gauss → 余微分/Laplace → Green → 向量分析 → 复分析。

**能**：把经典场论公式翻译成形式语言；算通量；证唯一性。

**不能**：处理带奇点的区域而不挖洞（例如 $\mathbb{R}^3\setminus\{0\}$ 里的 $1/r^2$ 场——要用第 9 章的上同调解释「洞」）。

## 1. 基本情形

### 习题 8.1.1　0-形式的积分就是求值

**题目**：说明 0-形式 $f$ 在 0-单形 $(P)$ 上的积分就是 $f(P)$。

**解答**：

**第一步：定义。** $\int_{(P)}f:=f(P)$。

**第二步：与 Stokes 对照。** $\partial(P)=0$（点的边界为空），故 $\int_{\partial(P)}f=0$；而 $df$ 是 1-形式，不能在同维的 0-链上积分。这条约定让「微积分基本定理」成为 Stokes 的 1 维特例：

$$
f(Q)-f(P)=\int_{(P,Q)}df .
$$

$\square$

### 习题 8.1.4　二维分部积分

**题目**：设 $D\subset\mathbb{R}^2$ 有光滑边界，$f,g$ 光滑。证明

$$
\int_D f\,g_x\,dx\,dy=\oint_{\partial D}f g\,dy-\int_D f_x g\,dx\,dy .
$$

**解答**：

**第一步：用 $d(fg\,dy)=0$?** 不对——正确的做法是用 $d(fg\,dy)=df\wedge g\,dy$。

**第二步：展开。**

$$
d(fg\,dy)=d(fg)\wedge dy=(f_xg+fg_x)dx\wedge dy .
$$

**第三步：Stokes。**

$$
\oint_{\partial D}fg\,dy=\int_D d(fg\,dy)=\int_D(f_xg+fg_x)dx\,dy .
$$

移项即得。$\square$

> **含义**：分部积分不是技巧，而是「$d$ 的 Leibniz + Stokes」的直接结果。高维的分部积分（Green 恒等式）是同一件事。

## 2. 散度与 Gauss 定理

### 2.1 散度的形式定义

设 $(M,g,o)$ 是定向黎曼流形，$V$ 是向量场，$\tilde V=V^\flat$。定义

$$
\operatorname{div}V:=*d(*\tilde V).
$$

**为什么是这个式子**：$*\tilde V$ 是 $(n-1)$-形式（「通量形式」）；$d$ 把它变成 $n$-形式（「源密度」）；再用 $*$ 把 $n$-形式变回函数（因为 $\Omega^n$ 是 1 维的）。

在 $\mathbb{R}^3$ 的笛卡尔坐标下，$\tilde V=V_xdx+V_ydy+V_zdz$，

$$
*\tilde V=V_x\,dy\wedge dz+V_y\,dz\wedge dx+V_z\,dx\wedge dy,
$$

$$
d(*\tilde V)=(V_{x,x}+V_{y,y}+V_{z,z})dx\wedge dy\wedge dz,
$$

故 $\operatorname{div}V=V_{x,x}+V_{y,y}+V_{z,z}$——与通常定义一致。

### 习题 8.2.1　Gauss 定理

**题目**：证明

$$
\int_D\operatorname{div}V\,\omega_g=\int_{\partial D}*\tilde V .
$$

**解答**：

**第一步：把左边写成 $d$ 的积分。**

$$
\operatorname{div}V\,\omega_g=*d(*\tilde V)\,\omega_g=d(*\tilde V)
$$

（因为 $*1=\omega_g$，且 $*$ 与 $*$ 互逆）。

**第二步：Stokes。**

$$
\int_D d(*\tilde V)=\int_{\partial D}*\tilde V .
$$

$\square$

> **读法**：$*\tilde V$ 就是「通量形式」；它在边界上的积分就是通量。**Gauss 定理 = Stokes 定理 + 散度的定义。**

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 290" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <ellipse cx="220" cy="150" rx="130" ry="90" fill="#f7fbff" stroke="#31708e" stroke-width="1.8"/>
  <circle cx="220" cy="150" r="14" fill="#c0553d"/>
  <text x="220" y="155" text-anchor="middle" font-size="11" fill="#fff">源</text>
  <g stroke="#c77700" stroke-width="2" marker-end="url(#gs2)">
    <line x1="220" y1="120" x2="220" y2="78"/>
    <line x1="220" y1="180" x2="220" y2="222"/>
    <line x1="180" y1="150" x2="138" y2="150"/>
    <line x1="260" y1="150" x2="302" y2="150"/>
    <line x1="193" y1="123" x2="163" y2="93"/>
    <line x1="247" y1="177" x2="277" y2="207"/>
  </g>
  <text x="220" y="268" text-anchor="middle" font-size="13" fill="#444">闭曲面 ∂D 上的通量 = 内部散度的积分</text>
  <text x="500" y="120" font-size="13" fill="#444">∮∂D V·dS = ∫D div V dV</text>
  <text x="500" y="150" font-size="12" fill="#777">「源」产生向外的通量</text>
  <text x="500" y="178" font-size="12" fill="#777">源强度 = 单位体积的通量</text>
  <defs>
    <marker id="gs2" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#c77700"/></marker>
  </defs>
</svg>
</div>

> **图 8-1**　散度的几何：内部有源（红点），闭曲面上的通量向外；通量总量等于「源强度 × 体积」。**散度就是单位体积的净流出量。**

### 例题（8.2.4）：单位球面的通量

取 $V=x\partial_x+y\partial_y+z\partial_z$（径向伸缩场）。在单位球 $B$ 上：

**第一步：散度。** $\operatorname{div}V=1+1+1=3$。

**第二步：体积分。**

$$
\int_B3\,dV=3\cdot\frac{4\pi}3=4\pi .
$$

**第三步：面积分核对。** 在单位球面上，$V$ 与法向 $n=(x,y,z)$ 相同，故 $V\cdot n=1$，通量 $=\operatorname{Area}(S^2)=4\pi$ ✓。

### 习题 8.2.6　球壳层：通量差与散度

**题目**：设 $V=f(r)\partial_r$ 在 $\mathbb{R}^3\setminus\{0\}$ 上，$D_{a,b}=\{a\le r\le b\}$。证明

$$
\int_{\partial D_{a,b}}*\tilde V=4\pi\big(b^2f(b)-a^2f(a)\big).
$$

**解答**：

**第一步：内球面。** 外法向是 $-\partial_r$，故通量贡献 $-4\pi a^2f(a)$。

**第二步：外球面。** 外法向是 $+\partial_r$，贡献 $+4\pi b^2f(b)$。

**第三步：相加。** 得 $4\pi(b^2f(b)-a^2f(a))$。

**第四步：特例。** 若 $f(r)=1/r^2$，则 $b^2f(b)=a^2f(a)=1$，通量为零。而 $\operatorname{div}V=0$（$r\ne0$），与 Gauss 定理一致——**点电荷的电场正是这个情形：源在原点，球壳内无源。** $\square$

### 例题（立方体通量）：$V=(x^2,y^2,z^2)$

取单位立方体 $D=[0,1]^3$。

**第一步：散度。**

$$
\operatorname{div}V=2x+2y+2z .
$$

**第二步：体积分。**

$$
\int_D(2x+2y+2z)\,dV=2\cdot3\cdot\frac12=3 .
$$

**第三步：面积分核对。** 只有 $x=1$ 面贡献 $\int x^2\,dydz=1$，$x=0$ 面为零；$y,z$ 两面同理各贡献 $1$。总计 $3$ ✓。

**读法**：$V$ 的分量只沿各自方向增长，所以每个「迎面」贡献一个单位通量，共三个面。

### 习题 8.2.3　不可压缩 ⇔ 保体积

**题目**：设 $\Phi_t$ 是 $V$ 的流，$D(t)=\Phi_t(D)$。证明

$$
\operatorname{vol}D(t)=\operatorname{vol}D\ \text{对一切 }t
\iff\ \operatorname{div}V=0 .
$$

**解答**：

**第一步：体积的导数。** 由第 4 章，$\frac{d}{dt}\operatorname{vol}D(t)=\int_D\operatorname{div}V\,\omega_g$。

**第二步：等价性。** 右边对一切 $D$ 为零 $\iff$ $\operatorname{div}V=0$ 处处成立。

**第三步：读含义。** $\operatorname{div}V=0$ 叫**无散（divergence-free）**，也叫**不可压缩**：流不改变任何区域的体积。$\square$

## 3. 余微分与 Laplace–de Rham 算子

### 3.1 定义

$$
\delta:=(-1)^{np+n+1}*d*:\Omega^p\to\Omega^{p-1},\qquad
\Delta:=-(d\delta+\delta d).
$$

**直观**：$\delta$ 是 $d$ 的「伴随」——在无边紧流形上，

$$
\int_M\langle d\alpha,\beta\rangle\,\omega_g=\int_M\langle\alpha,\delta\beta\rangle\,\omega_g .
$$

### 习题 8.3.12　$\delta^2=0$

**题目**：证明 $\delta^2=0$。

**解答**：

**第一步：写出复合。**

$$
\delta^2\propto *d**d* .
$$

**第二步：$**$ 是数乘。** 在 $p$-形式上 $**=\pm1$，故可把它移到一边：

$$
\delta^2\propto *d^2* .
$$

**第三步：用 $d^2=0$。** 故 $\delta^2=0$。$\square$

> **含义**：$d$ 升次且平方零，$\delta$ 降次且平方零。两条链在中间相遇，$\Delta=d\delta+\delta d$ 保持次数——这就是 Hodge 理论的开端。

### 3.2 函数上的 Laplace 算子

对函数 $f$，$\delta f=0$，故

$$
\Delta f=-\delta df .
$$

在 $\mathbb{R}^3$ 的笛卡尔坐标下，$\delta df=-\operatorname{div}\nabla f$，于是

$$
\Delta f=\operatorname{div}\nabla f=f_{,xx}+f_{,yy}+f_{,zz}.
$$

**读法**：$\Delta f$ 是「梯度的散度」——它衡量「$f$ 在某点的值比周围平均高还是低」。

### 习题 8.2.5　径向场的散度与通量

**题目**：设 $V=f(r)\partial_r$（球坐标）。证明

$$
\operatorname{div}V=\frac1{r^2}\frac{d}{dr}\big(r^2f(r)\big),\qquad
\int_{S_r}*\tilde V=4\pi r^2f(r).
$$

**解答**：

**第一步：通量形式。** $\tilde V=f\,dr$，故 $*\tilde V=f\cdot r^2\sin\vartheta\,d\vartheta\wedge d\varphi$。

**第二步：面积分。**

$$
\int_{S_r}*\tilde V=4\pi r^2f(r).
$$

**第三步：散度。** 由 Gauss 定理对球 $B_r$：

$$
\int_{B_r}\operatorname{div}V\,\omega=\int_{S_r}*\tilde V=4\pi r^2f(r).
$$

对 $r$ 求导并用球面积 $4\pi r^2$，得

$$
\operatorname{div}V=\frac1{4\pi r^2}\frac{d}{dr}\big(4\pi r^2f\big)=\frac1{r^2}\frac{d}{dr}\big(r^2f\big).
$$

$\square$

**核对**：$f=1/r^2$ 时 $\operatorname{div}V=0$（$r\ne0$）；$f=r$ 时 $\operatorname{div}V=3$。

## 4. Green 恒等式

### 习题 8.4.1　Green 第一恒等式

**题目**：设 $(M,g,o)$ 是定向黎曼流形，$D$ 有光滑边界，$u,v$ 光滑。证明

$$
\int_D\big(u\Delta v+\langle du,dv\rangle\big)\omega_g=\int_{\partial D}u\,\partial_nv\,\omega_{g|_{\partial D}} .
$$

**解答**：

**第一步：用散度公式。**

$$
\operatorname{div}(u\nabla v)=u\operatorname{div}\nabla v+\langle\nabla u,\nabla v\rangle
=u\Delta v+\langle du,dv\rangle .
$$

**第二步：对向量场 $u\nabla v$ 用 Gauss 定理。**

$$
\int_D\operatorname{div}(u\nabla v)\,\omega_g
=\int_{\partial D}(u\nabla v)\cdot n\,\omega_{g|_{\partial D}}
=\int_{\partial D}u\,\partial_nv\,\omega_{g|_{\partial D}} .
$$

合并即得。$\square$

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 280" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <ellipse cx="200" cy="150" rx="130" ry="85" fill="#f7fbff" stroke="#31708e" stroke-width="1.8"/>
  <text x="200" y="154" text-anchor="middle" font-size="15" fill="#2b4a66">D</text>
  <line x1="200" y1="150" x2="200" y2="70" stroke="#c77700" stroke-width="2.2" marker-end="url(#gr1)"/>
  <text x="208" y="76" font-size="13" fill="#c77700">u∇v</text>
  <text x="330" y="120" font-size="13" fill="#444">∫∂D u ∂ₙv</text>
  <text x="330" y="148" font-size="13" fill="#444">= ∫D (uΔv + ⟨du,dv⟩)</text>
  <text x="330" y="176" font-size="12" fill="#777">「分部积分」的流形版本</text>
  <text x="200" y="268" text-anchor="middle" font-size="12" fill="#555">边界上的法向导数 × u 的积分 = 内部的「拉普拉斯 + 一阶项」</text>
  <defs>
    <marker id="gr1" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#c77700"/></marker>
  </defs>
</svg>
</div>

> **图 8-2**　Green 恒等式的画面：对向量场 $u\nabla v$ 用 Gauss 定理，左边是它在边界上的法向通量 $u\partial_nv$，右边是内部的 $\operatorname{div}(u\nabla v)=u\Delta v+\langle du,dv\rangle$。**这就是「分部积分」在流形上的形状。**

### 习题 8.4.3　Poisson 方程解的唯一性

**题目**：设 $D$ 紧致，$u$ 满足

$$
\Delta u=0\ \text{在 }D\text{ 内},\qquad u|_{\partial D}=0 .
$$

证明 $u\equiv0$。

**解答**：

**第一步：在 Green 恒等式中取 $u=v$。**

$$
\int_D\big(u\Delta u+\langle du,du\rangle\big)\omega=\int_{\partial D}u\,\partial_nu\,\omega .
$$

**第二步：逐项消去。** $u\Delta u=0$（方程），$u|_{\partial D}=0$（边界条件），故

$$
\int_D|du|^2\,\omega=0 .
$$

**第三步：正定性。** $|du|^2\ge0$，积分为零 ⇒ $du=0$ ⇒ $u$ 为常数；边界上为零 ⇒ $u\equiv0$。$\square$

> **意义**：这是椭圆方程「Dirichlet 问题唯一性」的几何证明——不依赖坐标，也不依赖最大值原理。

## 5. $E^3$ 中的向量分析

### 5.1 字典

<div align="center">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 260" width="620" style="max-width:100%;height:auto" font-family="'Times New Roman','Cambria Math',serif">
  <rect x="30" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="85" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω⁰</text>
  <text x="85" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">函数</text>
  <rect x="200" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="255" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω¹</text>
  <text x="255" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">向量（旋度型）</text>
  <rect x="370" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="425" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω²</text>
  <text x="425" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">向量（通量型）</text>
  <rect x="540" y="90" width="110" height="55" rx="8" fill="#e8f2fc" stroke="#31708e"/>
  <text x="595" y="114" text-anchor="middle" font-size="14" fill="#2b4a66">Ω³</text>
  <text x="595" y="134" text-anchor="middle" font-size="11" fill="#5f7d96">密度</text>
  <line x1="144" y1="117" x2="194" y2="117" stroke="#555" stroke-width="1.8" marker-end="url(#va1)"/>
  <line x1="314" y1="117" x2="364" y2="117" stroke="#555" stroke-width="1.8" marker-end="url(#va1)"/>
  <line x1="484" y1="117" x2="534" y2="117" stroke="#555" stroke-width="1.8" marker-end="url(#va1)"/>
  <text x="169" y="108" text-anchor="middle" font-size="11" fill="#31708e">grad</text>
  <text x="339" y="108" text-anchor="middle" font-size="11" fill="#31708e">curl</text>
  <text x="509" y="108" text-anchor="middle" font-size="11" fill="#31708e">div</text>
  <text x="350" y="196" text-anchor="middle" font-size="13" fill="#444">每一步都是 d；d² = 0 就是 curl∘grad = 0、div∘curl = 0</text>
  <text x="350" y="224" text-anchor="middle" font-size="12" fill="#777">度规只用来把向量与形式互相翻译（♭ / ♯）</text>
  <defs>
    <marker id="va1" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#555"/></marker>
  </defs>
</svg>
</div>

> **图 8-3**　向量分析三件套其实是同一个 $d$：$\text{grad}\leftrightarrow d:\Omega^0\to\Omega^1$，$\text{curl}\leftrightarrow d:\Omega^1\to\Omega^2$，$\text{div}\leftrightarrow d:\Omega^2\to\Omega^3$。**$d^2=0$ 就是「梯度的旋度为零」「旋度的散度为零」。**

### 习题 8.5.6　三个积分定理

**题目**：写出并证明 $E^3$ 中的（i）Gauss 定理、（ii）Stokes 定理、（iii）Green 公式，说明它们都是同一个定理。

**解答**：

**（i）Gauss**：$\displaystyle\oint_{\partial D}\mathbf V\cdot d\mathbf S=\int_D\operatorname{div}\mathbf V\,dV$。这是 8.2.1。

**（ii）Stokes**：$\displaystyle\oint_{\partial S}\mathbf V\cdot d\boldsymbol\ell=\int_S(\nabla\times\mathbf V)\cdot d\mathbf S$。把 $\tilde V$ 作为 1-形式，$d\tilde V$ 是 2-形式；用 Hodge 星翻译成「旋度 · 面元」。

**（iii）Green**：8.4.1 的二维情形。

**统一**：三者都是 $\int_{\partial c}\omega=\int_c d\omega$，只是 $\omega$ 的阶数不同（$n-1$、$1$、$0$）。$\square$

### 习题 8.5.12　球坐标中的 Laplace 算子

**题目**：写出 $\Delta f$ 在球坐标中的表达式。

**解答**：

**第一步：球坐标度规。**

$$
g=dr^2+r^2d\vartheta^2+r^2\sin^2\vartheta\,d\varphi^2 .
$$

**第二步：梯度（升指标）。**

$$
\nabla f=\partial_rf\,\partial_r+\frac1{r^2}\partial_\vartheta f\,\partial_\vartheta+\frac1{r^2\sin^2\vartheta}\partial_\varphi f\,\partial_\varphi .
$$

**第三步：散度公式**（$\operatorname{div}V=\frac1{\sqrt g}\partial_i(\sqrt g\,V^i)$，$\sqrt g=r^2\sin\vartheta$）：

$$
\Delta f=\frac1{r^2}\partial_r\big(r^2\partial_rf\big)
+\frac1{r^2\sin\vartheta}\partial_\vartheta\big(\sin\vartheta\,\partial_\vartheta f\big)
+\frac1{r^2\sin^2\vartheta}\partial_\varphi^2f .
$$

$\square$

## 6. 复变量：Cauchy 定理

### 习题 8.6.5　全纯函数的回路积分为零

**题目**：设 $f$ 在 $D\subset\mathbb{C}$ 上全纯。证明 $\oint_{\partial D}f\,dz=0$。

**解答**：

**第一步：看成复值 1-形式。** $dz=dx+i\,dy$，$f\,dz$ 是 $\mathbb{C}$-值 1-形式。

**第二步：算 $d$。** 用 $z=x+iy$、$\bar z=x-iy$，可写

$$
d(f\,dz)=\frac{\partial f}{\partial\bar z}\,d\bar z\wedge dz .
$$

**第三步：全纯条件。** 全纯 ⇔ $\partial f/\partial\bar z=0$，故 $d(f\,dz)=0$。

**第四步：Stokes。** $\oint_{\partial D}f\,dz=\int_D d(f\,dz)=0$。$\square$

> **含义**：Cauchy 定理不是「复分析的神秘定理」，而是「全纯 ⇒ $f\,dz$ 闭」+ Stokes。它也解释了为什么洞会影响积分：在挖去奇点的区域上，闭形式未必恰当（第 9 章）。

## 7. 收尾

### 7.1 三句话

1. **Gauss 定理 = Stokes + 散度定义**：$\int_D\operatorname{div}V\,\omega_g=\int_{\partial D}*\tilde V$。
2. **$\delta$ 是 $d$ 的伴随**，$\Delta=-(d\delta+\delta d)$；在函数上 $\Delta f=\operatorname{div}\nabla f$。
3. **Green 恒等式是分部积分**，它给出 Poisson 方程解的唯一性；Cauchy 定理是它在复平面的特例。

### 7.2 公式速查

| 对象 | 公式 | 备注 |
|---|---|---|
| 散度 | $\operatorname{div}V=*d(*\tilde V)$ | 形式定义 |
| Gauss | $\int_D\operatorname{div}V\omega_g=\int_{\partial D}*\tilde V$ | 通量 |
| 不可压缩 | $\operatorname{div}V=0$ | 保体积 |
| 径向场 | $\operatorname{div}(f\partial_r)=\frac1{r^2}(r^2f)'$ | — |
| 余微分 | $\delta=(-1)^{np+n+1}*d*$ | 降次 |
| Laplace | $\Delta=-(d\delta+\delta d)$ | $\Delta f=\operatorname{div}\nabla f$ |
| Green 1 | $\int_D(u\Delta v+\langle du,dv\rangle)=\int_{\partial D}u\partial_nv$ | 分部积分 |
| 唯一性 | $\Delta u=0,u|_{\partial}=0\Rightarrow u=0$ | 正定性 |
| 复形式 | $d(f\,dz)=\partial_{\bar z}f\,d\bar z\wedge dz$ | 全纯 ⇒ 0 |
| Cauchy | $\oint_{\partial D}f\,dz=0$ | 全纯 |

### 7.3 十个常见问题

**1. 散度为什么是 $*d*$？**
$*\tilde V$ 是通量形式；$d$ 给它源密度；再用 $*$ 变回函数。

**2. Gauss 定理需要定向吗？**
需要——「外法向」本身依赖定向。

**3. 为什么 $\operatorname{div}V=0$ 叫不可压缩？**
流的体积导数等于 $\int\operatorname{div}V$；散度为零则任何区域体积不变。

**4. $1/r^2$ 场的散度为什么在原点外为零？**
$\operatorname{div}(r^{-2}\partial_r)=0$（$r\ne0$）；源集中在原点，是一个 δ 函数。

**5. 球壳为什么通量为零？**
内外球面通量相等、方向相反；壳内无源。

**6. $\delta$ 与 $d$ 的伴随关系是什么？**
$\int\langle d\alpha,\beta\rangle=\int\langle\alpha,\delta\beta\rangle$（无边紧流形）。

**7. $\Delta$ 在函数上是什么？**
梯度的散度，即通常的 Laplacian。

**8. Green 恒等式怎么记？**
对 $u\nabla v$ 用 Gauss；左边是 $u\partial_nv$，右边是 $u\Delta v+\langle du,dv\rangle$。

**9. 为什么 Poisson 解唯一？**
取 $u=v$ 得 $\int|du|^2=0$，故 $u$ 为常数，再由边界条件定为零。

**10. Cauchy 定理与 Stokes 的关系？**
$f$ 全纯 ⇒ $f\,dz$ 闭 ⇒ 回路积分为零。

### 7.4 自检七问

1. **写出散度的形式定义。** $\operatorname{div}V=*d(*\tilde V)$。
2. **写出 Gauss 定理。** 见 7.2。
3. **不可压缩的三种等价说法？** 通量为零、散度为零、保体积。
4. **径向场的散度公式？** $\frac1{r^2}(r^2f)'$。
5. **$\delta$ 与 $\Delta$ 的定义？** 见 7.2。
6. **Green 第一恒等式？** 见 7.2。
7. **Cauchy 定理的几何证明？** 全纯 ⇒ $d(f\,dz)=0$ ⇒ Stokes。

## 延伸阅读

- [[第07章 形式的积分]]：Stokes 定理与链。
- [[第09章 庞加莱引理与上同调]]：闭而不恰当与「洞」。
- [[第15章 平行移动与线性联络]]：把散度推广到弯曲空间。

