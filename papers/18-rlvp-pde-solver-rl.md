# 18 · RLVP 类 PDE 求解器 RL

Anchor: **Cai et al., *Reinforcement Learning with Verifiable Physics: Post-training LLMs with Continuous Rewards*** (11 Jul 2026). SFT on a curated bank of teacher PDE solvers → GRPO；hybrid verifier = hard validity gates + continuous rewards from function-space trajectory error against hidden reference solutions + PDE-residual consistency；one policy trained jointly across 8 PDE families；selective zero-shot transfer to held-out PDEs. arXiv: [2607.10474](https://arxiv.org/abs/2607.10474)

Code/checkpoints for the anchor: paper states the solver bank, verifier environment and training recipes "will [be] release[d]" (vLLM + verl)；no public repository link was found on 2026-12-02. The Barnes replication below is the closest open implementation.

## Papers

- **CodePDE** (Li et al., CMU；Flatiron): the paper that frames PDE solving as code generation. Given a natural-language PDE specification it prompts LLMs to produce diverse solvers (finite-difference, finite-volume, spectral；Euler / Runge–Kutta / IMEX time-stepping), then adds code repair, iterative self-refinement and test-time scaling — all without task-specific tuning. Across 16 LLMs, iterative self-debugging raises bug-free solver generation from ~42% to ~86%, and the system beats human experts on 4 of 5 tasks. Code: https://github.com/LithiumDA/CodePDE — arXiv: [2505.08783](https://arxiv.org/abs/2505.08783)
- **DiffPDE / ID-GRPO** (Guo et al., EMNLP 2026 Findings): masked diffusion LM so only erroneous code spans are re-masked and infilled；Iterative Debugging GRPO — multi-round debugging inside a single trajectory with intermediate rewards. On PDEBench it matches/beats same-scale autoregressive models and repairs much faster. Code: https://github.com/GU0vvx/DiffPDE — arXiv: [2608.30532](https://arxiv.org/abs/2608.30532)
- **PDEAgent-Bench** (Hang et al.): the first benchmark specifically for PDE-to-solver code generation — 645 instances across 6 mathematical categories and 11 PDE families, using professional FEM libraries (DOLFINx, Firedrake, deal.II). Evaluation is staged: executability → numerical accuracy → computational efficiency. LLMs often produce runnable code but pass rates collapse once accuracy/efficiency are enforced. arXiv: [2605.09636](https://arxiv.org/abs/2605.09636)
- **RSI-PDEbench** (Lu et al.): 1,001 cases spanning 42 equation templates, including classical *and fractional* PDEs — the closest analogue to nonlocal operators in the set. Tests equation identification from sampled data under noise-free, noisy (50% RMS Gaussian noise) and hard-OOD settings. Its harness shortlists candidate equations by residual loss, refines coefficients/solvers with relative-L² feedback, and applies a validation gate before updating policy/memory；improves pass rate 106–182% over single-run baselines. Code: https://github.com/jeremylu916/RSI-PDE — arXiv: [2611.14949](https://arxiv.org/abs/2611.14949)
- **Barnes replication** (Jarrod Barnes, Oct 2026 — implementation reference, not a peer-reviewed paper): LoRA (rank 32) for Qwen3.5-9B trained by RL against a physics verifier that executes generated programs in a sandbox and compares output to a reference；a solution counts only if it executes, returns the requested array, and its trajectory RMSE / reference range ≤ 1%. On 10 held-out equation families pass@1 rises 9.0% (base) → 55.7%, above larger open models tested with the same verifier. Training used asynchronous GRPO in NeMo RL with a CISPO loss and a MaxRL-style advantage. Model: https://huggingface.co/Jarrodbarnes/qwen3.5-9b-pde-solver ；code: https://github.com/jbarnes850/pde-solver-rl

## What transfers to nonlocal KPP

- *Task framing / prompt spec* (CodePDE): equation + domain + IC/BC + grid as the prompt — add kernel J, its discretisation, and the wave-speed quantity of interest.
- *Solver-bank construction* (CodePDE): its diverse scheme taxonomy is the template for the RLVP SFT bank；for KPP add FFT-convolution, truncated-kernel convolution, explicit/implicit treatment of J∗u − u, and front-tracking.
- *Verifier design* (PDEAgent-Bench): staged gate — copy the staging for KPP (runs → correct array shape/bounds → trajectory error below threshold on a prescribed grid → runtime/memory cap).
- *Training recipe* (DiffPDE ID-GRPO): multi-round debugging with intermediate rewards for the realistic "first solver is almost right" case (kernel normalisation, CFL, boundary wrap-around).
- *Residual-as-shortlist* (RSI-PDEbench): use PDE-residual (including the nonlocal term) to rank candidate solvers before spending reference-solution compute.

## Sources

RLVP report §1. All arXiv IDs verified against arXiv abstract pages in that report.
