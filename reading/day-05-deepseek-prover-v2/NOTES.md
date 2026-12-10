# Day 05 — DeepSeek-Prover-V2: Advancing Formal Mathematical Reasoning via Reinforcement Learning for Subgoal Decomposition

- 子脉络：③ Lean 形式化证明
- 出处：Ren et al.，2025，arXiv:2504.21801
- 链接：[https://arxiv.org/abs/2504.21801](https://arxiv.org/abs/2504.21801)

## 为什么读

子目标分解作 RL 结构；看分解粒度如何影响可验证性，而非只看分数。

## 大纲

（待读：读完后填结构化大纲）

## 流程图

（待读：读完后填 mermaid 图）

## 思考题

1. DeepSeek-Prover-V2 先用大模型把定理拆成子目标、再用 RL 训小模型逐个攻子目标：子目标分解的粒度由什么决定，RL 奖励是挂在子目标完成上还是整题完成上？
2. 分解可能把难度藏进子目标里：一个子目标本身等价于原题、或子目标之间循环依赖，形式上分解了、实质没进展。文中是否报告了子目标的可解率分布或分解失败的形态？用什么判据区分真分解与假分解？
3. 子目标分解是「理论」的程序化形态——先给骨架再填细节。在你的框架里，oracle theory 增益有多少来自骨架（分解结构）、多少来自条件内容？能否借 Prover-V2 的设定做这个归因实验？

## 与理论线的接口

（待读：这篇对理论归纳 / 条件精确化 / 验证器设计意味着什么）
