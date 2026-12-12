# Day 31 — Process-Verified Reinforcement Learning for Theorem Proving via Lean

- 子脉络：③ Lean 形式化证明 × ④ 验证器、过程奖励与 reward hacking（桥接篇，2026-12-11 Jun 增补）
- 出处：Kim & Yun，2026，arXiv:2606.20068（cs.AI，2026-06-18 提交）
- 链接：[https://arxiv.org/abs/2606.20068](https://arxiv.org/abs/2606.20068)

## 为什么读

验证器不只判整题对错、还能定位第一步错在哪——把 Lean 的细粒度反馈当过程级 oracle 喂回 RL，是 ③ 与 ④ 之间最直接的桥，也是「条件精确化需要定位首错」这个诉求的实证版。

## 大纲

- 问题：RLVR 通常只有一个二值结果信号，稀疏且信用分配粗糙；而 Lean 这类符号证明助手在 elaboration 时天然产出细粒度结构化反馈（哪步局部成立、第一步错在哪），却很少被用进训练。
- 核心主张：Lean 不只是评测时的验证器，还可以当训练时的 symbolic process oracle，同时供给结果级与 tactic 级的已验证反馈，不需要外部 PRM，也不需要自然语言 CoT 标注。
- 方法一 解析：把生成证明按 AST 解析成 tactic 序列，按起始位置排序；不在错误日志里的 tactic 即 elaboration 成功、局部 sound，即使最终没关掉所有目标。
- 方法二 打分：全局分 g 取 0/1（整证是否通过）；每 tactic 分三档——整证通过给 1，整证失败但该步无错给 d1，该步有错给 d2，主实验 d1 = -0.05、d2 = -0.1。
- 方法三 first-error propagation：一旦某 tactic 出错，后续 tactic 都条件在无效前缀上，全部按错误信号处理，保证信用分配符合因果与类型论语义。
- 方法四 first-token credit：tactic 级 advantage 只赋给该 tactic 的第一个 token（intro、apply、have 等关键词，决定后续策略与子目标结构），与结果级 advantage 相加后进 GRPO 目标。
- 形式化：把状态定义为证明前缀、动作定义为单个 tactic 的 tactic-level MDP；附录把该信用分配解释为 potential-based reward shaping 的离散近似，错误态势能为零。
- 实验设置：两个 7B 模型 STP-Lean 与 DeepSeek-Prover-V1.5；从 STP 数据集（326 万条证明）随机抽 1 万条训练，Lean REPL 验证、每次尝试 15 秒超时；DeepSeek-Prover-V1.5 在 RL 前另用 50 万条 STP 样本微调；非 CoT prompt。
- 结果 STP-Lean：miniF2F-Test pass@64 从 56.7% 升到 59.2%（+2.5 个百分点），pass@32 从 55.9% 升到 57.1%；ProofNet-Test pass@32 从 17.2% 升到 18.6%（+1.4 个百分点），pass@64 从 19.1% 微降到 19.0%（-0.1 个百分点）。
- 结果 DeepSeek-Prover-V1.5（加 STP 微调后）：miniF2F pass@64 从 57.2% 升到 57.8%，ProofNet pass@64 从 17.7% 升到 18.5%，各设置小幅一致提升。
- 对照纯结果 GRPO：STP 上纯结果 GRPO 的 miniF2F pass@64 为 57.9%（比基线 +1.2 个百分点），outcome+tactic 为 59.2%；纯 tactic 训练缺全局目标、过早收敛，pass@64 只有 56.8%。
- 消融 token 分配：first-token 最稳（59.2%），全 token 分摊 57.8%、last-token 57.5%、高熵 token 57.1%（均为 miniF2F pass@64）。
- 消融奖励策略：去掉 first-error propagation 降到 58.2%，去掉难度归一化 baseline 降到 57.4%，d1 与 d2 等罚 58.7% 且 ProofNet 下滑（miniF2F pass@64 口径）。
- 训练动态：outcome+tactic 的熵收敛得更低但证明长度稳定，作者解读为更果断而非模式坍缩；验证超时 5 秒最差、15 秒最佳，短超时丢弃过复杂证明、偏向简洁规范证明。
- 成本：两种方法本来都要与 Lean REPL 交互，额外的排序与打分开销可忽略；单次整证生成 59.2% 接近树搜索基线 InternLM2.5-StepProver 的 58.5%（pass@64），但预算口径不同（整证采样数对搜索展开数），不可直接比。
- 局限一：没与学习型 PRM 对比，理由是 Lean 缺自然语言 CoT 监督与大规模标注数据；「符号 oracle 胜 PRM」因此没有被直接证明。
- 局限二：只测 7B 模型与 miniF2F、ProofNet 两个基准，增益幅度 1–2.5 个百分点，个别指标微降；更大模型与更难题上的可扩展性未验证。
- 局限三：tactic 奖励是固定分数 d1、d2，对模型与数据集有敏感性；纯 Lean 证明无长 CoT，长形式推理的细粒度奖励如何设计仍开放。
- 局限四（读时注意）：局部 sound 不等于方向正确——一步 elaboration 成功但把目标带进死胡同的 tactic 仍拿 d1 而非 d2，附录失败案例也承认首错之前的误导步不被惩罚。

## 流程图

```mermaid
flowchart TD
    A[定理陈述] --> B[模型整证生成]
    B --> C[AST 解析 tactic 序列]
    C --> D[Lean elaboration 校验]
    D --> E[全局结果分]
    D --> F[每步三档打分]
    F --> G[first-error 传播]
    G --> H[first-token 信用分配]
    E --> I[结果与过程 advantage 合并]
    H --> I
    I --> J[GRPO 更新策略]
    J --> B
```

## 思考题

1. 增益到底来自稠密信号本身，还是来自变相的训练预算变化？文中纯结果 GRPO 与 outcome+tactic 用了同一 STP 子集、同一生成数与同一 15 秒超时，miniF2F pass@64 是 57.9% 对 59.2%——这个对照是否足够干净，还是 tactic 奖励改变了有效样本构成（比如短超时丢弃复杂证明的偏向）？
2. 构造 trap：tactic 局部 sound 但方向错误（把目标带进死胡同、或用 have 引入真但无用的中间命题），按三档打分只拿 d1 轻罚甚至在整证通过时拿满分。模型会不会学会堆砌安全但无进展的 tactic 来刷过程分？文中是否测过证明长度、无效步占比或这类 reward hacking 的迹象？
3. first-error 定位与你的条件精确化是同一动作的两个版本：它定位「哪一步开始错」，你的框架定位「哪个条件缺失」。能否把 tactic 级首错信号升级成条件级信号——首错 tactic 依赖的假设集就是候选缺失条件——从而让证伪闭环的反例反馈也带定位？

## 与理论线的接口

这篇给理论线一个可测量的参照系：把验证器反馈从二值升级到首错定位，在 7B 规模上值约 1–2.5 个百分点，且稳定性增益（纯结果 GRPO 在 ProofNet 上甚至不涨）比峰值增益更醒目——说明细粒度反馈的主要价值可能在降方差而非抬天花板，这对设计理论卡片的反馈信号是直接提示。它的盲区也正是理论线的切口：局部 sound 不判方向、首错之前的误导步不被惩罚，缺的正是「这一步在什么条件下才推进证明」的条件判断。把首错 tactic 的依赖假设抽出来，就是从过程奖励通向条件精确化的一条具体工程路径。
