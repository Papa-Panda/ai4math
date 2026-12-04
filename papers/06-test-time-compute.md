# 6 · 测试时计算与扩展

One line: trading inference tokens and verifier calls, under frozen weights, for accuracy — and knowing when that trade beats a bigger model.

## Papers

- **Snell et al., *Scaling LLM Test-Time Compute Optimally***: compute-optimal, difficulty-adaptive strategy is **>4× more efficient than best-of-N**；FLOPs-matched, a smaller model with test-time compute can outperform a **~14× larger** model — *only* where the small model has non-trivial success and the verifier is reliable；on the hardest bins / high inference load the larger model usually wins. arXiv: [2408.03314](https://arxiv.org/abs/2408.03314)
- **Brown et al., *Large Language Monkeys*** (2024): coverage (pass@k) grows **log-linearly** as the number of samples scales over four orders of magnitude (MATH, CodeContests)。
- **Self-consistency** (Wang et al. 2022): majority voting over sampled CoT paths；best-of-N with ORM/PRM selection；beam / MCTS search guided by PRMs；budget forcing and adaptive thinking budgets (o-series `reasoning.effort`, Gemini `thinking_budget`, Claude extended thinking)。
- **Gao & Bi, arXiv:2611.34751** (own paper — a test-time-compute result in disguise): the oracle theory's gain at a 12k cap (+0.46) is mostly *completion within budget* (truncation 59% → 14%), and at a 64k cap the accuracy gain shrinks to +0.07 while token savings persist — i.e. a theory is a *compute-saving* device, and its value must be priced per token, not just per point of accuracy. arXiv: [2611.34751](https://arxiv.org/abs/2611.34751)

## Core problems

- Parallel vs sequential: sample N answers and vote/select (parallel) vs revise, backtrack, or search step-by-step (sequential) — which wins depends on difficulty.
- Selection: coverage (pass@k) grows with N, but *selecting* the right answer needs a verifier as good as the generator；a weak verifier wastes the coverage.
- Overthinking: longer traces on easy problems can overturn correct answers；token budgets truncate hard problems mid-proof.
- Cost: reasoning tokens are billed, latency grows, and KV-cache / serving costs scale with N — the economics, not just the accuracy, decide deployment.
- Compute-optimal allocation: per-prompt difficulty routing (how much budget, which method) rather than a fixed N.

## Priority

HIGH. It is the subfield where the infra background is a *research* advantage, not just an engineering one — and where the paper's token-economics framing is novel. A natural next paper: compute-optimal theory-in-context (when to retrieve/induce a theory vs spend tokens reasoning, as a function of difficulty and budget).

## Sources

Knowledge-map report §2.6. Numbers flagged `index` in the source report unless noted otherwise.
