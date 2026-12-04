# 17 · 无污染「真理解」评测

**Research question.** What does a benchmark look like that *cannot* be passed by memorisation — parametric families with traps, theory-ablation arms, and transfer to unseen parameters — for analysis/probability/PDE, and how do frontier models actually score on it?

## Demonstrations of the gap

- **Putnam-AXIOM** (522 Putnam problems + 100 functional variants): o1-preview 41.9% → drops 19.6pp (46.8% relative) on paired variations；18/19 models drop, 10 with non-overlapping 95% CIs.
- **ASyMOB** (17,092 symbolic challenges): perturbations degrade performance up to −70.3% (average −50.4% for most models；best models −21%). arXiv: [2505.23851](https://arxiv.org/abs/2505.23851)
- **GSM1k vs. GSM8K**: drops up to 8%. **MMLU-CF vs. MMLU**: GPT-4o 88.0% → 73.4%.
- **Contamination as an explanation for RL results — "Reasoning or Memorization?"** (AAAI-26): Qwen2.5's gains on MATH-500/AMC/AIME under RL are partly contamination；on a leakage-free generator (RandomCalculation) only *accurate* rewards beat the base model — random/incorrect rewards do not. This undercuts a wave of 2025 "RL works with random rewards" claims. arXiv: [2507.10532](https://arxiv.org/abs/2507.10532)
- **RLVR generalisation failure, cleanly isolated** (2026 study, secondary summary): a synthetic inversion family (24 functions, 50k items): in-distribution ~91%, held-out functions fine, but on the hardest length shift accuracy falls to 6% and traces switch from derivation to brute-force enumeration — "it learned this batch, not this family".

## What is still open

1. *No standard "understanding" metric.* Perturbation robustness, variant gaps, trap performance, and theory-transfer are each used in one paper；none is a benchmark the field reports alongside accuracy. Teacher-Forced Accuracy (Putnam-AXIOM) scores reasoning traces directly, but is not widely adopted.
2. *The theory-ablation diagnostic is missing.* Gao–Bi's design — oracle theory vs. no theory vs. irrelevant theory vs. examples, length-matched — is a *causal* test of whether a capability is theory-mediated. It has not been generalised into an evaluation suite: for each benchmark problem, what is the minimal theory that makes it solvable, and does the model have it?
3. *Contamination-free evaluation at scale.* Fresh-problem benchmarks (Nemotron-IMO-Bench: 200 novel problems；FrontierMath Open Problems: 14 genuinely unsolved) are expensive and small. Generating *unlimited* fresh instances from a parametric family with traps (Gao–Bi's planted families；Putnam-AXIOM's programmatic variants) is the scalable answer, but no one has built it for research-level (analysis/PDE/probability) mathematics — the home territory.

## Method sketch

Build 10–15 parametric families (each: a theorem, a generator, traps, an exact checker) in analysis/probability/PDE；report for each model: (i) accuracy, (ii) variant gap (original vs. functional variant), (iii) trap accuracy, (iv) theory-ablation gain (oracle theory in context vs. not — the Gao–Bi causal test), (v) token cost. Release as a living benchmark (new parameters per run, like Putnam-AXIOM's unlimited stream).

## What success looks like

A benchmark where frontier models show a *large, interpretable* gap between accuracy and trap/transfer accuracy (as Putnam-AXIOM and ASyMOB did for contest math), adopted as a secondary eval by at least one other lab, and used as the eval for projects #1–#4.

## Verdict

It is the most *mathematically* demanding (designing 10+ true, checkable, non-trivial families in analysis/PDE is a researcher's judgement task) and the least *infrastructure*-demanding — so it is high-value but lower-leverage as a standalone project than #1–#4, which *use* it. Do it first as the eval harness for #1, then spin it out. Ranked #5 of the five directions (the measurement spine).

## Sources

Directions report §2(d) + §4 #5. Numbers flagged `index` in the source report unless noted otherwise.
