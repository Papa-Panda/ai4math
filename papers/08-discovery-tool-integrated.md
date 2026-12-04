# 8 · 数学发现与工具集成推理

One line: LLMs plus search, code execution and symbolic engines, aimed at finding something new — a construction, a better bound, a counterexample — rather than solving a set problem.

## Papers / systems

- **FunSearch** (DeepMind, Dec 2023): LLM + evolutionary program search, new cap-set lower bounds, computer-verified.
- **AlphaEvolve** (May 2025): 4×4 matrix multiplication in 48 scalar multiplications (down from 49), improved bounds for 11 kissing numbers. At scale: **Georgiev, Gómez-Serrano, Tao & Wagner, "Mathematical exploration and discovery at scale"** — 67 problems in analysis, combinatorics, geometry, number theory；rediscovered most best-known solutions, improved several；combined with Deep Think + AlphaProof. arXiv: [2511.02864](https://arxiv.org/abs/2511.02864)
- **AlphaGeometry** (*Nature* 2024): 25/30 IMO geometry problems, LLM proposes constructions + symbolic deduction engine proves.
- **Equational Theories Project / Tao's PFR**: large-scale human–AI formal collaboration in Lean；all 22,028,942 implications among 4,694 magma laws decided, Lean-verified.
- **FrontierMath: Open Problems and FrontierMath: Erdős** (launched Sep 2026): open problems tracked as benchmarks, Erdős answers must be proved in Lean.

## Caution on 2026 claims

The reports list current-to-Nov-2026 AI involvement in settling several named problems (unit-distance disproof, cycle double cover, Jacobian-conjecture counterexample, Fermat's Last Theorem formalized, a claimed Riemann Hypothesis Lean proof, a Navier–Stokes Millennium claim). Several of these are recorded *with explicit caveats* — machine-check accepted but no independent expert has read the proof, or no expert has verified the claim. **Do not cite any of them as established mathematics** without checking the primary source and its verification status at the time of writing.

## Priority

MEDIUM (opportunistic). A strong second act once the theory-driven programme (§7c) is running: use induced theories + code search to hunt for counterexamples/constructions in probability/PDE, with Lean or a numeric checker as the verifier.

## Sources

Knowledge-map report §2.8；future report §1.1. Numbers flagged `index` in the source reports unless noted otherwise.
