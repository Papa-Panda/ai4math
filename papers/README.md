# papers/ — AI4Math papers by topic

The papers behind each topic in this repo, one file per topic, in the style of the `ai-data` series in [post-training](https://github.com/Papa-Panda/post-training/ai-data): paper, key result, arXiv link. One line per paper with its headline numbers; anything that could not be verified in the source reports is marked `UNVERIFIED`.

## Knowledge map (8 subfields)

| # | File | Topic |
|---|---|---|
| 1 | [01-formal-theorem-proving.md](01-formal-theorem-proving.md) | 形式化定理证明与自动形式化 |
| 2 | [02-informal-reasoning-benchmarks.md](02-informal-reasoning-benchmarks.md) | 非形式化推理与基准 |
| 3 | [03-rl-verifiers-reward-hacking.md](03-rl-verifiers-reward-hacking.md) | RL 环境、验证器与奖励作弊 |
| 4 | [04-synthetic-data-math.md](04-synthetic-data-math.md) | 数学合成数据 |
| 5 | [05-evaluation-contamination.md](05-evaluation-contamination.md) | 评估与污染 |
| 6 | [06-test-time-compute.md](06-test-time-compute.md) | 测试时计算与扩展 |
| 7 | [07-frontier-directions.md](07-frontier-directions.md) | 前沿方向：RLVP ×2、过程验证器、理论驱动数据 |
| 8 | [08-discovery-tool-integrated.md](08-discovery-tool-integrated.md) | 数学发现与工具集成推理 |

## Future & AI4Science

| # | File | Topic |
|---|---|---|
| 9 | [09-ai4math-future-directions.md](09-ai4math-future-directions.md) | AI4Math 未来方向（2027–2028） |
| 10 | [10-transfer-to-general-reasoning.md](10-transfer-to-general-reasoning.md) | 数学训练迁移到通用推理 |
| 11 | [11-ai4science-landscape.md](11-ai4science-landscape.md) | AI4Science 各领域格局（2026） |
| 12 | [12-ai4science-entry-points.md](12-ai4science-entry-points.md) | AI4Math 与 AI4Science 的关系 + 进入切入点 |

## Five directions （可以做的事）

| # | File | Topic |
|---|---|---|
| 13 | [13-theory-flywheel.md](13-theory-flywheel.md) | 理论飞轮：induce → verify → library → retrain |
| 14 | [14-lean-process-verifier.md](14-lean-process-verifier.md) | Lean 过程验证器（Hard2Verify 缺口） |
| 15 | [15-noise-aware-hack-resistant-rlvr.md](15-noise-aware-hack-resistant-rlvr.md) | 噪声感知、抗 hack 的 RLVR |
| 16 | [16-theory-conditioned-synthetic-data.md](16-theory-conditioned-synthetic-data.md) | 定理驱动合成数据（中训语料飞轮） |
| 17 | [17-understanding-evaluation.md](17-understanding-evaluation.md) | 无污染「真理解」评测 |

## RLVP shortlist (PDE + beyond PDE)

| # | File | Topic |
|---|---|---|
| 18 | [18-rlvp-pde-solver-rl.md](18-rlvp-pde-solver-rl.md) | RLVP 类 PDE 求解器 RL |
| 19 | [19-rlvp-dense-rewards.md](19-rlvp-dense-rewards.md) | RLVP 连续 / 稠密可验证奖励 |
| 20 | [20-rlvp-simulator-rl.md](20-rlvp-simulator-rl.md) | RLVP 模拟器驱动 RL |
| 21 | [21-rlvp-reward-hacking.md](21-rlvp-reward-hacking.md) | RLVP 奖励作弊与验证器攻防 |
| 22 | [22-rlvp-adjacent-and-kpp.md](22-rlvp-adjacent-and-kpp.md) | RLVP 相邻想法 + 非局部 KPP 设计笔记 |
| 23 | [23-beyond-pde-top8.md](23-beyond-pde-top8.md) | 非 PDE 短名单 Top 8 |
| 24 | [24-beyond-pde-physics.md](24-beyond-pde-physics.md) | 非 PDE：物理（PDE 以外） |
| 25 | [25-beyond-pde-optimization.md](25-beyond-pde-optimization.md) | 非 PDE：优化 |
| 26 | [26-beyond-pde-science.md](26-beyond-pde-science.md) | 非 PDE：其他可验证科学 |
| 27 | [27-beyond-pde-methods.md](27-beyond-pde-methods.md) | 非 PDE：通用方法（奖励与验证器机制） |

## Sources

All entries come only from the four research reports already on disk (no arXiv ID or fact invented):

- Knowledge map: `research_notes/ai4math-knowledge-map-20261201-0545/report.md`
- Future & AI4Science: `research_notes/ai4math-future-ai4science-20261201-0429/report.md`
- Five directions: `research_notes/ai4math-directions-20261130-1534/report.md`
- RLVP shortlist + beyond PDE: `research_notes/rlvp-similar-papers-20261202-0122/report.md` and `beyond-pde.md`

Note: the knowledge-map `resources.md` referenced in the brief does not exist; all knowledge-map entries come from its `report.md`. Late-2026 leaderboard numbers that conflicted across sources in those reports are not quoted as settled facts here.
