# Statement Fidelity Audit for *abc* Conjecture Formalizations

| Dimension | `lsernau/abc-lean` | `openai/math` (`OAI.NumberTheory.ABC`) | `cghart/alpoge-statements-audit` |
|---|---|---|---|
| Radical definition | Mathlib `UniqueFactorizationMonoid.radical` | `n.primeFactors.prod id` | `∏ p ∈ m.primeFactors, p` |
| Coprimality | `a.Coprime b` | `({a, b, c} : Set ℕ).Pairwise Nat.Coprime` (`Main.lean`); `Nat.Coprime a b` (`Basic.Conjecture`, `Effective.Main`) | `a.Coprime b` |
| Inequality strictness | Non-strict `≤` | Strict `<` (`lt_constant_mul`); non-strict `≤` (`Effective.explicit_abc_bound`) | Non-strict `≤` |
| Explicit constant / search | `exp(2^(2^(12n+89)))` for `ε = 1/(n+1)` | `Effective.explicit_abc_bound` + `primrec_maximizers` / `primrec_optimum` | `tower 3 (12n + 90)` |
| Finiteness / quality | `abc_finite` | `abc` + `abc.variants.quality` | Classical bridge proved |
| Signed integers (`ℤ`) | `abc_int` | Not in `ClassicalABC` | Rational form only |
| Comparator `enable_nanoda` | `lake comparator --paranoid` | `false` (`ClassicalABC.json`, `EffectiveABC.json`) | Build-failing `VerifyAxioms.lean` |
| Soundness tokens (non-challenge) | 0 across 2,515 files | 1 `unsafe` (`lakefile.lean:329`), 9 meta `partial def` tactic files, 2 constructively witnessed `opaque` (`Witt.W.setup`, `BoundCore.evalBundle`) | 0 bypass tokens |

All logical equivalences across radical, coprimality, strictness, finiteness, quality, signed integers, and logarithmic `Effective.log_radical_bound` forms are proved in `lean/CrossBranchBridge.lean`.
