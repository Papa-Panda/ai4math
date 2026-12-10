# Day 29 — Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?

- 子脉络：④ 验证器、过程奖励与 reward hacking
- 出处：Yue et al.，2025，NeurIPS，arXiv:2504.13837
- 链接：[https://arxiv.org/abs/2504.13837](https://arxiv.org/abs/2504.13837)

## 为什么读

大 k 的 pass@k 显示 RLVR 主要在锐化分布而非扩边界；对"理论入权重"路线是必须直面的反方证据。

## 大纲

（待读：读完后填结构化大纲）

## 流程图

（待读：读完后填 mermaid 图）

## 思考题

1. Yue et al. 用大 k 的 pass@k 比较 RLVR 前后模型的推理边界：结论是 RLVR 主要锐化分布而非扩边界。这个判据本身有什么争议——采样温度、k 的上限、题库难度分布如何影响结论？文中是否报告了边界内新解的定性分析？
2. 若题库本身已被 base model 在大 k 下覆盖，测不出边界扩张是题库问题还是方法问题：构造能区分两者的实验——需要什么样的题（base model 大 k 也解不出、但可验证）？文中用的题满足吗？
3. 这是「理论入权重」路线必须直面的反方证据：RL 只是锐化已有分布的话，理论卡片训练进权重也只是锐化。你的回应是卡片在上下文里（test-time）而非权重里，还是有证据表明理论训练能扩边界？用什么实验判别？

## 与理论线的接口

（待读：这篇对理论归纳 / 条件精确化 / 验证器设计意味着什么）
