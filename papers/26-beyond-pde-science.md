# 26 · 非 PDE：其他可验证科学

One line per paper: verifier (one line) + import for KPP (one line).

## Chemistry

- **RetroDFM-R — Zhang et al.**: verifier — rule-based reactant exact-match + format compliance, plus a generative reward model scoring the reasoning trace. Import: separation to copy — hard exact-match gate + format gate, with any soft/learned scorer strictly subordinate and capped. arXiv: [2507.17448](https://arxiv.org/abs/2507.17448)
- **RetroReasoner — Ko et al.**: verifier — round-trip accuracy: predicted reactants fed to a forward model must regenerate the product. Import: round-trip verification is the closest chemistry analogue of the residual check — verify by *running forward* through an independent model and credit any valid route, not just the known one. arXiv: [2603.12666](https://arxiv.org/abs/2603.12666)
- **Retro-Expert — Li et al.**: verifier — multi-stage rule-based rewards over the decision path；specialist models constrain the proposal space. Import: "constrain the proposal space with a trusted specialist" — let theory (minimal-speed bounds, far-field asymptotics) define the admissible decision space *before* RL, cheaper than detecting hacks after the fact. Stage definitions UNVERIFIED in detail. arXiv: [2508.10967](https://arxiv.org/abs/2508.10967)
- **MPPReasoner — Zhuang et al.**: verifier — principle-guided rule-based rewards grading application of chemical principles, structure analysis, logical consistency. Import: only chemistry entry rewarding *principle application in the trace* — KPP analogue: reward the solver code for invoking the right theory (linear spreading speed, kernel tail condition). Risk: hand-written rules can be gamed by keyword incantation；needs adversarial testing. arXiv: [2510.10248](https://arxiv.org/abs/2510.10248)
- **LLMol — Ouyang et al.**: see [24 · 物理](24-beyond-pde-physics.md). arXiv: [2607.19044](https://arxiv.org/abs/2607.19044)

## Materials

- **MatInvent — Chen et al.**: verifier — target property values/windows (+ DFT in multi-objective case, UNVERIFIED)；synthesizability scores. Import: KL-to-prior regularizer as the cheapest anti-hacking device；MDP framing — treat solver-construction steps as sequential decisions with intermediate checks, not one terminal verdict. arXiv: [2511.03112](https://arxiv.org/abs/2511.03112)
- **CrystalReasoner — Wu et al.**: verifier — dense multi-objective reward over physical validity, chemical consistency, thermodynamic stability. Import: "thinking tokens as physical priors" — require the solver generation to first state theoretical priors (kernel tail class, expected speed regime, far-field values) as checkable commitments；disagreement between stated regime and computed speed is a detectable inconsistency. arXiv: [2605.14344](https://arxiv.org/abs/2605.14344)
- **Dang et al. — Synthesizability-Aware Materials Generation**: no arXiv ID found — UNVERIFIED (ICML 2026 proceedings). Verifier — target properties + synthesis feasibility (precursor availability from a synthesis-planning model). Import: "second verifier for a different desideratum" — residual checks *correctness*；a second independent verifier checks *usability* (bounded runtime? no hard-coded grid?). Two verifiers with different failure modes are much harder to hack jointly.
- **Mat-Pref — Leung et al.**: verifier — DFT-grounded correct answers (Materials Project) across three splits: in-distribution / held-out-family / cross-property transfer. Import: split design is the template for generalization tests (seen kernel tails vs unseen kernel class vs cross-property transfer)；"makes correct answers modal, not merely reachable" is the right GRPO success criterion — pass@k is not enough. arXiv: [2606.21830](https://arxiv.org/abs/2606.21830)

## Protein

- **ProteinZero — Wang et al.**: verifier — ESMFold structural guidance + self-derived ddG stability predictor；KL + embedding diversity regularizer. Import: fast proxy pair for training volume + expensive check for evaluation only；KL anchor + diversity regularizer is the mitigation for the proxy-vs-audit gap. arXiv: [2506.07459](https://arxiv.org/abs/2506.07459)
- **ProtRL — Stocco et al.**: verifier — external fitness predictors, ultimately wet-lab binding (16/22 bound, 9× WT). Import: verifier hierarchy — cheap in-silico reward for volume, expensive ground truth for validation/recalibration；<100 lab tests shows verifiable rewards can be sample-efficient when the reward is the real objective. arXiv: [2412.12979](https://arxiv.org/abs/2412.12979)
- **ResiDPO / EnhancedMPNN — Xue et al.**: verifier — AlphaFold pLDDT per-residue confidence as preference signal. Import: per-component decoupling — optimize hard where the candidate is bad, KL-anchor where already good；analogue is per-region residual decomposition (far field / front / transition zone) with local penalties, not one global scalar. arXiv: [2506.00297](https://arxiv.org/abs/2506.00297)

## Equation discovery / symbolic regression

- **SR-Scientist — Xia et al.**: verifier — equation *as executed code* against data (numerical fit, symbolic accuracy, out-of-domain generalization). Import: "equation as executable code, verified by running it" is structurally identical to "solver as executable code, verified by running it"；out-of-domain generalization as a first-class metric = the held-out kernel-family test. RL reward formula UNVERIFIED. Code: github.com/GAIR-NLP/SR-Scientist — arXiv: [2510.11661](https://arxiv.org/abs/2510.11661)
- **SymbolicLM — Yao et al.**: verifier — numerical-symbolic fit with physical descriptions；structural recovery (right equation form) is the headline metric. Import: structure recovery, not just fit, is the theory-induction angle in miniature — a solver that fits the numbers but encodes the wrong wave-speed law is a failure. arXiv: [2609.33594](https://arxiv.org/abs/2609.33594)
- **LLM-SR — Shojaee et al. (context/baseline, NOT RLVR)**: verifier — data fit after parameter optimization；no training-time reward. Import: the null hypothesis — strong prompting + search over a good verifier may already get most of the gain；RL must prove it adds generalization (new kernel families), not just in-distribution fit. Run this baseline first. Code: github.com/deep-symbolic-mathematics/LLM-SR — arXiv: [2404.18400](https://arxiv.org/abs/2404.18400)

## Formal verification

- **Re:Form — Yan et al.**: verifier — Dafny compiler + verifier (Z3-backed) + graded scale: syntax error / correct / verified / verified-with-superior-specification. Import: graded-verifier idea — don't make the reward binary: four tiers (non-executable / runs but BCs violated / residual passes / residual passes *and* generalizes to a held-out kernel), top tier reachable only by genuinely correct solvers. Code: github.com/Veri-Code/ReForm — arXiv: [2507.16331](https://arxiv.org/abs/2507.16331)
- **Tan thesis (Dafny RLVR)** — see [23 · Top 8, #4](23-beyond-pde-top8.md). arXiv: [2605.30914](https://arxiv.org/abs/2605.30914)

## Sources

beyond-pde.md §3. All arXiv IDs verified against arXiv abstract pages in that report.
