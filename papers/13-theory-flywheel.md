# 13 · 理论飞轮：induce → verify → library → retrain

**Research question.** Can a model *accumulate* theories the way a mathematician accumulates a toolkit — inducing a theory from one problem family, verifying it (by code and, where possible, Lean), storing it in a reusable library with its conditions and scope, and then solving *new* families faster / at all — and does that beat in-context theory on transfer?

## What Gao & Bi established (verified live)

In a length-matched protocol, giving Qwen3-14B the right theory raises pass@1 on pattern waiting-time problems 0.37 → 0.83 and cuts median tokens of correct solutions 10.2k → 6.3k, while worked examples of the same length do not help. The gain shrinks as solver/budget grow (+0.46, +0.26, +0.07)；at long budget it comes almost entirely from finishing within budget — solutions that finish are correct 98–100% in every condition. Planted unpublished theorems: a strong open model recovers 60% of the oracle gain on F1, 48% on F3, and almost none on F2, where it finds the right *form* (transfer matrix) but not the *condition* (orbit condition) that makes it computable (R = 0.003). Merging several notes recovers 61% of the oracle gain on the classic family, above the best single note (47%). arXiv: [2611.34751](https://arxiv.org/abs/2611.34751)

## What is still open

1. *From in-context to in-weights / in-library.* No one has shown a closed loop: induce → verify (by code/Lean) → *store as a reusable library entry* → retrieve/merge across families → retrain or test-time-adapt so the next family starts from the library. This is DreamCoder/LILO library learning (Ellis et al. 2021, arXiv:2006.08381；LILO ICLR 2024) transplanted to LLM math — but DreamCoder worked on toy DSLs, and LILO on code；neither did it for mathematical theories with conditions, side-conditions, and scope. The open question is the *representation*: a theory is not a program fragment；it is a statement + conditions + a computable procedure + a scope predicate. F2 shows the failure mode is precisely a missing condition.
2. *A definition of "having a theory" that is falsifiable.* Current proxies (pass@1 gain, token saving, recovery ratio R) conflate recall, search, and understanding. A sharper operationalisation — e.g. *transfer*: the induced theory must (i) solve held-out instances with new parameters, (ii) *fail* exactly on trap instances where its condition is violated, (iii) compose with a second theory.
3. *Merging as an operation, not a prompt trick.* Merging 12 notes by a 235B model works (R = 0.61)；a 32B merge gives 0.31 and a per-type rule 0.28. What is the merge *algebra* — union of sub-rules, conflict resolution when two notes contradict, dropping a confident-wrong formula (F3 strong run 0: 0.01 vs. 0.37 no-theory)?
4. *Scale dependence.* The oracle gain vanishes as solvers/budgets grow. Is theory then only a *compute-saving* device for small models, or does it unlock problems no budget solves? Gao–Bi's families are all solvable at long budget；the decisive test is a family where the theory is *necessary*, not merely efficient.

## Method sketch

1. Start from Gao–Bi's planted families (F1/F2/F3 + classic) and add 3–4 *new* planted families in analysis/probability/PDE — e.g. a planted potential/energy identity for a discrete PDE, a martingale / coupling identity, a spectral-gap condition — where the *condition* is the crux and a strong mathematician's judgement is needed to design a theorem that is true, non-trivial, and checkable by exact code.
2. Inducer: code-gated exploration → candidate theory (statement + conditions + computable procedure + scope/traps). Verifier: exact solver / Monte-Carlo / Lean subgoal for the *statement*；trap instances where the condition fails must be predicted to fail.
3. Library: store verified theories with embeddings + a scope predicate；a retriever/merger assembles a merged theory for a new family.
4. Close the loop two ways: (a) *in-context* — merged library theory in context vs. oracle vs. no-theory, recovery ratio R on held-out families；(b) *in-weights* — mid-training / SFT on library theories + their problem families, then measure RLVR sample efficiency on new families.
5. Metrics: R, transfer R on unseen families, token saving, trap accuracy (must *not* apply the theory where its condition fails), merge quality vs. best single note.

## What success looks like

R ≥ 0.5 on at least two *new* families, transfer R > 0 on a family whose theory was *not* induced from it but composed from library entries, and a library whose entries are each Lean/code-verified with traps. A paper + a public "planted-theory" benchmark suite would define the subfield.

## Verdict

Genuinely open, thinly populated, and the researcher's own paper is the state of the art to build on — not crowded. Ranked #1 of the five directions.

## Sources

Directions report §2(a) + §4 #1. Numbers verified live in the source report unless noted otherwise.
