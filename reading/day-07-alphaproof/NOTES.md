# Day 07 — Olympiad-Level Formal Mathematical Reasoning with Reinforcement Learning

- 子脉络：③ Lean 形式化证明
- 出处：（AlphaProof），Hubert et al.，2026，Nature（2025 年 11 月在线发表）

## 为什么读

百万级自动形式化问题 + AlphaZero 式 RL + test-time RL；形式验证器作奖励的上限样本，也暴露自动形式化数据的语义风险。

## 大纲

（待读：读完后填结构化大纲）

## 流程图

（待读：读完后填 mermaid 图）

## 思考题

1. AlphaProof 把自然语言题自动形式化成 Lean 陈述再用 AlphaZero 式 RL 训练、test-time RL 攻难题：百万级形式化陈述的语义质量靠什么过滤，证出一个被形式化掏空的陈述在训练信号里算什么？
2. test-time RL 对每道难题现训现攻，这笔算力账怎么算——文中是否报告了单题的计算预算与成功率的对应关系？如果增益主要来自 test-time 算力而非训练出的能力，这套范式对普通实验室意味着什么？
3. AlphaProof 证明了形式验证器作奖励能爬多高，但它爬的是「给定陈述」的山。你的理论线问的是陈述与概念从哪来。两者拼起来——理论归纳负责出陈述与命名、AlphaProof 式 RL 负责攻坚——接口处最先断的是什么？

## 与理论线的接口

（待读：这篇对理论归纳 / 条件精确化 / 验证器设计意味着什么）
