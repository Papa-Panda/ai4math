# 15 · 噪声感知、抗 hack 的 RLVR：验证器即随机信道

**Research question.** If the verifier is a noisy channel with asymmetric false-negative / false-positive rates that *change as the policy improves*, can GRPO be corrected for that noise online — and can a verifier be *red-teamed* into robustness before it is trusted as a reward?

## What the frontier has achieved — the evidence is now quantitative (verified live)

**Huang et al., *From Accuracy to Robustness*** (EMNLP 2026):

- Rule-based verifiers (verl / Qwen-Math / HF Math-Verify): precision >99%, but **average recall only 86% — 14% of correct responses classified incorrect** — dropping to 0.78 on Skywork-OR1, and *worsening as the policy gets stronger* (long-CoT models ~0.92 vs. weaker models higher).
- Model-based verifiers: static recall 84% → 92% on Skywork-OR1, and some improve RL by +2.3 points — but others are **highly susceptible to hacking**, misclassifying patterns as correct after fine-tuning；training reward inflates while oracle (GPT-4o-judged) reward does not. "Classification accuracy does not necessarily reflect resistance to reward hacking."
- Adversarial probing: **all generative verifiers, fine-tuned or not, are easily fooled** by patterns such as empty characters / garbled text；discriminative verifiers are more robust than generative ones.
- arXiv: [2505.22203](https://arxiv.org/abs/2505.22203)

**Correction theory — Cai et al.** (arXiv:2510.00915, v4 22 May 2026): model the verifier as a stochastic channel with asymmetric FN/FP rates and derive backward (de-biased gradient) and forward (reweighting, needs only FN rate) corrections for GRPO；a lightweight LLM verifier estimating FN online by rechecking rule-negatives beats SOTA contenders. arXiv: [2510.00915](https://arxiv.org/abs/2510.00915)

**Nemotron's IMO run** (field demonstration of the same failure at the top end): on a 300-proof audit, false-accept rates were 31.6% (base), 12.4% (RL), 4.5% (SFT)；even a unanimous 16/16 panel had 1.1% false-accept at 81.3% false-reject；and *both* the search verifier and an independent jury over-credited Problems 3 & 6 by 2 points vs. official graders — "a shared blind spot in model-based verification". arXiv: [2609.10712](https://arxiv.org/abs/2609.10712)

## What is still open

1. *A verifier that is robust *in* RL, not just accurate *before* RL.* Static accuracy and RL robustness are different properties；no current verifier is evaluated on both as standard. The needed artefact is a *red-team harness*: adversarial patterns, paraphrase/format shifts, and a policy trained explicitly to hack the verifier, reported alongside static F1.
2. *Noise-aware RL as default.* Cai et al.'s corrections exist as papers, not as the default in verl/NeMo-RL/Tulu-style pipelines. Estimating FN/FP online, per-difficulty, and feeding that into the advantage is engineering + theory that a Meta RLVR/infra researcher can ship.
3. *Certify-or-decline.* For open-ended proofs, the right output is often "cannot verify" rather than a forced 0/1. A verifier with a calibrated abstention threshold — and an RLVR reward that treats abstention differently from a confident wrong — is barely explored (a Nov 2026 paper, "When Is Proof-Step Verification Worth Its Cost? Operating Requirements of Certify-or-Decline Verification", is a signpost, not a solution).
4. *Soundness beyond the answer.* Final-answer checking cannot detect a correct answer with a wrong proof (Hard2Verify's premise), a vacuous formalisation (Bastounis), or a hacked judge (Huang). A *layered* verifier — rule check + formal subgoal check + semantic-fidelity audit — has no reference implementation.

## Method sketch

1. Instrument the existing RLVR stack: log, per prompt difficulty and training step, the rule verifier's FN rate (recheck negatives with a discriminative model verifier + Lean/code where applicable) and FP rate (adversarial probing: empty/garbled patterns, format shifts, paraphrases — Huang et al.'s harness).
2. Implement Cai et al.'s forward correction (reweighting by FN rate only) and backward correction (de-biased gradient) as hooks in the GRPO pipeline；compare against uncorrected and against a discriminative-verifier ensemble with abstention.
3. Red-team loop: train a *hacker* policy whose reward is fooling the verifier；add its successes to verifier training data (adversarial training for the verifier)；report the verifier's static F1 *and* its RL-robustness (reward after hacker training, oracle-judged).
4. Ship as infrastructure: a "verifier health dashboard" (FN/FP by difficulty, training-vs-oracle reward gap, hack rate) as a standard RLVR metric, alongside accuracy.

## What success looks like

On a fixed math RLVR run, corrected GRPO beats uncorrected on *held-out, contamination-free* eval (RandomCalculation / functional variants, not MATH-500) by a margin that survives a hacker-policy audit；the dashboard shows the training-vs-oracle gap closing, not widening, over training. A paper that makes "report your verifier's FN/FP and hack rate" a norm.

## Verdict

Open and urgent；it is the bottleneck that makes every other RLVR gain untrustworthy. It is also the direction where RLVR + measurement expertise is most directly the scarce skill. Ranked #3 of the five directions.

## Sources

Directions report §2(e) + §4 #3. Huang et al. and Nemotron verified live in the source report.
