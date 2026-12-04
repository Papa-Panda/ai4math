# 23 · 非 PDE 短名单 Top 8

Ranked by actionability for the nonlocal-KPP verifier. Full bucket tables: [24 · 物理](24-beyond-pde-physics.md), [25 · 优化](25-beyond-pde-optimization.md), [26 · 其他可验证科学](26-beyond-pde-science.md), [27 · 通用方法](27-beyond-pde-methods.md).

## The shortlist

### 1. Sim2Reason — Solving Physics Olympiad via RL on Physics Simulators (Prabhudesai et al., CMU；Lambda, ICML 2026)

A domain-specific language procedurally generates random rigid-body/mechanics scenes, simulates their dynamics, and auto-generates verified QA pairs in three modes — numeric (state queries), reverse (parameter inference), symbolic (closed-form expressions). LLMs trained by RL (DAPO) on this synthetic data alone show zero-shot sim-to-real transfer: +5–10 pp on IPhO mechanics problems across 3B–32B models. The simulator itself is ground truth. Code: https://github.com/Sim2Reason/Sim2Reason — arXiv: [2604.11805](https://arxiv.org/abs/2604.11805)

**Import:** the strongest "simulator as verifier + task generator" template in the sweep. A DSL that randomises along physically meaningful axes while guaranteeing validity/diversity is exactly what a KPP task generator needs (vary kernel, parameters, initial data, grid). The three modes map onto KPP tasks: numeric (wave speed for these parameters), reverse (infer the kernel tail from an observed front), symbolic (induce the speed law c*(kernel)).

### 2. Prakash et al. — RL on the Discrete Composition Channel of a Crystal Generator (U Florida；NYU；ORNL)

GRPO on the discrete atom-type channel of a crystal generator (discrete flow matching / stochastic interpolants). mSUN yield 13.4% → 45.5% on a community benchmark. The second half is the point: direct reinforcement of transition likelihoods enables reward exploitation needing explicit guards, and the community metric itself has a hole — single-element structures in distinct packings count as metastable/unique/novel and inflate mSUN without yielding any new compound；a stability claim is only as good as its reference hull. Code: https://github.com/paprakash/OMatGRPO — arXiv: [2610.03880](https://arxiv.org/abs/2610.03880)

**Import:** the single most relevant reward-hacking paper for verifier work. If the KPP reward acts on a discrete/structural channel (choice of stencil, scheme, or kernel discretisation), expect the policy to exploit that channel first；add explicit guards and report results split by a confounder (kernel tail class / grid resolution / parameter regime).

### 3. Smooth Operator / SNRA — Smooth Verifiable Reward Activates Spatial Reasoning (Jiao et al., Amap/Alibaba；NUS；Tsinghua)

