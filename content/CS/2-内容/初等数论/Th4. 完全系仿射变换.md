---
title: Th4
description:
tags:
  - CS/数论
aliases:
date: 2026-12-15T16:22:08
publish: true
---
设 $m$ 为自然数，$k,l$ 为任意整数，且 $(k,m)=1$
当 $x$ 通过（遍历）$m$ 的完全系时，$kx+l$ 亦通过 $m$ 的完全系
可以理解为，仿射变化保留了完全系的遍历性

> [!note] 证明
> 由 [[Th2. 完全系的充要条件]]，要证 $kx_1+l$ 和 $kx_2+l$ 模 $m$ 不同余，其中 $x_1$ 和 $x_2$ 来自于 $m$ 的完全系
> 
> 反设 $kx_1+l\equiv kx_2+l\pmod m$
> 
> 两边约去 $l$ 得到 $kx_1\equiv kx_2\pmod m$
> 
> 而 $(k,m)=1$，于是 $x_1\equiv x_2\pmod m$
> 
> 这与 $x_1,x_2$ 来自完全系矛盾
