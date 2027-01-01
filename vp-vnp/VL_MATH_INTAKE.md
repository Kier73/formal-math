# VL-MATH reproduction intake: VP versus VNP

This note is a consumer-side provenance record. It does not change the theorem statements or proofs.

## Source pin

- Fork: `Kier73/formal-math`
- Upstream: `anthropics/formal-math`
- Source commit: `6bb031d7ecd6f25331359cd20e5d4333f389da9b`
- Project: `vp-vnp`
- Lean toolchain: `leanprover/lean4:v4.33.1`
- Mathlib revision: `0df444a360eaa60ab8c11dca51a86af692955474`
- VL-MATH intake record: `formal-math-vp-vnp`

## Source-reported result

The project states superpolynomial arithmetic-circuit lower bounds for the Hamiltonian cycle polynomial over every field and for the permanent outside characteristic two. It derives VP as a proper subset of VNP and a noncontainment result for the closure of VP.

This is an algebraic complexity result. It does **not** settle P versus NP.

## Formal proof structure

- `Statement.lean` contains the theorem statements and imports Mathlib.
- `Challenge.lean` supplies the trusted comparator statement boundary and contains `sorry` by design.
- `Solution.lean` supplies the proof modules.
- `scripts/PrintAxioms.lean` audits the principal theorems.
- `comparator.json` enables the independent nanoda check.

The source README explicitly reports that no human mathematician has checked the paper or proof. Machine checking is therefore not a substitute for an independent mathematical review of the informal-to-formal correspondence.

## Reproduction commands

Run from this project directory with elan installed:

```bash
lake exe cache get
lake build
lake env lean scripts/PrintAxioms.lean
```

The repository-level workflow is configured to run the Palomar Comparator acceptance script:

```bash
bash ../.github/scripts/comparator-check.sh
```

The workflow uses the project toolchain, Mathlib cache, comparator, nanoda and landrun pins. This note is inside the project directory so the existing `Lean projects` workflow's changed-path detector selects `vp-vnp` when Actions are enabled. No run has been observed on this fork for this PR yet.

## Intake acceptance conditions

1. Preserve the exact source commit and dependency manifest.
2. Capture the complete axiom output; expected source-reported set is `propext`, `Classical.choice`, and `Quot.sound`.
3. Confirm the comparator and nanoda acceptance result from the CI run.
4. Review the mapping between the paper's statements and `Statement.lean`, including Appendix Q's noted differences.
5. Keep the theorem separate from P versus NP and do not promote it to a VL-MATH result until those checks are complete.

No external paper text or source proof is copied into VL-MATH by this note.
