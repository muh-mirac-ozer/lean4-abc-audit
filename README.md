# Lean 4 Audit and Equivalence Bridge for the *abc* Conjecture

Replication artifact accompanying the independent statement audit, dependency-graph comparison, soundness scan, and pure-Mathlib4 extension study of two large-scale Lean 4 formalizations of the *abc* conjecture:

- `lsernau/abc-lean` @ `6b1a33c1a32933e35fb9584b09ac00f74f4eea16` (Lean `v4.36.0`, 2,511 `src` files, 553,202 LOC, max DAG depth 177, 0 soundness hits across 2,515 files), cross-checked against `cghart/alpoge-statements-audit` @ `806f5356a815ddc7129f8642623032f2be81c4a2` (41/41 faithful statement audit)
- `openai/math` (`OAI.NumberTheory.ABC` closure) @ `25d68c071b4859f800ddbe07a3d51f37830104d2` (Lean `v4.34.1`, 650 transitive closure files including 7 `public meta import` links, 654 scanned files, 131,956 LOC, max DAG depth 20, 45 reused files from `ExtendedRiemannHypothesis`, `[9509/9509]` built in 626.67 s on 50.99 GB RAM, 10/10 theorems verified over standard axioms, 25/25 `InfoTree` traces / 1,049 tactics / 0 errors)

## Contents

- `lean/CrossBranchBridge.lean`: 11-theorem, zero-warning pure-Mathlib4 equivalence and sharp cutoff module (compiled with only three Mathlib imports; zero external axioms).
- `data/Traceability_Matrix.csv`: RFC-4180 traceability matrix linking every theorem, metric, and benchmark row to source locations and kernel axiom logs.
- `data/metrics.csv`: Complete static complexity, DAG topology, and tactic automation density table across both repositories.
- `logs/branch_b_abc_axioms_verified.log`: Verbatim `#print axioms` output for 10 headline `OAI.NumberTheory.ABC` and `EffectiveABC` theorems.
- `logs/branch_b_abc_build_metrics.json`: Build metadata and runtime metrics for the 9,509-job verification.
- `logs/original_abc_axioms.log`: Verbatim `#print axioms` output for all 11 theorems in `CrossBranchBridge.lean`.
- `docs/statement_audit.md`: Side-by-side statement fidelity audit comparing radical, coprimality, strictness, explicit constants, and comparator configuration.

## Author

Muhammed Miraç Özer — İstanbul Aydın Üniversitesi / Gebze Teknik Üniversitesi, İstanbul, Türkiye.

## License

Apache License 2.0. Upstream repositories remain under their respective licenses.
