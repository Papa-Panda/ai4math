# 9 · AI4Math 未来方向（2027–2028）

## From solving to understanding (Math 2.0)

- **Tao, "Can maths survive AI?", *Nature* 658, 1103 (22 Oct 2026)**: "AI-aided proofs … have been released for hundreds of long-standing maths problems. Mathematicians might need several months to fully understand [them]"；"we now urgently need … a 'Maths 2.0' era, in which 'proof scarcity' is no longer a defining feature". Goal shifts from producing proofs to digesting, explaining, and applying them；incentives, publication, and attribution must change. [Nature](https://www.nature.com/articles/d41586-026-03389-1)

## From contest to frontier research

- **Liu et al., "AI Mathematician: Towards Fully Automated Frontier Mathematical Research"**: exploration mechanism for longer paths + "pessimistic reasonable verification" (a proof counts only if every parallel review passes)；claims substantial proof portions on real research topics. arXiv: [2505.22451](https://arxiv.org/abs/2505.22451)

## Open-problem benchmarks replace saturated ones

- **Epoch AI, "Announcing FrontierMath Erdős", 1 Sep 2026**: 68 Erdős problems open Aug 2026, curated by Thomas Bloom, Lean proof required, \$300 / 72h per problem；initial run GPT-6 Astra 3% (2/68), all others 0%；extra (non-benchmark) attempts 5/68, >\$220k compute. Later scores (95% Tiers 1–3, 100% Tier 4, Erdős 10.3% by late Nov) only from secondary aggregators — **unverified**.

## Discovery, not just proof

- See [08 · 数学发现与工具集成推理](08-discovery-tool-integrated.md) — AlphaEvolve at scale (arXiv:2511.02864): 67 problems；4×4 matrix multiplication 49→48 scalar multiplications, 11 kissing-number bounds improved.

## Theory induction & merging

- **Gao & Bi, arXiv:2611.34751**: oracle theory — Qwen3-14B pass@1 0.37→0.83, median correct tokens 10.2k→6.3k；worked examples of equal length do **not** help；gain shrinks with solver/budget (+0.46, +0.26, +0.07)；at long budget the gain is almost entirely finishing within budget (finished solutions correct 98–100% in every condition). Planted unpublished theorems: strong inducer recovers 60%, 48%, ~0% across three families；merging notes recovers 61% vs best single note 47%. arXiv: [2611.34751](https://arxiv.org/abs/2611.34751)

## Verifiers as the core object

- **Lightman et al. "Let's Verify Step by Step"** (PRM, arXiv:2305.20050)；**Zhang et al. "Generative Verifiers: Reward Modeling as Next-Token Prediction"** (ICLR 2025) — verifier as next-token predictor, can reason before judging and spend inference compute via majority vote. arXiv: [2408.15240](https://arxiv.org/abs/2408.15240)
- **Dughmi et al., "Adaptive Generate-Rank-Verify"** (Nov 2026): cheap reward triage + costly verifier, experiments on math reasoning and competitive programming. arXiv: [2605.17609](https://arxiv.org/abs/2605.17609)

## Synthetic data & mid-training as the ceiling-setter

- **Wang et al., "OctoThinker: Mid-training Incentivizes Reinforcement Learning Scaling"** (Jun 2025): MegaMath-Web-Pro improves base + RL, FineMath-4plus fails to；long-CoT QA enhances RL but can induce verbosity/instability；Stable-then-Decay (200B + 20B tokens)；MegaMath-Web-Pro-Max >70B tokens. arXiv: [2506.20512](https://arxiv.org/abs/2506.20512)
- **OpenMathInstruct-2** (ICLR 2025): 14M question–solution pairs (~600k unique questions)；Llama-3.1-8B MATH 51.9%→67.8%.
- **"Scaling Laws of Synthetic Data"** (COLM 2025): synthetic math data follows rectified scaling law, gains diminish near 300B tokens. arXiv: [2503.19551](https://arxiv.org/abs/2503.19551)

## Formalization at scale — and its cost

- Epoch AI: unit-distance natural proof 18 pages vs 1.2M lines of Lean to formalize, largely because a "deep" unformalized result had to be derived from first principles.

## Multi-domain RLVR

- **Borowiecki et al., "To Mix or To Merge: Toward Multi-Domain RL for LLMs"** (Feb 2026 preprint summary): "RLVR across domains exhibits few mutual interferences, and reasoning-intensive domains demonstrate mutually synergistic effects". arXiv: [2602.12566](https://arxiv.org/abs/2602.12566)

## What to watch for 2027–2028

- Whether FrontierMath Erdős moves from ~3–10% toward double digits under fixed \$300 budgets, and whether solutions are *digested* (Tao's test) rather than merely Lean-certified.
- Whether theory-induction pipelines (induce → merge → verify → distil into mid-training) become a standard data flywheel.
- Whether verifiers move from binary answer-checking to continuous/graded rewards — already happening in physics (see RLVP).
- Whether the field re-orients evaluation from pass@1 on solved problems to *understanding* metrics: exposition quality, library reuse, and time-to-digest.

## Sources

Future report §1. Numbers flagged `index` in the source report unless noted otherwise.
