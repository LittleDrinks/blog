---
title: Cor3
description:
tags:
  - CS/数论
aliases:
date: 2026-11-24T15:02:19
publish: true
---
结合律：$[[b_1,\ldots,b_i],[b_{i+1},\ldots,b_k]]=[b_1,\ldots,b_k]$

> [!note] 证明
> 
> 记 $A=[b_1,\ldots,b_i]$，$B=[b_{i+1},\ldots b_k]$，$C=[b_1,\ldots,b_k]$，证明 $[A,B]=C$
> 
>> [!note] 下证 $[A,B] \mid C$
>> 注意，根据 [[最小公倍数|Def4]] 有 $b_t\mid C\ (t=1,2,\ldots,i)$
>> 也就是说，$C$ 是 $b_1,\ldots,b_i$ 的一个公倍数，由 [[Th7]] 可知，$A\mid C$
>> 同理 $B\mid C$
>> 再次由 [[Th7]]，$[A,B]\mid C$
> 
>> [!note] 再证 $C\mid [A,B]$
>> （其实就是，对于 $C$ 里面的每一个 $b_t$，都要整除 $[A,B]$）
>> 当 $t=1,2,\ldots,i$ 时 $b_t\mid A\mid [A,B]$
>> 当 $t=i+1,\ldots,k$ 时 $b_t\mid B\mid [A,B]$
>> 于是 $\forall t\in\{1,\ldots,k\}$ 都有 $b_t\mid [A,B]$，这说明 $[A,B]$ 是他们的一个公倍数
>> 由 [[Th7]] 知，$C\mid [A,B]$
> 
> 综上，结合律证毕