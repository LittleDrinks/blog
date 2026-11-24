---
title: Th9
description:
tags:
  - CS/数论
aliases:
date: 2026-11-24T15:19:16
publish: true
---
$m>0$ 时，$m[b_1,b_2]=[mb_1,mb_2]$

> [!note] 证明
> 
>> [!note] 先证 $m[b_1,b_2]\mid [mb_1,mb_2]$
>> 注意 $m\mid mb_1\mid [mb_1,mb_2]$
>> 令 $[mb_1,mb_2]=mk$，有
>> $$
>> \begin{cases}
>> mb_1\mid [mb_1,mb_2]=mk\Rightarrow b_1\mid k \\
>> mb_2\mid [mb_1,mb_2]=mk\Rightarrow b_2\mid k
>> \end{cases}
>> $$
>> 根据 [[Th7]]，$[b_1,b_2]\mid k$，即 $m[b_1,b_2]\mid mk=[mb_1,mb_2]$
> 
>> [!note] 再证 $[mb_1,mb_2]\mid m[b_1,b_2]$
>> 注意
>> $$
>> \begin{cases}
>> b_1\mid [b_1,b_2]\Rightarrow mb_1\mid m[b_1,b_2] \\
>> b_2\mid [b_1,b_2]\Rightarrow mb_2\mid m[b_1,b_2]
>> \end{cases}
>> $$
>> 于是由 [[Th7]] 得到 $[mb_1,mb_2]\mid m[b_1,b_2]$
> 
> 综上，证毕
