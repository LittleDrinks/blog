---
title: JSD
description:
tags:
  - CS/LLM
aliases:
date: 2026-12-08T22:03:40
publish: true
---
在知识蒸馏（Knowledge Distillation）和分布对齐任务中，**Jensen-Shannon 散度（JSD）** 是比 KL 散度更温和的选择。

基础版本：
```python
def naive_jsd(logits, q):
    log_p = torch.log_softmax(logits)
    p = log_p.exp()
    
    log_q = q.log()
    
    m = 0.5 * (p + q)
    log_m = m.log()
    
    terms = p*(log_p-log_m) + q*(log_q-log_m)
    return terms.sum(dim=-1)
```

优化：
- 用 `torch.xlogy(q,q)` 防止 $q=0$ 时 $\lim_{x\to0}x\log x=0$ 无法正确计算
- 当 `logits` 中存在极小值时，$p\log p$ 求导会变成 $\frac{0}{0}$ 导致 `backward` 时算出 `nan`，需要 `(=log_p.masked_fill(p == 0, 0.0)` 截断
- 对 `m` 做下界保护 `log_m = m.clamp_min(tiny).log()`，否则求导后 $p\log m$ 和 $q\log m$ 也会变成 $\frac{0}{0}$
- 最后，为了适应模型训练时计算整个 batch 的 jsd 然后统一 backward 的需求，传入 padding mask 支持统一计算

完整实现
```python
import torch

def safe_jsd(logits: torch.Tensor, q: torch.Tensor, mask: torch.Tensor) -> torch.Tensor:
    log_p = torch.log_softmax(logits, dim=-1)
    p = log_p.exp()
    tiny = torch.finfo(p.dtype).tiny

    # 保护 m，防止 p 和 q 同时为 0 时 log(0) = -inf
    m = 0.5 * (p + q)
    log_m = m.clamp_min(tiny).log()

    # p 带梯度：用 masked_fill 防止 0 * (-inf) 且保证梯度安全
    lhs = p * (log_p.masked_fill(p == 0, 0.0) - log_m)
    # q 不带梯度：用 xlogy 防止 0 * (-inf)
    rhs = torch.xlogy(q, q) - q * log_m

    per_token_jsd = (lhs + rhs).sum(dim=-1) * 0.5
    total_jsd = (per_token_jsd * mask).sum()
    return total_jsd / mask.sum().clamp_min(1.0)
```