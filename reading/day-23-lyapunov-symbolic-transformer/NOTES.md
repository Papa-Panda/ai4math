# Day 23 — Global Lyapunov Functions: A Long-Standing Open Problem in Mathematics, with Symbolic Transformers

- 子脉络：② 框内发现与搜索
- 出处：Alfarano et al.，2024，NeurIPS，arXiv:2410.08304
- 链接：[https://arxiv.org/abs/2410.08304](https://arxiv.org/abs/2410.08304)

## 为什么读

反向生成（先采样 Lyapunov 函数再造系统）训 transformer 找障碍函数——与你主场直接相关，也是"难找但易验"合成的样板。

## 大纲

（待读：读完后填结构化大纲）

## 流程图

（待读：读完后填 mermaid 图）

## 思考题

1. 这篇用反向生成训 symbolic transformer 找全局 Lyapunov 函数：先采样 Lyapunov 函数、再构造以它为证书的动力系统，构成监督对。采样分布如何覆盖真实系统的形态，transformer 输出如何验证（符号微分验负定性）？
2. 反向生成的数据分布与真实待解系统之间有系统性差距：文中在真实/经典系统上的成功率与在同分布测试集上差多少？哪些系统类（非多项式、带非光滑项）是这套管线原则上够不着的？
3. Lyapunov 函数是「难找但易验」的证书，与你的验证器设计同构：理论卡片也可以反向合成——先采样理论、再造以它为关键的题目，训归纳器。这条合成管线里，题目的难度与理论的承重性如何保证不是自说自话？

## 与理论线的接口

（待读：这篇对理论归纳 / 条件精确化 / 验证器设计意味着什么）
