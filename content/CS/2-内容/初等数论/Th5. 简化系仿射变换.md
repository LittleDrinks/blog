---
title: Th5. 简化系仿射变换
description:
tags:
  - CS/数论
aliases:
  - Th5
date: 2026-12-15T16:23:37
publish: true
---
设 $m$ 为自然数，$k,l$ 为任意整数，且 $(k,m)=1$
当 $x$ 通过（遍历）$m$ 的简化系时，$kx+lm$ 亦通过 $m$ 的简化系
（和 [[Th4. 完全系仿射变换]]对比，注意 $kx+lm$ 是一个比 $kx+lm$ 更弱的条件，$kx+l$ 不能保证与 $m$ 互素）

> [!note] 证明

要证 $kx_1+lm\not\equiv kx_2+lm\pmod m$
这是显然的，否则 $kx_1+lm\equiv kx_2+lm\pmod m$
得到 $x_1\equiv x_2\pmod m$，这是不可能的
下证 $(kx_1+lm,m)=1$
$(kx_1+lm,m)=(kx_1,m)=(x_1,m)=1$，$\square$