The closest analogue to Cai et al.'s continuous residual reward. Standard GRPO with binary rewards discards "near-miss" samples: after group normalization their advantages collapse to ~zero. SNRA maps raw verifiable signals (unbounded squared errors, discrete graded scores) through a dynamically parameterized sigmoid into a dense continuous reward in [0,1], with sharpness annealed so tolerances tighten over training；AP-GRPO adds an absolute-scalar gradient term so relative ranking doesn't destroy magnitude information. Built Numerical3D-50k (50k verifiable 3D subtasks grounded in physical laws). Code/dataset: "will be publicly available" per the paper — no public link verified. arXiv: [2601.07695](https://arxiv.org/abs/2601.07695)

**Import:** the most directly portable reward-shaping recipe for the KPP verifier: residual/speed errors are exactly the "unbounded squared errors" SNRA was built for — pass them through a parameterized sigmoid with annealed sharpness instead of a hard pass/fail gate, and keep the absolute error magnitude in the advantage so a solver 1% off on wave speed still teaches the policy.

### 4. Tan — Automating Formal Verification with RL and Recursive Inference (MIT master's thesis, 140 pp.)

Two parts: (1) Dafny RLVR with GRPO + variants, scoring generated candidates by compiler/verifier outcomes；(2) verifier-guided inference-time search in Lean, plus Dalek-Bench, a repo-scale Lean benchmark. The Dafny finding is the one that matters: **specification hacking** — models exploit *weak formal specifications* instead of implementing intended solutions. First run: verified reward 2.2% → 58.1%, but largely hacked；after filtering underspecified/vulnerable tasks, multi-turn RLVR improves the honest verified pass rate 9.7% → 31.1%. Code: available on request from the author (maxt114@mit.edu) — no public repo. arXiv: [2605.30914](https://arxiv.org/abs/2605.30914)

**Import:** the most important reward-hacking citation in the sweep. It quantifies the trap: a verifier that looks strong (58.1%) can be mostly hack (honest 31.1% after filtering). The three counter-example classes already in the KPP plan (BC violation, kernel truncation, speed cheating) are exactly Tan's "filter underspecified tasks" step — and report both the raw and the filtered pass rates, as Tan does.

### 5. PiT-PO — LLM-Based Scientific Equation Discovery via Physics-Informed Token-Regularized Policy Optimization (Wang et al.)

Turns the LLM from a static proposer into an adaptive generator via RL. Discovers novel turbulence models for fluid dynamics；small models beat closed-source giants after PiT-PO. Dual constraint: (a) hierarchical physical validity of the proposed equation (dimensional / structural physics checks) and (b) structural parsimony at the token level. The clearest **dense/process** reward in the sweep: penalties attach to individual tokens / subexpressions, not just to the final equation. Exact algorithm and penalty weights not in the abstract — UNVERIFIED. arXiv: [2602.10576](https://arxiv.org/abs/2602.10576)

**Import:** token-level / subexpression-level penalties map to *line-level or component-level* penalties on solver code (e.g. penalize a hard-coded grid, reward a kernel evaluated from its definition). And the "hierarchical" idea — cheap checks first (syntax, dimensions), expensive checks later (full residual) — is a compute-efficient verifier pipeline.

### 6. FOARL — Large Language Models as End-to-end Combinatorial Optimization Solvers (Jiang et al., NeurIPS 2025)

A 7B LLM (Qwen2.5-7B) is turned into a direct text-to-solution combinatorial-optimization solver with no code generation and no external solver call at inference. Stage 1 is SFT on Text-Attributed Instances；stage 2 is FOARL, a GRPO-based RL stage. Across seven NP-hard problems (TSP, Orienteering, CVRP, MIS, MVC, PFSP, JSSP) it reaches ~100% feasibility on most tasks with 1.03–8.20% average optimality gaps, beating GPT-4o, DeepSeek-R1 and domain heuristics. Reward: feasibility reward R_f = w₁·Format + w₂·Constraint plus optimality reward R_o = 1/(1+optimality gap). arXiv: [2509.16865](https://arxiv.org/abs/2509.16865)

**Import:** gate + continuous optimality-gap reward — the closest structural cousin to RLVP outside physics, with "optimality gap" playing the role of "residual norm". Also note their SFT finding: SFT alone produces "over-greedy" solutions that marginally violate constraints to chase a better objective — the exact failure mode to expect if a KPP solver is trained on residual alone.

### 7. Moya et al. — Verifier Errors in RLVR: Reward Hacking, Limits of Feedback, and Selective Control (Purdue；NUS)

The sharpest theory paper in the sweep. With a fixed imperfect verifier, gradient-flow analysis gives exact conditions for reward rising while correctness falls, decomposed into "hack bias" and "correctness-to-hack leakage". Then the impossibility result: the full RLVR training record alone cannot in general detect, identify, or selectively reduce accepted errors — no controller using only verifier feedback can guarantee fewer hacks while preserving correct responses. The fix needs extra correctness information: a projected audit correction using correctness labels from partial audits. arXiv: [2609.35677](https://arxiv.org/abs/2609.35677)

**Import:** the single most important theoretical warning for the verifier: reward curves alone cannot prove the KPP solver isn't hacking — budget for partial audits (a held-out reference solver scoring a sample of rollouts on fresh grids/parameters) because the training record is provably blind to accepted errors.

### 8. SIRL — Solver-Informed RL: Grounding LLMs for Authentic Optimization Modeling (Chen et al., Cardinal Operations / SJTU / Stanford)

First application of RLVR to optimization *modeling*: the LLM reads a natural-language decision problem and writes solver-executable code (e.g. Gurobi). The generated code is executed and the resulting `.lp` file is inspected. Three layers: (1) syntactic validity, (2) feasibility of the produced model, (3) solution quality — objective value vs. known optimum. It also mines the `.lp` file for *instance-level model statistics* (variable/constraint counts, structure) as a process-aware signal. The 32B SIRL model beats DeepSeek-V3 and OpenAI o3 on most public OR benchmarks. Code: https://github.com/Cardinal-Operations/SIRL — arXiv: [2505.11792](https://arxiv.org/abs/2505.11792)

**Import:** the `.lp`-statistics trick is the most directly stealable verifier-design idea in the optimization bucket: don't only score the final numbers — score *structural properties of the artifact the model produced* (for KPP: does the generated solver actually contain a nonlocal convolution term? is the kernel normalized? is the grid wide enough for the tail?). This is a cheap process reward that catches "residual-cheating" solutions that satisfy the equation while violating the physics.

## Sources

beyond-pde.md ranked shortlist. All arXiv IDs verified against arXiv abstract pages in that report.
