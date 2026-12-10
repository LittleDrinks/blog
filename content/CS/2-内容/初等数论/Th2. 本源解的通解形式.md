---
title: Th2. 本源解的通解形式
description:
tags:
  - CS/数论
aliases:
  - Th2
date: 2026-12-08T15:24:44
publish: true
---
$x,y,z$ 是二次不定方程 $x^2+y^2=z^2$ 的[[Th1. 本源解的性质|本源解]]，等价于
$$
\begin{cases}
x=r^2-s^2 \\
y=2rs \\
z=r^2+s^2
\end{cases}
$$
其中 $(r,s)=1$ 且 $r>s>0$ 且 $2\nmid r+s$（即 $r,s$ 一奇一偶）

> [!note] 引理一
> $(a_1,a_2)=(a_1,a_2\pm a_1x)$
> 记 $Q=a_2\pm a_1x$，由 [[CS/2-内容/初等数论/辗转相除法|Th12. 辗转相除法]] 的传递性得到
> $$
> (Q,a_1)=(a_1,a_2)
> $$

> [!note] 引理二
> $(a,b)=1$ 且 $ab=c^k$ 则 $a=u^k,b=v^k$ 且 $(u,v)=1$
> 由[[算数基本定理]]
> $$
> \begin{cases}
> a=p_1^{\beta_1}p_2^{\beta_2}\cdots p_s^{\beta_s} \\
> b=p_1^{\gamma_1}p_2^{\gamma_2}\cdots p_s^{\gamma_s} \\
> c=p_1^{\alpha_1}p_2^{\alpha_2}\cdots p_s^{\alpha_s}
> \end{cases}
> $$
> 注意 $(a,b)=1$ 等价于 $\min(\beta_i,\gamma_i)=0$
> 另一方面，$ab=c^k$，则 $\beta_i+\gamma_i=k\alpha_i$
> 于是 $\beta_i=k\alpha_i$ 或 $\gamma_i=k\alpha_i$，构造 $u=(a,c)$ 和 $v=(b,c)$
> 显然满足 $(u,v)=1$，且 $a=u^k,b=v^k$ 证毕

^c55546

> [!note]
>  $(a,b)=1\Rightarrow (a\,\cdot1,b)=(a(a,b),b)=(a^2,ab,b)=(a^2,b)=1$

先证明满足下述形式的解一定是本源解
$$
\begin{cases}
x=r^2-s^2 \\
y=2rs \\
z=r^2+s^2
\end{cases}
$$
其中 $r>s$ 且 $(r,s)=1$ 且 $2\nmid rs$
转化为 $(x,y,z)$ 满足 [[Th1. 本源解的性质]]
显然 $x,y$ 一奇一偶

> [!note] $(x,y)=1$ 
> 即证 $(r^2-s^2,2rs)$
> 注意 $r^2-s^2$ 为奇数，$(r^2-s^2,2)=1$，即证明 $(r^2-s^2,rs)=1$
> 平方差公式展开，也即证明 $(r+s,rs)=1$ 且 $(r-s,rs)=1$，下证
> $$
> (r,s)=1\Rightarrow 
> \begin{cases}
> (r,r+s)=1 \\
> (s,r+s)=1 \\
> (r,r-s)=1 \\
> (s,r-s)=1
> \end{cases}
> \Rightarrow 
> \begin{cases}
> (rs,r+s)=1 \\
> (rs,r-s)=1
> \end{cases}
> $$
> 综上，$(r^2-s^2,2rs)=1$

> [!note] $(y,z)=1$ 
> 即证 $(r^2+s^2,2rs)=1$，也即证 $(r^2+s^2,rs)=1$
> 由上文过程知，$(r+s,rs)=1$，于是 $((r+s)^2,rs)=1$
> 使用引理一消去 LHS 的 $2rs$ 项，得到 $(r^2+s^2,rs)=1$

> [!note] $(x,z)=1$
> 即证 $(r^2-s^2,r^2+s^2)$
> $$
> \left.\begin{array}{r}
> (x,z)\mid r^2-s^2 \\
> (x,z)\mid r^2+s^2
> \end{array}\right\}
> \Rightarrow
> \begin{cases}
> (x,z)\mid 2r^2 \\
> (x,z)\mid 2s^2
> \end{cases}
> \Rightarrow
> (x,z)\mid 2(r^2,s^2)=2
> $$
> 而 $x,z$ 都为奇数，于是 $(x,z)\ne 2\Rightarrow(x,z)=1$


再证本源解都一定具有定理中的形式
设 $(x_0,y_0,z_0)$ 是一组本源解，则 $x_0^2+y_0^2=z_0^2$，$(x_0,y_0)=(y_0,z_0)=(x_0,z_0)=1$ 且 $2\nmid x_0+y_0$
不妨设 $y_0$ 为偶数，则 $y_0^2=z_0^2-x_0^2$，凑引理二的形式，把 $2$ 除掉
$$\frac{y_0^2}{4}=\frac{z_0-x_0}{2}\cdot\frac{z_0+x_0}{2}$$
而
$$
\left.\begin{array}{r}
(\frac{z_0-x_0}{2},\frac{z_0+x_0}{2})\mid \frac{z_0-x_0}{2} \\
(\frac{z_0-x_0}{2},\frac{z_0+x_0}{2})\mid \frac{z_0+x_0}{2}
\end{array}\right\}\Rightarrow
\left(\frac{z_0-x_0}{2},\frac{z_0+x_0}{2}\right)\mid (x_0,z_0)=1
$$
于是这两部分各自为某个数的平方，记
$$
\begin{cases}
\frac{z_0+x_0}{2}=r^2 \\
\frac{z_0-x_0}{2}=s^2
\end{cases}
$$
解得 $z_0=r^2+s^2$ 且 $x_0=r^2-s^2$
因为我们已知 $x_0,y_0,z_0$ 是一组本源解，且 $y_0$ 为偶数，那么 $x_0$ 为奇数，则显然 $r,s$ 一奇一偶
证毕
