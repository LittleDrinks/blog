---
title: Th6
description:
tags:
  - CS/数论
aliases:
date: 2026-12-22T15:03:30
publish: true
---
$m_1,m_2\in N,\ (m_1,m_2)=1$，则当 $x,y$ 分别经过 $m_1,m_2$ 的完全系/简化系时，$m_2x_1+m_1y$ 也通过 $m_1\cdot m_2$ 的完全系/简化系

证明
设 $x_0,x_0',y_0,y_0'$ 分别来自 $m_1,m_2$ 的完全系
注意由乘法原理，$m_2x+m_1y$ 共有 $m=m_1\cdot m_2$ 种
反设 $m_2x_0+m_1y_0\equiv m_2x_0'+m_1y_0'\pmod m$
于是 
$$
\begin{cases}
m_2x_0+m_1y_0\equiv m_2x_0'+m_1y_0'\pmod {m_1} \\
m_2x_0+m_1y_0\equiv m_2x_0'+m_1y_0'\pmod {m_2}
\end{cases}
\Rightarrow
\begin{cases}
m_2x_0\equiv m_2x_0'\pmod {m_1} \\
m_1y_0\equiv m_1y_0'\pmod {m_2}
\end{cases}
$$
这与 $x,y$ 来自 $m_1,m_2$ 的完全系矛盾

下证简化系
考察 
$$
\begin{align}
(m_2x+m_1y,\ m_1m_2) \\
&=(m_2x+m_1y,\ m_1)\cdot (m_2x+m_1y,\ m_2) \\
&=(m_2x,m_1)\cdot (m_1y,m_2) \\
&=(x,m_1)\cdot(y,m_2)=1
\end{align}
$$
此时 $m_2x+m_1y$ 与 $m_1\cdot m_2$ 互素，故其通过 $m_1\cdot m_2$ 的简化系

注意，上式是可逆的，即，$m_2x+m_1y$ 与 $m_1m_2$ 互素，完全等价于 $(x,m_1)=(y,m_2)=1$
这就说明，这两个简化系的数量应该是一样多的
即 $\varphi(m_1m_2)=\varphi(m_1)\varphi(m_2)$，或者说欧拉函数是积性函数
