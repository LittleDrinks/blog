---
title: Th7. 欧拉定理
description:
tags:
aliases:
  - 数论
date: 2026-12-22T15:23:17
publish: true
---
$m>1$，$(a,m)=1$，则 $a^{\varphi(m)}\equiv 1\pmod m$
设 $x_1,x_2,\ldots,x_{\varphi(m)}$ 是 $m$ 的简化系
在 [[Th5. 简化系仿射变换|Th5]] 中，取 $k=a,\ l=0$，则 $ax_1,ax_2,\ldots,ax_{\varphi(m)}$ 亦构成 $m$ 的一个简化系
则 $\{ax\}$ 与 $\{x\}$ 序列有
$$
ax_i\equiv x_j\pmod m
$$
共有 $\varphi(m)$ 对 $(i,j)$ 可以构成一共 $\varphi(m)$ 组方程
直接累乘，有 $a^{\varphi(m)}\prod x_i\equiv \prod x_j\pmod m$
而 $x$ 来自于 $m$ 的简化系，所以 $(\prod x_i,m)=1$
也就是 $a^ {\varphi(m)}\equiv 1\pmod m$，$\square$

推论：[[费马小定理]]
