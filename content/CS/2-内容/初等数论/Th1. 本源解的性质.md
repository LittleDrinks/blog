---
title: Th1. 本源解的性质
description:
tags:
  - CS/数论
aliases:
  - Th1
  - 本源解
date: 2026-12-08T15:12:29
publish: true
---
称本源解为：$(x,y,z) =1$ 且 $x,y,z>0$
本源解的性质：$(x,y)=(y,z)=(x,z)=1$ 且 $z\nmid x+y$，即 $x,y$ 为一奇一偶

> [!note] 证明
> # 先证明 $(x,y)=(x,z)=(y,z)=1$
> 反设 $(x,y)\ne 1$，则存在素公因数 $p\mid x,y$，于是 $p^2\mid x^2,y^2$，进一步地 $p^2\mid x^2+y^2=z^2$
> 于是 $p\mid p^2\mid z^2$
> 由[[算数基本引理]]知，$p\mid z$，如此则 $(x,y,z)\ge p$，与 $(x,y,z)=1$ 矛盾
> 所以 $(x,y)=1$，同理 $(x,y)=(y,z)=(x,z)=1$
> 
> # 再证明 $z\nmid x+y$
> $x,y$ 显然不同为偶数，否则 $(x,y)\ge2$ 矛盾
> 设 $x,y$ 都为奇数，则设 $x=2k+1,y=2t+1$
> 于是
> $$
> z^2=x^2+y^2=4k^2+4k+4t^2+4t+2
> $$
> 则 $2\mid z$，可知 $4\mid z^2$，而这对上式 RHS 不满足（即 $4\nmid z^2$），矛盾
> 