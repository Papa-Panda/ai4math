# 10 · 数学训练迁移到通用推理

Verdict: conditional yes. Math training *can* transfer, but the recipe matters more than the subject. On-policy, long-CoT, verified training transfers；off-policy, short-CoT SFT generally does not and can hurt.

## Evidence FOR transfer

- **Zhou et al.**: long-CoT + rule-based RL on math generalizes；short-CoT SFT provides limited benefit and often impairs generalization；**long-CoT SFT and rule-based RL on math queries "significantly enhancing generalization by extending the model's reasoning processes into other domains"** (5 math + 8 general benchmarks). arXiv: [2507.04391](https://arxiv.org/abs/2507.04391)
- **Huan et al., ICML 2026**: >20 open-weight reasoning models — most math-successful models fail to transfer；controlled math-only experiments on Qwen3-14B: **RL-tuned models generalize well across domains, SFT-tuned models often forget general capabilities**；on-policy fine-tuning is the key mechanism "regardless of whether the training signal comes from RL or supervised learning"；off-policy SFT induces representation/output drift, on-policy RL preserves general-domain structure. [PMLR 306:46232–46268](https://proceedings.mlr.press/v306/huan26a.html)
- **Ren et al., COLM 2026**: cross-domain generalization jointly shaped by optimization (dip-and-recovery: performance first degrades, then recovers with extended training — short checkpoints underestimate it), data (verified long-CoT yields consistent cross-domain gains；low-quality hurts), and base capability (stronger models internalize transferable procedures e.g. backtracking, even from a toy arithmetic game；weaker models imitate verbosity). Asymmetric: reasoning improves while safety degrades. arXiv: [2604.06628](https://arxiv.org/abs/2604.06628)
- **The recipe itself originated in math and spread**: GRPO introduced in **DeepSeekMath** (Shao et al., arXiv:2402.03300, Feb 2024) for math reasoning；**DeepSeek-R1** (arXiv:2501.12948, Jan 2025) used GRPO + rule-based verifiable rewards with no SFT (R1-Zero) and AIME 2024 pass@1 rose 15.6%→71.0% (86.7% majority vote)；the same R1 model scored GPQA Diamond 71.5% and Codeforces 2029. **Caveat:** R1's RL data also included code, science, and logic, so this is not clean math-only transfer evidence.
- **Multi-domain RLVR is synergistic, not interfering**: mixed multi-task RLVR vs separate-then-merge across math, coding, science, instruction-following — few mutual interferences；reasoning-intensive domains mutually synergistic. arXiv: [2602.12566](https://arxiv.org/abs/2602.12566)
- **Verifier methods transfer across domains**: process-reward / generative-verifier ideas from math (PRM800K, GenRM) are now used for code (unit tests), science process validity, and PDE residuals. **SciencePRM** (Stanford CS224R, Spring 2026): process rewards for computational-biology validity beat outcome-only on an independent rubric (52% vs 25%).

## Evidence AGAINST / qualifying

- **Most math models fail to transfer** (same Huan et al. ICML 2026 headline): "most models that succeed in math fail to transfer their gains to other domains" across scientific QA, agent planning, coding, instruction-following.
- **Yue et al., NeurIPS 2025 Oral, ICML 2025 AI4MATH best paper**: RLVR-trained models beat base at small k (pass@1) but base models match/beat them at large k；reasoning paths of RL models were already in the base distribution；capability boundary often *narrows* with RLVR；six RLVR algorithms perform similarly and remain far from the base ceiling；distillation from a teacher *can* add new patterns. arXiv: [2504.13837](https://arxiv.org/abs/2504.13837)
- **Support can shrink even as pass@1 rises；spurious rewards can help**: Wu et al. (2025, via secondary summary) — more questions lost a verified success than gained one under RLVR；Shao et al. (2025) — GRPO with *random* rewards raised MATH-500 by 21.4 points vs 29.1 with ground truth on Qwen2.5-Math-7B — implying part of the gain is a GRPO clipping bias amplifying pre-existing behaviour, not learning from correctness. Treat as secondary；primary papers not opened.
- **Short-CoT SFT impairs generalization**: conventional short math SFT "provides limited benefits and, in many cases, even impairs generalization performance" (Zhou et al., arXiv:2507.04391).

## Implication

- **The binding constraint is the base model, not the RL algorithm.** Yue et al. imply RLVR cannot exceed the base distribution；OctoThinker shows mid-training quality determines RL scaling. A textbook/paper mid-training math corpus is therefore the *right* lever — it expands the base distribution that RLVR later sharpens — provided it includes long, verified, self-reflective reasoning traces, not just short QA.
- **Design the corpus for transfer, not just MATH/AIME:** mix long-CoT, on-policy-style data (model's own correct traces, rejection-sampled), and cross-domain-adjacent math (physics-worded problems, formal statements, code-verified constructions).
- **Measure transfer from day one:** evaluate mid-training checkpoints on GPQA, LiveCodeBench, and agent/science benchmarks, not only MATH/AIME — and train long enough to see Ren et al.'s dip-and-recovery, or short checkpoints will falsely suggest no transfer.

## Sources

Future report §2. Numbers flagged `index` in the source report unless noted otherwise.
