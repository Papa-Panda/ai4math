# Day 02 — LeanDojo: Theorem Proving with Retrieval-Augmented Language Models

- 子脉络：③ Lean 形式化证明
- 出处：Yang et al.，2023，NeurIPS，arXiv:2306.15626
- 链接：[https://arxiv.org/abs/2306.15626](https://arxiv.org/abs/2306.15626)

## 为什么读

从 Mathlib 抽定理与前提做检索增强；"理论库怎么被消费"的工程原型。

## 大纲

（待读：读完后填结构化大纲）

## 流程图

（待读：读完后填 mermaid 图）

## 思考题

1. LeanDojo 的检索器从 Mathlib 抽前提（premise）喂给 tactic 生成模型，增益到底来自检索到对的前提，还是来自把证明状态结构化地喂给模型？文中消融是否把这两者分开了？
2. 检索的前提是按词面/状态相似度召回的：构造一种情形，真正需要的引理名字和陈述与当前目标毫无词面重叠（比如要先做一个命名变换才看得出相关性），检索会系统性漏掉。文中是否报告了召回率上限或 oracle 前提下的天花板？
3. 检索前提本质上是「把现成理论递到求解器手边」。这和你的框架里 oracle theory 的增益是同一件事吗——区别在于 LeanDojo 递的是引理、你递的是概念与条件。能否用 LeanDojo 的设定测「递对的引理 vs 递对的命名」哪个增益大？

## 与理论线的接口

（待读：这篇对理论归纳 / 条件精确化 / 验证器设计意味着什么）
