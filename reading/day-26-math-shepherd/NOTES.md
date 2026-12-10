# Day 26 — Math-Shepherd: Verify and Reinforce LLMs Step-by-Step without Human Annotations

- 子脉络：④ 验证器、过程奖励与 reward hacking
- 出处：Wang et al.，2024，ACL，arXiv:2312.08935
- 链接：[https://arxiv.org/abs/2312.08935](https://arxiv.org/abs/2312.08935)

## 为什么读

用 Monte Carlo rollout 成功率自动标步骤好坏——标签定义本身埋了"能到达答案≠步骤正确"的隐患，值得批判地读。

## 大纲

（待读：读完后填结构化大纲）

## 流程图

（待读：读完后填 mermaid 图）

## 思考题

1. Math-Shepherd 用 Monte Carlo rollout 的成功率自动给步骤打标签、无需人工标注：rollout 次数与标签噪声的关系如何，软标签还是硬标签？它训出的 PRM 与人工标注 PRM 的差距在哪类题上最大？
2. 标签定义埋了隐患：能到达答案的步骤未必正确（错错得正、猜对），正确但难走的步骤成功率低会被标差。构造一个系统性误标的场景——比如需要先引入辅助量、短期成功率骤降的正确一步。这类误标会把策略训成什么样？
3. 自动过程标签是规模化验证的诱惑，但标签语义漂移正是你的框架最忌的。若用 rollout 成功率给理论卡片打分（递卡后求解成功率），同样的误标会发生：背答案的卡片得分高、真理论但难用的得分低。怎么改判据？

## 与理论线的接口

（待读：这篇对理论归纳 / 条件精确化 / 验证器设计意味着什么）
