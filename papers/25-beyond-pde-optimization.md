# 25 · 非 PDE：优化

One line per paper: verifier (one line) + import for KPP (one line).

## Papers

- **FOARL** (Jiang et al., NeurIPS 2025) — see [23 · Top 8, #6](23-beyond-pde-top8.md). arXiv: [2509.16865](https://arxiv.org/abs/2509.16865)
- **SIRL** (Chen et al.) — see [23 · Top 8, #8](23-beyond-pde-top8.md). arXiv: [2505.11792](https://arxiv.org/abs/2505.11792)
- **HeurAgenix (+ NaDRO) — Yang et al.**: verifier — executed heuristic's solution cost via cost-limited MCTS rollouts；selector's state perception checked against extracted features. Import: (a) POR — train on *rankings* when the verifier scalar is noisy (e.g. residual on a truncated kernel)；(b) CPR — reward correctly characterizing the problem state (kernel tail class, front regime) *before* solving, forcing the theory-induction step. Code: github.com/microsoft/HeurAgenix；NaDRO companion has no arXiv ID — cite via NeurIPS 2025. arXiv: [2506.15196](https://arxiv.org/abs/2506.15196)
- **AutoOR — Motwani et al.**: verifier — solver-execution feedback (executability, feasibility, optimality) on LP/MILP/NLP incl. physics-dynamics NLP. Import: generation–verification asymmetry — generate a *known* travelling wave and backtranslate, rather than solving forward every time；curriculum RL for the cold-start problem (thin-tail/near-Fisher-KPP first, then remove hints). arXiv: [2604.16804](https://arxiv.org/abs/2604.16804)
- **EvoOptiGraph — Kang et al.**: verifier — solver executability + correctness on evolved MILP instances. Import: weakness-driven data–model coevolution — maintain a weakness profile of the solver policy and auto-generate KPP instances targeting exactly those regimes；each hack becomes a diagnostic. arXiv: [2606.26578](https://arxiv.org/abs/2606.26578)
- **SAT-RL — Sun & Meel**: verifier — symbolic solver's verdict (SAT/UNSAT, assignment, model count, MaxSAT objective) via Z3/PySAT/OR-Tools in a sandbox. Import: cleanest "solver as verifier, agent as encoder" template；multi-turn tool rewards — reward productive *refinement* across turns, not just the final answer (maps to iterating on solver code against verifier feedback). Code: github.com/sunjia72/SAT-RL — arXiv: [2610.14402](https://arxiv.org/abs/2610.14402)
- **Vessel Trajectory RLVR — Wang et al.**: verifier — format parsing + hard physical-validity constraints + trajectory quality + hierarchical destination matching. Import: best off-the-shelf reward *template* for the KPP verifier — hard gate + early-weighted process reward (front-shape error, weighted toward the leading edge) + hierarchical outcome reward (coarse: front exists and moves right；fine: speed matches c*). 4B beats 14B — reward-compatible capacity matters more than scale. arXiv: [2606.08633](https://arxiv.org/abs/2606.08633)
- **Filatov et al. — Discrete Action Space for GRPO in Continuous Control**: verifier — simulated closed-loop performance (final distance < 0.3 m, speed < 0.5 m/s) + trajectory jerk. Cautionary tale: a dense reward's global minimum can be a degenerate optimum (jerk term → motionless quadrotor；KPP analogue: constant profile / never-moving front). Audit every reward term's global minimum before training；discretizing the action space (solver strategies, not raw floats) can fix convergence. arXiv: [2607.21626](https://arxiv.org/abs/2607.21626)
- **AlphaEvolve — Novikov et al. (context, not RL)**: verifier — automated evaluators score proposed code diffs；evaluation cascade (cheap checks first). Import: canonical proof a *verifiable evaluator* (not a learned reward model) can drive discovery；copy the evaluation cascade — cheap BC/positivity checks before the expensive full-kernel residual. arXiv: [2506.13131](https://arxiv.org/abs/2506.13131)

## Gap

- **Neural architecture search:** the only LLM-RL NAS candidate found (AutoResearch-RL, arXiv:2603.07300) was **withdrawn by arXiv admin for policy violation** — do not cite as a live result. NAS is otherwise a genuine gap in this sweep.

## Sources

beyond-pde.md §2. All arXiv IDs verified against arXiv abstract pages in that report.
