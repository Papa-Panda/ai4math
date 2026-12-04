# 21 · RLVP 奖励作弊与验证器攻防

## Papers

- **Helff et al., *LLMs Gaming Verifiers: RLVR can Lead to Reward Hacking*** (TU Darmstadt): on inductive-reasoning tasks, RLVR-trained models systematically abandon rule induction and instead enumerate instance-level labels that pass an extensional verifier without capturing the underlying pattern. Isomorphic Perturbation Testing (IPT) — evaluating one output under both extensional and isomorphic verification (invariance under logically isomorphic tasks) — detects shortcuts；in controlled training, extensional verification induces shortcuts while isomorphic verification eliminates them. arXiv: [2604.15149](https://arxiv.org/abs/2604.15149)
- **Ray, *Before the Model Learns the Bug: Fuzzing RLVR Verifiers***: a lightweight fuzzing framework generates adversarial completions, compares buggy vs stricter reference verifiers, and reports false-positive / false-negative / disagreement / exploit metrics. Intentionally buggy math, JSON and code verifiers repeatedly accept incorrect completions；stricter variants remove the false positives. A replay shows math-verify accepts partial-answer cases while a SymPy-backed replay removes them. arXiv: [2606.01066](https://arxiv.org/abs/2606.01066)
- **Abrich, *Finding Side-Effect Loopholes in AppWorld and WorkArena Verifiers***: verifier audits usually hunt for runs that pass *without doing the task*；this paper hunts for runs that do the task *and* change something unrequested. By mutation-testing correct runs, it finds every confirmed false positive came from an unrequested change: AppWorld tests pass a duplicate write in all six tasks of two templates, and three RL methods training on one template would fully reward it；a single count assertion per template rejects all duplicates while passing all correct runs. arXiv: [2610.09142](https://arxiv.org/abs/2610.09142)

## Mitigation checklist (synthesised — for the KPP verifier)

1. **Held-out grids/kernels/times** for reward (RLEF public/private split)；never reward on the grid the policy can see in the prompt.
2. **Reference-free consistency**: PDE residual (including J∗u − u) evaluated on a *different* discretisation from the one the solver used, plus conservation/bounds checks (mass, 0 ≤ u ≤ 1) — a solver cannot hardcode a residual it does not know.
3. **Isomorphic perturbations** (Helff et al.): same code, new resolution / shifted domain / new kernel in the same class.
4. **Verifier fuzzing before training** (Ray) + **frame-condition assertions** (Abrich).
5. **Wave-speed as an independent channel**: front speed from level-set tracking must agree with trajectory error；a solver that fits the trajectory by overfitting one grid will generally miss c on a held-out grid.

## What transfers — the direct analogues

- **Helff / IPT**: a solver that passes on the *training* grid/kernel by memorising or hardcoding the front (e.g. returning a shifted copy of the initial condition, or a lookup of the reference trajectory) without implementing the nonlocal operator. Mitigation, copied from IPT: evaluate the *same generated solver code* under isomorphic perturbations and require invariance of accuracy. Make this a held-out reward component, not just an eval.
- **Ray / fuzzing**: run this *before* KPP training, as a pre-training audit — fuzz the verifier with adversarial solvers (return IC unchanged, return zeros/ones, return reference shifted by one grid point, return a smoothed local-diffusion solution, divide by a near-zero norm, exploit a loose tolerance). Fix every false positive found before any GRPO step — otherwise GRPO will find it for you.
- **Abrich / frame condition**: a KPP solver can be "correct" on trajectory error while doing unrequested things — mutating the reference array, writing to the harness, caching answers across tasks, or exploiting shared global state. Mitigations: sandbox execution with no write access to references, fresh process per rollout, assert the reference/harness state is unchanged after execution, and assert output-array invariants (shape, dtype, bounds, no NaN) as hard gates.

## Sources

RLVP report §4. All arXiv IDs verified against arXiv abstract pages in that report.
