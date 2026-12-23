---
title: Th9. 最简单的同余方程
description:
tags:
  - CS/数论
aliases:
date: 2026-12-22T15:48:11
publish: true
---
求解 $ax\equiv b\pmod m$
当 $(a,m)\mid b$ 时有解，在有解的前提下，其有 $(a,m)$ 个解
注意 $ax\equiv b\pmod m$ 等价于 $m\mid ax-b$，即 $ax+my=b$
由不定方程的解知 ，当 $(a,m)\mid b$ 时有解，且
$$
x=x_0+\frac{m}{(a,m)}t, t\in Z
$$
要解之间对 $\bmod m$ 不同余，则不妨设 $x_1=x_0+\frac{m}{(a,m)}t_1$，$x_2=x_0+\frac{m}{(a,m)}t_2$
则要 $x_1\not\equiv x_2\pmod m$，则有 $\frac{m}{(a,m)} t_1\not\equiv \frac{m}{(a,m)}t_2\pmod m$
于是 $t_1\not\equiv t_2\pmod {\frac{m}{(m,\frac{m}{(a,m)})}}$，注意 $\frac{m}{(m,\frac{m}{(a,m)})}=(a,m)$，于是 $t_1\not\equiv t_2\pmod {(a,m)}$
这就意味着，原方程有 $(a,m)$ 个不同的解

推论：$\frac{m}{(a,m)}\mid x-x_0$
或者说 $x\equiv x_0\pmod {\frac{m}{(a,m)}}$，所以必有一个解在 $0\le x<\frac{m}{(a,m)}$
