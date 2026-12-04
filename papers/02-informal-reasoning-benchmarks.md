# 2 · 非形式化推理与基准

One line: LLMs solving maths problems in natural language (with or without code), graded by final answer or by human/AI judges of full proofs.

## Core problems

- 答案对不等于证明对。答案对、推理错很常见，大多数榜只查答案。
- 榜单饱和。GSM8K、MATH 在前沿已经饱和，不再能区分能力，只好不断发明更新更难的榜。
- 覆盖面偏。竞赛数学（代数、数论、组合、几何）占满榜单，大学和研究数学（分析、PDE、概率、抽象代数）很薄。
- 证明打分难。完整证明的奥运级打分要专家或仔细的 rubric，LLM 评委和人、和彼此都经常不一致。

## Benchmarks

- **MATH** (Hendrycks et al. 2021) — 12,500 competition problems, Levels 1–5, boxed final answer；MATH-500 is the standard test subset。
- **GSM8K** (Cobbe et al. 2021) — 1,319 grade-school word problems；frontier >97%。
- **AIME** — 30 problems/year, integer answers 0–999；2024/2025 sets near-saturated at the frontier (multiple models at/near 100% with tools, harness-dependent)。
- **FrontierMath** (Glazer et al., Epoch AI): 几百道原创未发表、专家出的题，可自动验证；2024 年 11 月上线时最强模型只解出不到 2%；v2 是 2026 年 6 月 12 日的 338 道题，审计后原始题纠正或删了约 42%。arXiv: [2411.04872](https://arxiv.org/abs/2411.04872)
- **OlympiadBench** — 8,476 bilingual multimodal olympiad maths+physics problems；**Omni-MATH** — 4,428 olympiad problems across 33+ subdomains；**HARP** — US competition problems with human-written solutions。
- **Proof-graded: MathArena** (ETH/INSAIT, 2025) — only competitions held after a model's release, human-graded full proofs (USAMO/IMO/Putnam)；**IMO-ProofBench** (DeepMind, 2025) — 60 IMO proof problems scored 0–7；**ProofBench/ProofGrader** — 145 problems, expert-annotated full-proof grading。

## Milestones

- **Gemini Deep Think, IMO 2025 — 35/42，金牌标准**，人打分、自然语言、4.5 小时内，OpenAI 同款实验模型也报了同样分数。对比 AlphaProof 2024 的形式化银牌：非形式化金牌没有机器 checker，对错全靠人打分。

## Priority

MEDIUM. Know the ladder cold (which benchmark measures what, which is saturated, which is contaminated) and use it；do not make "beat AIME/MATH" the research goal. The higher-value play is *creating* benchmarks/tasks in analysis/PDE/probability (your fields), where the benchmark supply is thin and your expertise is decisive. Your own paper's families (pattern waiting times, Burnside/Pólya counting, necklace rearrangement) are ready-made *unpublished* benchmark-style problem families.

## Sources

Knowledge-map report §2.2；directions report §1.2. Numbers flagged `index` in the source reports unless noted otherwise.
