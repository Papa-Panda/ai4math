# 7 · 前沿方向（2026 年末）

## 7a. RLVP — 两个同名论文，勿混

**RLVP-1: Reinforcement Learning from Verifiable Penalties — Li & Shi.** Outcome-only GRPO is blind in two ways: it cannot express outcome-neutral constraints, and it wastes rollouts on all-fail groups where group-relative advantage collapses to zero. RLVP adds dense, deterministic, rule-based *penalties* on the path (wrongness is cheaply checkable；rightness is not), keeps the sparse outcome reward as the only positive signal, and trains GRPO with step-aware credit assignment；four design rules including avoiding the "inaction trap" of penalty-only training. Headline metric is pass^k / reliability, not pass@1. For maths: penalise verifiably-bad *steps* (contradiction, illegal move, use of an unproven lemma) rather than only rewarding a correct final answer. arXiv: [2607.07435](https://arxiv.org/abs/2607.07435)

**RLVP-2: Reinforcement Learning with Verifiable Physics — Cai et al.** Hybrid verifier — hard executability gates plus *continuous* physics rewards (function-space accuracy, PDE-residual consistency) — and GRPO post-training across 8 PDE families (hyperbolic, parabolic, elliptic, incompressible Navier–Stokes)；improves over pretrained and SFT-only baselines, transfers zero-shot to held-out PDEs, and a smaller post-trained model beats prompting a frontier model in-distribution. **The most direct match in the whole map to a PDE PhD + post-training combination**, and it generalises: any domain with a continuous residual/energy/error functional (PDE, numerical analysis, probability — e.g. distributional distances, martingale / generator residuals) can supply a dense verifiable reward where binary maths verifiers cannot. arXiv: [2607.10474](https://arxiv.org/abs/2607.10474)

Note the acronym collision explicitly in any writing — cite by full title + arXiv ID.

## 7b. 过程验证器与生成式验证器

- **ThinkPRM** (Khalifa et al.): generative PRM that writes a verification CoT labelling every step；trained on only **1% of PRM800K labels (~8k)**, yet beats LLM-as-a-judge and discriminative verifiers on ProcessBench, MATH-500 and AIME'24 under best-of-N and reward-guided search, and beats full-PRM800K discriminative verifiers by 8% OOD on GPQA-Diamond. arXiv: [2504.16828](https://arxiv.org/abs/2504.16828)
- **GenPRM**: explicit CoT + code verification per step；7B GenPRM beats a 72B discriminative PRM on ProcessBench (secondary summary). arXiv: [2504.00891](https://arxiv.org/abs/2504.00891)
- **VersaPRM** (ICML 2025): first multi-domain PRM (law, philosophy, science…). arXiv: [2502.06737](https://arxiv.org/abs/2502.06737)
- Co-evolution: PRIME / TANGO jointly train policy and verifier.

Priority: HIGH — this is where verification is heading, and it plugs directly into both test-time search and RLVP.

## 7c. 理论驱动数据（arXiv:2611.34751 的直接续篇）

- **Gao & Bi, arXiv:2611.34751**: the measurement protocol (length-matched conditions, Recovery Ratio R = (acc_induced − acc_no-theory)/(acc_oracle − acc_no-theory)), planted theorems in custom probability families to separate induction from recall (60% / 48% / ~0% recovery across three families；merging reaches 61% vs 47% best single note), and the token-economics finding (theories save reasoning, not correctness). arXiv: [2611.34751](https://arxiv.org/abs/2611.34751)
- Adjacent: TP-as-a-Judge (§4)；saturation-driven TPTP generation (§4)；F1-Reasoner — verifiable problems synthesised from formal statements.

Priority: HIGHEST. This is the paper's research programme, it is uncrowded, and it compounds: each induced theory becomes training data, each generated family becomes a contamination-free benchmark (§5), and each theory-in-context result becomes a test-time-compute result (§6).

## Sources

Knowledge-map report §2.7. Numbers flagged `index` in the source report unless noted otherwise.
