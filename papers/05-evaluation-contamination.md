# 5 · 评估与污染

One line: the subfield that decides whether any other subfield's numbers mean anything.

## Papers

- **Raiyan et al., *Artificial Intelligence for Mathematical Reasoning: An Integrated Survey***: catalogues saturation, contamination, reporting mismatches, pass@1 vs majority vs verifier-assisted pass@k. arXiv: [2606.08728](https://arxiv.org/abs/2606.08728)
- **Contamination systematic review** (GEM 2026, ACL Anthology): 55 studies to late 2025；four-tier taxonomy (Exact / Syntactic / Semantic / Task-level)；five detection families (string matching, likelihood-based, membership inference, LLM-prompted, benchmark auditing)；**no detection method is consistently reliable**；inflation estimates **~6–40%** depending on benchmark/setting；instruction tuning is a persistent blind spot and RL/post-training contamination auditing is "only beginning to mature". Cited within: Inference-Time Decontamination inflates GSM8K by up to 22.9% and MMLU by up to 19.0%；ConStat finds ~27% contamination effect for InternLM-2-Math-7B on GSM8K.
- **Unified evaluation survey** (ICML 2026 AI for Math Workshop): 30+ benchmarks released 2024–early 2026；six evaluation paradigms (symbolic checker, formal verifier, LLM-as-judge, PRM/ORM, human grading, hybrid generative verifier)；on a shared 150-proof corpus, cross-paradigm Cohen's κ is only **0.04–0.28**, with correlated over-acceptance between LLM-judge and PRM signals in 48% of disagreements.
- **Putnam-AXIOM** (522 Putnam problems + 100 functional variants): o1-preview 41.9% → drops 19.6pp (46.8% relative) on paired variations；18/19 models drop, 10 with non-overlapping 95% CIs.
- **ASyMOB** (17,092 symbolic challenges): perturbations degrade performance up to −70.3% (average −50.4% for most models；best models −21%). arXiv: [2505.23851](https://arxiv.org/abs/2505.23851)
- **Reasoning or Memorization?** (AAAI-26): Qwen2.5's gains on MATH-500/AMC/AIME under RL are partly contamination；on a leakage-free generator (RandomCalculation) only *accurate* rewards beat the base model — random/incorrect rewards do not. arXiv: [2507.10532](https://arxiv.org/abs/2507.10532)
- **RLVR generalisation failure, cleanly isolated** (2026 study, secondary summary): a synthetic inversion family (24 functions, 50k items): in-distribution ~91%, held-out functions fine, but on the hardest length shift accuracy falls to 6% and traces switch from derivation to brute-force enumeration — "it learned this batch, not this family".

## Defences that work

Unpublished problems (FrontierMath)；post-cutoff / live benchmarks (MathArena — only post-release competitions；AIME 2025/2026；LiveBench — monthly refresh)；private held-out sets and statements-only governance (PutnamBench)；n-gram/embedding decontamination of training data；paraphrase-resistance and partial-prompt probes as contamination screens；reporting the full harness (temperature, samples, tools, budget) alongside the number.

## Priority

HIGH. Cheap to learn relative to its value, and it protects everything else: a single contaminated eval can invalidate a paper. It is also a publishable contribution in itself — e.g. contamination auditing of RLVR training data, or planted-theorem eval design as a general method. The planted-theorem design in arXiv:2611.34751 is itself a contamination control: problems that cannot have been memorised because they did not exist.

## Sources

Knowledge-map report §2.5；directions report §2(d). Numbers flagged `index` in the source reports unless noted otherwise.
