# 12 · AI4Math 与 AI4Science 的关系 + 进入 AI4Science 的切入点

## How they relate — three roles, all true at once

1. **Mathematics as testbed / proving ground (the historical fact).** Tao: math went first because of three properties — objective verifiability, full digitizability, and a large high-quality digital literature. "In mathematics a proof can be verified, in the limit mechanically by a proof assistant, so hallucination stops mattering wherever checking is cheap." Frontier labs therefore prioritized math over applications lacking one of these features.
2. **Mathematics as foundation / language (the structural claim).** PDEs are "a central language of the physical sciences" (Cai et al., RLVP abstract, arXiv:2607.10474)；physics, chemistry, and climate are written in differential equations, optimization, symmetry, and statistics. A math-trained model that can manipulate those objects is manipulating science's native representation.
3. **Mathematics as a separate track with its own ends (the caution).** Tao's Math 2.0 argument: problem-solving was only ever an *indicator* of understanding；optimizing the indicator alone becomes harmful once proofs are abundant. Science differs irreducibly: its verifier is the world (an experiment, a synthesis, a patient), which is slow, expensive, and noisy — unlike Lean. AI4Science therefore cannot simply inherit AI4Math's flywheel；it must *build* cheaper verifiers (simulators, surrogates, self-driving labs) first.

In short: math is the cheapest place to learn *how to verify and how to reason*；science is where verification is expensive and therefore where the methods must be re-earned domain by domain. The transfer is of *methods* (RLVR, verifiers, synthetic-data flywheels, inference-time search), not of *content*.

## Ranked entry points for this profile

### 1 · Scientific computing / PDE solver RL (RLVP)

Direct port: PDE residual + function-space error is a *continuous* verifier, replacing binary math answer-checking；math PhD judges discretization, stability, boundary treatments；infra skill runs the simulation flywheel.

- **Cai et al., arXiv:2607.10474** — "RLVP improves over both pre-trained and supervised-only baselines … shows zero-shot improvement transfer to held-out PDEs … smaller LLM post-trained with RLVP can outperform prompting a frontier model". arXiv: [2607.10474](https://arxiv.org/abs/2607.10474)
- First steps: (a) replicate Cai et al. RLVP on 2–3 PDE families with a small policy；(b) build a hybrid verifier (hard executability + continuous physics reward) as a reusable library；(c) test zero-shot transfer to held-out PDEs；(d) partner with DOE Genesis AI4HPC (Argonne) or a fusion/weather group that owns a simulator.

### 2 · Materials / chemistry generative design with simulation verifiers

Verifier is DFT / molecular simulation — expensive but checkable；math = symmetry, diffusion, optimization, property-conditioned generation；flywheel = propose → simulate → retrain.

- **MatterGen** (*Nature* Jan 2025): generative inorganic materials conditioned on properties. A-Lab correction lesson: do not claim discovery without independent synthesis.

### 3 · Formal / symbolic science + equation discovery

Closest to current work: Lean/formal methods, theory induction, verifier design；PDE/equation discovery has the same evidence-view gaming risks as math verification.

- **Oikonomou & Raonic, arXiv:2611.01334**: verifier verdict can flip with choice of numerical summary. arXiv: [2611.01334](https://arxiv.org/abs/2611.01334)
- First steps: port the Gao & Bi theory-induction protocol to a science domain (plant a known law, measure recovery ratio)；build a verifier for sparse PDE discovery robust to discretization-error gaming.

### 4 · Weather / climate neural operators

Most operational AI4Science domain；PDE + data flywheel at scale；infra skill is decisive (100k-GPU clusters, 5 km global forecasts). Engage ECMWF AIFS / NVIDIA Earth-2 open ecosystems rather than building a model from scratch.

### 5 · Computational biology — process verifiers, not wet-lab

Biology has the most funding/data (\$1.8B open-data push；ESM lineage is Meta-adjacent), but wet-lab verification is slow and math-fit is weakest；the *computational* slice (validity of analysis pipelines) is a verifier problem.

- **SciencePRM** (Stanford CS224R, 2026): process arms beat outcome-only on an independent rubric (52% vs 25%). Do **not** start by owning a wet-lab program.

### 6 · Agentic co-scientist / autonomous-lab infrastructure

Highest leverage *if* paired with a lab, but lowest standalone math-fit；the contribution is the flywheel/infra (orchestration, memory, verification, data curation), not domain science. Join an existing loop (DOE Genesis project, Lila/Periodic-style lab, or Microsoft Discovery) as the verification/infra person；publish the loop's failure modes, not just its successes.

## Cross-cutting first steps (applies to all ranks)

1. **Pick one verifier you can run in minutes, not weeks.** In math it was Lean/answer-checking；in science the equivalent is a PDE solver, a DFT surrogate, or a simulator. If you cannot run the verifier cheaply, you have no RLVR flywheel.
2. **Port the theory-induction experiment to science** (Rank 3, cheapest): it reuses arXiv:2611.34751 directly, produces a publishable result in months, and tests whether "theories are worth the reasoning they save" holds outside math.
3. **Treat the mid-training corpus as the transfer vehicle:** add physics-worded math, formal statements, and simulation-code traces to the textbook/paper corpus, and evaluate transfer on GPQA/LiveCodeBench from the first checkpoint.
4. **Partner, don't solo:** every 2026 AI4Science win cited above has a lab/instrument partner. The DOE Genesis portfolio is the clearest map of who owns the instruments.

## Sources

Future report §4–§5. Numbers flagged `index` in the source report unless noted otherwise.
