# 3 · RL 环境、验证器与奖励作弊

One line: the training loop that made reasoning models — sample, check with a program, reinforce — and the ways that loop can be gamed.

## Papers

- **DeepSeek-R1** (Guo et al.): R1-Zero — pure GRPO RL on DeepSeek-V3-Base, no SFT；AIME 2024 pass@1 15.6% → 71.0%，majority voting 86.7%；R1 (cold-start + multi-stage): 79.8% AIME 2024, 97.3% MATH-500；reward = final-answer correctness only. GRPO itself from DeepSeekMath (Shao et al. 2024). arXiv: [2501.12948](https://arxiv.org/abs/2501.12948)
- **Lightman et al., *Let's Verify Step by Step***: PRM800K, ~800k human step labels；best-of-1860 on MATH: **PRM 78.2% vs ORM 72.4% vs majority voting 69.6%**。arXiv: [2305.20050](https://arxiv.org/abs/2305.20050)
- **Math-Shepherd**: automatic process labels via MCTS rollouts (a step's quality = probability of reaching the correct final answer from it)；step-PPO on Mistral-7B: GSM8K 77.9% → 84.1%，MATH 28.6% → 33.0%；with verification 89.1% / 43.5%。arXiv: [2312.08935](https://arxiv.org/abs/2312.08935)
- **Huang et al., *From Accuracy to Robustness*** (EMNLP 2026): rule-based verifiers average only **86% recall** (14% of correct answers rejected), worsening as the policy strengthens；model-based verifiers are more accurate statically but "highly susceptible to reward hacking" once used as RL rewards. arXiv: [2505.22203](https://arxiv.org/abs/2505.22203)
- **Ray, *Before the Model Learns the Bug: Fuzzing RLVR Verifiers***: differential fuzzing against a strict reference；buggy verifiers show high false-positive rates (math 0.832 in the synthetic fuzzer；`math-verify` replay FPR 0.167 on partial answers)，while a SymPy-backed strict verifier reaches FPR 0.000 but drops coverage 0.900 → 0.760. Single-preprint evidence — treat magnitudes as indicative, not established. arXiv: [2606.01066](https://arxiv.org/abs/2606.01066)
- **PROGRS**: outcome-conditioned centering of PRM scores inside GRPO, so process rewards are relative preferences within outcome groups, not absolute targets；MATH-500 74.9% vs 69.7% outcome-only (single-paper claim). arXiv: [2604.02341](https://arxiv.org/abs/2604.02341)
- **Spark**: reference-free PRM training from self-consistency + meta-critique；67.5 F1 on ProcessBench. arXiv: [2512.03244](https://arxiv.org/abs/2512.03244)
- **Cai et al. (verifier-noise corrections for GRPO)**: model the verifier as a stochastic channel with asymmetric FN/FP rates and derive backward (de-biased gradient) and forward (reweighting, needs only FN rate) corrections；a lightweight LLM verifier estimating FN online by rechecking rule-negatives beats SOTA contenders. arXiv: [2510.00915](https://arxiv.org/abs/2510.00915)
- **Nemotron IMO audit** (field demonstration of verifier failure at the top end): on a 300-proof audit, false-accept rates were 31.6% (base), 12.4% (RL), 4.5% (SFT)；even a unanimous 16/16 panel had 1.1% false-accept at 81.3% false-reject；search verifier and independent jury both over-credited Problems 3 & 6 by 2 points vs. official graders. arXiv: [2609.10712](https://arxiv.org/abs/2609.10712)

## Benchmarks / algorithms

- **ProcessBench** — benchmark for locating the first erroneous step in a solution.
- Algorithms: PPO, GRPO, REINFORCE++, **DAPO** (arXiv: [2503.14476](https://arxiv.org/abs/2503.14476) — Clip-Higher, Dynamic Sampling, token-level loss, overlong shaping；50 on AIME 2024 with Qwen2.5-32B)；rejection-sampling SFT (STaR / RFT) as cold start；co-evolving policy + verifier (PRIME, TANGO)。

## Priority

HIGH — the top priority alongside §7. This is where the existing advantage is largest and the frontier is still moving (generative/process verifiers, verifier fuzzing, RLVP). It is also the subfield where a mistake is most expensive: a hacked verifier silently corrupts every downstream result.

## Sources

Knowledge-map report §2.3；directions report §2(e). Numbers flagged `index` in the source reports unless noted otherwise.
