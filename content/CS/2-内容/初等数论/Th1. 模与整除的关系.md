---
title: Th1. 模与整除的关系
description:
tags:
  - CS/数论
aliases:
  - Th1
date: 2026-12-09T13:49:29
publish: true
---
$a\equiv b\pmod m\Leftrightarrow m\mid a-b$

> [!note] $\Rightarrow$
> 已知 $a\equiv b\pmod m$，则由[[同余|定义]]，可以写作
> $$
> \begin{cases}
> a=q_1m+r \\
> b=q_2m+r
> \end{cases}
> $$
> 于是 $a-b=(q_1-q_2)m$，则由整除定义 $m\mid a-b$

> [!note] $\Leftarrow$
> 已知 $m\mid a-b$，则由[[带余除法]]定义写作
> $$
> \begin{cases}
> a=q_1m+r_1 & 0\le r_1<m \\
> b=q_2m+r_2 & 0\le r_1<m
> \end{cases}
> $$
> 则 $a-b=(q_1-q_2)m+(r_1-r_2)$
> 而 $m\mid a-b$，即 $m\mid (q_1-q_2)m+(r_1-r_2)$
> 于是 $m\mid r_1-r_2$，这意味着 $r_1-r_2=km\ (k=0,1,2,\ldots)$
> 但 $|r_1-r_2|<m$，只可能 $|r_1-r_2|=0$
> 于是 $r_1=r_2$，即 $a\equiv b\pmod m$
> 
> 