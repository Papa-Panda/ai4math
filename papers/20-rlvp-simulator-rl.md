# 20 · RLVP 模拟器驱动 RL

## Papers

- **RLEF: Grounding Code LLMs in Execution Feedback with RL** (Meta AI / FAIR): code generation as a multi-turn interaction where each attempt is run on public tests, failure feedback is inserted into the context, and the model tries again；only the final code is judged on *private* tests, which determine the reward. Trained end-to-end with PPO, it sets SOTA on competitive programming at 8B and 70B while using an order of magnitude fewer samples. arXiv: [2410.02089](https://arxiv.org/abs/2410.02089)
- **SciDesignBench + RLSF** (van Dijk & Vrkic): 520 simulator-grounded inverse-design tasks across 14 scientific domains, each with a frozen forward oracle；settings separate single-shot design from 5- and 20-turn simulator-grounded refinement. Best zero-shot model reaches only 29.0% success. RLSF recipe: SFT (QLoRA, Qwen3-8B) on simulator-generated (goal, design) pairs, then standard GRPO using the forward simulator as the reward. An RLSF-tuned 8B model gains 8–17 pp single-turn success across three domains. arXiv: [2603.12724](https://arxiv.org/abs/2603.12724)
- **DAPO: An Open-Source LLM RL System at Scale** (ByteDance Seed / Tsinghua AIR / HKU / SIA-Lab): Clip-Higher (ε_low=0.2, ε_high=0.28) to avoid entropy collapse；Dynamic Sampling (oversample and keep only prompts with a mix of correct/incorrect rollouts)；token-level policy-gradient loss；overlong reward shaping. Reaches 50 on AIME 2024 with Qwen2.5-32B, beating DeepSeek-R1-Zero-Qwen-32B with half the steps. Code: https://github.com/volcengine/verl — arXiv: [2503.14476](https://arxiv.org/abs/2503.14476)
- **Simia: Simulating Environments with Reasoning Models for Agent Training** (Microsoft — cautionary, do *not* copy the verifier): LLMs can simulate realistic environment feedback without real testbeds/APIs；Simia-RL trains with LLM-simulated feedback, surpassing GPT-4o and approaching o4-mini on τ²-Bench. An LLM-simulated "simulator" is a hallucination risk, not a verifier. Code: https://github.com/microsoft/Simia-Agent-Training — arXiv: [2511.01824](https://arxiv.org/abs/2511.01824)
- **Skopin & Kotelnikov — Improving Small Language Models for Code Generation with RLVR** (small-scale reward-shaping warning): controlled RLVR on MBPP with Qwen3-0.6B / Llama3.2-1B (LoRA), GRPO vs GSPO under unit-test-only, Ruff-linter-only, and combined rewards. Combined reward improves pass@1 up to 13 pp；but static-analysis-only shaping biases the policy toward *shorter* completions that reduce lint errors without improving functional correctness. arXiv: [2605.30478](https://arxiv.org/abs/2605.30478)
- **DeepSeekMath** (Shao et al., Feb 2024), which introduced GRPO — cite for the algorithm, not for PDE content. arXiv: [2402.03300](https://arxiv.org/abs/2402.03300)

## What transfers to KPP

- **Public/private split (RLEF)** — the single most important structural idea: give the policy *public* diagnostics during rollouts (residual on a coarse public grid, front-speed estimate on public times) but compute reward on *hidden* grids/kernels/times it never sees.
- **Training recipe (SciDesignBench/RLSF)**: SFT → GRPO with the simulator as reward is the same skeleton as RLVP, validated outside PDEs — evidence the recipe is not PDE-specific. Benchmark design: frozen forward oracle + difficulty levels + separate horizons is a template for a KPP benchmark (frozen reference solver, difficulty by kernel width / μ / front steepness).
- **GRPO mechanics (DAPO)**: dynamic sampling is the operational fix for all-fail-group problem in a continuous-reward setting；clip-higher preserves exploration over solver schemes (stencil/time-stepper choices) that would otherwise collapse early. Built on verl, the same framework Cai et al. say they use.
- **Shaping warning (Skopin)**: any auxiliary shaping term (code length, style, "smoothness") not tied to physics will be optimised at the expense of physics. Keep auxiliary terms as *penalties gated on* correctness (HERO-style), and monitor generation length / error-type diagnostics, not just pass@1.

## Sources

RLVP report §3. All arXiv IDs verified against arXiv abstract pages in that report.
