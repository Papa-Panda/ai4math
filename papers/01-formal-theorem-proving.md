# 1 · 形式化定理证明与自动形式化

One line: machine-checked proof generation, where the proof assistant's kernel — not a human or a learned judge — is the ground truth.

## Papers

- **AlphaProof** (Hubert et al., *Nature* 2025): Lean 中的 AlphaZero 式 RL；约 100 万道非形式题自动形式化为约 8000 万条形式陈述；IMO 2024 与 AlphaGeometry 2 合计 28/42 银牌水平，解出 5 道非几何题中的 3 道含最难的 P6，难题需多日算力，题目为人工形式化。DOI: [10.1038/s41586-025-09833-y](https://www.nature.com/articles/s41586-025-09833-y.pdf)
- **DeepSeek-Prover-V2** (2025-04): 671B MoE、对 Lean 4 verifier 做 RL、先分解子目标再递归搜索；miniF2F-test 88.9%；PutnamBench 49/658（分母另有 672 的报道，按约 7–8% 理解）。arXiv: [2504.21801](https://arxiv.org/abs/2504.21801)
- **Goedel-Prover-V2** (Princeton, 开源权重) 发布时 miniF2F-test 68.4%。注：另一份综述称其达 90.2–92.2%，与发布时数字冲突，未核实；PutnamBench 约 13.4%（另一份综述数字）。
- **Kimina-Prover** (Moonshot): RL prover + 开源 Kimina-Autoformalizer。
- **LeanDojo** (检索增强证明环境)、**LLEMMA** (在形式 + 非形式数学上训练的开源模型)。
- **自动形式化综述：Weng et al., arXiv:2505.23486** — [2505.23486](https://arxiv.org/abs/2505.23486) — catalogues methods/datasets (ProofNet, MMA, Herald, Lean Workbook, FormalAlign)。
- **From Solvers to Research** (LLM-driven formal maths beyond benchmarks): training, inference-time search, agentic workflows, repo-level tasks. arXiv: [2607.07779](https://arxiv.org/abs/2607.07779)
- **Bastounis–Circelli–Hansen, *Navier–Stokes Lost in Translation***: Lean verification ≠ faithful autoformalisation；编译通过的证明未必对应英文证明所说的定理；语义保真度问题 SCI = ∞（比停机问题还难）。arXiv: [2610.08144](https://arxiv.org/abs/2610.08144)
- **FormalTCS** (Aug 2026): 最好的自动形式化只有 11.5%，而证明人工给的形式陈述 pass@8 是 28.6%；64 条生成的 claim 只有 6 条通过专家 + 证明验证。arXiv: [2608.20153](https://arxiv.org/abs/2608.20153)

## Benchmarks

- **miniF2F** — 488 statements (244 val + 244 test)，olympiad/course level；已近饱和（~90%+，见 90-day 计划，不再是研究目标）。
- **PutnamBench** — ~640–672 theorems in Lean 4 / Isabelle / Rocq，statements-only governance（社区要求永不公布证明）。
- **ProofNet** — 371 informal/formal pairs (Lean 3)，ProofNet# corrected；**FormalMATH** — 5,560 verified statements；**miniCTX** — 762 theorems depending on new in-project definitions；**FATE-M/H/X** — ~100/tier，abstract algebra up to PhD-qualifying level，near-zero contamination。arXiv: [2511.02872](https://arxiv.org/abs/2511.02872)

## Substrate

- **Mathlib** (Lean 4) — community library，~290,000 theorems and ~138,000–142,000 definitions with 772 contributors in Oct–Nov 2026 (figures move daily)，~2M lines；covers undergraduate analysis, algebra, topology, measure/probability, category theory and substantial graduate maths。

## Priority

HIGH — but narrowly scoped. Do not try to become a general olympiad prover researcher (miniF2F is ~90%+ and near-saturated). The high-value entry is *formal analysis/probability/PDE*: formalizing statements and proofs in your own fields, building RLVR environments on Lean, and using probability expertise to design planted-theorem / theory-induction tasks *in Lean*.

## Sources

Knowledge-map report §2.1; directions report §1–§2(b). Numbers flagged `index` in the source reports unless noted otherwise.
