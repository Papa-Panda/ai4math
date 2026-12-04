# 14 · Lean 过程验证器（Hard2Verify 缺口）

**Research question.** Can step-level verification of *open-ended* proofs be made sound by grounding each step in a formal subgoal — decomposing an informal proof into claims, autoformalising each claim *with a fidelity audit*, and discharging it in Lean / by exact computation — and does that verifier, used as a dense RLVR reward, beat outcome-only RLVR on held-out olympiad/research problems without being hackable?

## What the frontier has achieved

- *Formal:* Lean kernel checking is sound conditional on its small trusted core: a compiling proof with no `sorry`/extra axioms is a proof *of the formal statement*. MiniF2F ~99%, PutnamBench up to 70% (Hilbert). ETP resolved 22M implications Lean-verified.
- *Informal step-level:* **ProcessBench** (Zheng et al., Dec 2024；3,400 expert-annotated cases, earliest-error F1) is the standard；Qwen2.5-Math-PRM-72B reached 78.3 there. Newer methods push it: **ScalePRM/SPARK** 67.5 F1 (vs. 66.4 reference-guided, 61.9 GPT-4o as critic) by scaling verification compute without ground truth；**TIPS** (arXiv:2609.36641, reported) 85.2 F1 on ProcessBench with a 4B model and only 3.2k outcome-labelled trajectories. **FoVer** (May 2025, v3 Apr 2026) synthesises PRM data from formal verification (Z3/Isabelle) and generalises to informal math. **ReProbe** (ACL 2026) replaces a 1.5–8B PRM with a <10M probe on frozen-LLM hidden states, matching/beating PRMs. arXiv: [2412.06559](https://arxiv.org/abs/2412.06559) (ProcessBench)；[2505.15960](https://arxiv.org/abs/2505.15960) (FoVer)；[2609.36641](https://arxiv.org/abs/2609.36641) (TIPS)

## What is still open — the sharpest gap in the field

1. *The Hard2Verify collapse.* On **Hard2Verify** (ACL 2026) — 500+ hours of PhD annotation, 1,860 steps / 200 responses, 78.5% open-ended, frontier-model responses — Qwen2.5-Math-PRM-72B drops **78.3 → 37.3**, and models scoring 60%+ on ProcessBench "are unable to crack 20% on Hard2Verify". Weaker verifiers mark nearly every step correct. ProcessBench measures first-error localisation on mostly short-answer problems；it does *not* measure verification of open-ended proofs where a step must be *sufficiently supported*, not merely correct. **No open verifier is good at frontier open-ended proof verification.**
2. *Semantic fidelity — the Bastounis critique.* Bastounis et al. (arXiv:2610.08144) show a compiling Lean proof need not correspond to the natural-language proof: autoformalisation can quietly strengthen hypotheses, change definitions, or prove a different theorem. They argue faithful translation is SCI = ∞. **There is no standard, scalable audit for "does this Lean proof prove *this* English claim?"** — only comparator tools, axiom checks (`sorry`-free, only 3 standard axioms), and human reading.
3. *Autoformalisation is the bottleneck, not proving.* FormalTCS: best model 11.5% on translating NL claims to formal statements vs. 28.6% pass@8 proving human-provided formal statements. arXiv: [2608.20153](https://arxiv.org/abs/2608.20153)
4. *Dense reward that actually helps RL.* Dense PRM rewards bring limited improvement over outcome baselines, because PRMs measure "could this step lead to a correct final answer", not "is this step correct". Using a PRM as an RLVR reward without that distinction trains *plausible-looking* reasoning.

## Method sketch

1. Decompose: Hilbert-style (informal reasoner proposes lemma decomposition；formal prover discharges subgoals) — but turn it *inward*: the verifier, not the solver, does the decomposition.
2. For each step: (i) formalise the step's claim；(ii) fidelity audit — check the formal statement against the English step (comparator tools, axiom/`sorry` scan, a second model asked to *falsify* the translation by finding a counterexample to the formal claim that is not a counterexample to the English claim, Bastounis-style)；(iii) discharge in Lean / SymPy / exact code, or mark "unverified" (certify-or-decline, not forced 0/1).
3. Train a generative PRM / critic *distilled from* these grounded labels (FoVer-style: formal tools as the labeller), not from MC rollouts or human labels.
4. Evaluate on Hard2Verify (target: beat the 37.3 ceiling of the best PRM；report per-step precision/recall, not just first-error F1) and on Nemotron-IMO-Bench-style novel problems；then use it as a dense reward in GRPO and measure *oracle* reward (held-out human/Lean audit) vs. training reward divergence — the Huang et al. hacking test.

## What success looks like

Hard2Verify first-error accuracy materially above the best open PRM, false-accept on a Nemotron-style 300-proof audit below the SFT verifier's 4.5% at comparable recall, and an RLVR run where dense grounded reward beats outcome-only on held-out *variant* problems (Putnam-AXIOM style) with no training-vs-oracle reward gap.

## Verdict

Open, high-leverage, and directly downstream of Nemotron's own finding. A verifier that is sound on open-ended proofs is the missing piece for the next RLVR step. Ranked #2 of the five directions.

## Sources

Directions report §2(b) + §4 #2. Hard2Verify verified live in the source report.
