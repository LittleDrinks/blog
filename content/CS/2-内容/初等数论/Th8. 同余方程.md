---
title: Th8. 同余方程
description:
tags:
  - CS/数论
aliases:
date: 2026-12-22T15:35:21
publish: true
---
若 $f(x)$ 是整系数多项式时，则当 $x=a$ 是 $f(x)\equiv 0\pmod m$ 的解时，$x\equiv a\pmod m$ 都是解

证明
$x=km+a$，$x^n$ 二项式定理展开之后只有 $a^n$ 不带 $m$，会在同余时被保留

以后记对模 $m$ 不同余的解为“不同的解”，模意义下相等则认为是同一个解，记解的个数为 $\rho(f,m)$

解法一：直接枚举

> [!faq] $x^5+x+1\equiv 0\pmod 7$

解法二：当 $(a,m)=1$ 时，根据 [[Th7. 欧拉定理]] $a^{\varphi(m)}=1\pmod m$
于是 $ax\equiv b\pmod m$ 的解可以直接写出：$x=a^ {\varphi(m)-1}b$

> [!faq] $9x\equiv 8\pmod {34}$
> $x=8\times 9  ^{\varphi(34)-1}$
> $\varphi(34)=\varphi(2)\times\varphi(17)=16$
> 所以 $x=8\times 9^{15}$
> 这个答案太大了，需要化简
> 注意 $3^{\varphi(34)}\equiv 1\pmod {34}$，于是 $9^{15}=3^{30}\equiv 3^{14}\pmod {34}$

解法三：衍生枚举法
$a(\frac{b}{a})\equiv b\pmod m$
寻找 $s$ 使得 $\frac{b+ms}{a}$ 是一个整数，也就是 $-b\equiv ms\pmod a$
枚举 $s$ 即可，只适合 $m$ 大 $a$ 小的场景，此时需要枚举的数比较少
> [!faq] $3x\equiv 20\pmod {161}$
> $3\mid 20+161s$，取 $s=-1$，得到解 $x=\frac{20-161}{3}=-47$
