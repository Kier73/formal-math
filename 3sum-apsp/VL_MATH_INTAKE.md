# VL-MATH reproduction intake: 3SUM and APSP word-RAM results

This note is a consumer-side provenance record. It does not change the theorem statements or proofs.

## Source pin

- Fork: `Kier73/formal-math`
- Upstream: `anthropics/formal-math`
- Source commit: `6bb031d7ecd6f25331359cd20e5d4333f389da9b`
- Project: `3sum-apsp`
- Paper version: arXiv:2610.06783v1
- Lean toolchain: `leanprover/lean4:v4.33.1`
- Mathlib revision: `0df444a360eaa60ab8c11dca51a86af692955474`
- VL-MATH intake record: `formal-math-3sum-apsp`

## Source-reported result

The project formalizes five headline claims about programs of a specifically defined word RAM:

1. Exact Triangle: (O(n^{3-0.0017})).
2. 3SUM: (O(n^{1.9992})).
3. Min-plus product: (O(n^{2.99942})).
4. APSP: (O(n^{2.99942})).
5. Zero-weight (k)-Clique: (O(n^{k-0.0017\lfloor k/3\rfloor})).

The formalization explicitly separates these five claims from the longer `PaperStatements.lean` collection. The source README also identifies real-input and Section 5.1 running-time claims that are **not proved for any machine** in this formalization.

## Formal proof structure

- `EndStatement.lean` states the five headline claims and defines the word-RAM model; it imports Lean core only.
- `Challenge/EndStatement.lean` provides the trusted statement boundary.
- `Solution/EndStatement.lean` contains the proofs.
- `comparator-endstatement.json` and `comparator-paperstatements.json` define separate comparator checks.
- Both comparator configurations enable nanoda.

## Reproduction commands

Run from this project directory with elan installed:

```bash
lake exe cache get
lake build
bash ../.github/scripts/comparator-check.sh
```

The repository-level `Lean projects` workflow is configured to select this project when a file inside `3sum-apsp/` changes and run the project build and configured Comparator acceptance checks. No run has been observed on this fork for this PR yet.

## Scope boundaries to preserve

- The result concerns the exact word-RAM model encoded in `EndStatement.lean`, not an unspecified real-RAM model.
- The input-size, word-size, addressability, initialization, and resource-accounting conventions are part of the theorem.
- The five headline claims do not imply that every numbered result in the paper has a machine-level running-time proof.
- Conditional lemmas and real-input running-time claims must remain separate from the five headline theorems.

## Intake acceptance conditions

1. Rebuild under the pinned Lean and Mathlib revisions.
2. Capture the two comparator/nanoda results separately.
3. Review each headline theorem against the matching paper version and the exact word-RAM definition.
4. Preserve unproved running-time claims as unproved.
5. Only then construct a VL-MATH representation or observer formulation and prove its equivalence to the selected formal statement.

No external paper text or source proof is copied into VL-MATH by this note.
