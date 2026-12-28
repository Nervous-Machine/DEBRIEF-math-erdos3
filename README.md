# DEBRIEF-math-erdos3

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solution of Erdős Problem #3 (sets with divergent reciprocal sum contain arbitrarily long arithmetic progressions)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Let A be a set of positive whole numbers such that the sum of 1/n over n in A is infinite. Must A contain arithmetic progressions of every finite length? The case of primes is the Green–Tao result, and the case of length three follows from the bounds of Bloom and Sisask and of Kelley and Meka.

Source: https://www.erdosproblems.com/3 (posed: Erdős and Turán; a 5000 dollar prize problem).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/3.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `cc25e92a595e910bd941f344443f118e79fdbd7e`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claim

**OpenAI (an unnamed internal model)**, using an unnamed internal OpenAI model, submitted 2026-09-23 at https://github.com/openai/math/blob/main/CONTENTS.md.

The paper, titled Quasipolynomial Bounds for Arithmetic Progressions, claims an upper bound on the size of sets without progressions of a given length that is strong enough to force progressions of every length in any set with divergent reciprocal sum. The repository publishes an abridged summary of the model's reasoning for this result. formal-conjectures links the Lean file OAI/Combinatorics/Progressions/Results/Conclusions.lean at commit adc7f1241b42e322a6451854ab7e4b4c146bf78a of the repository; the pin below is the repository head this register read.

Artifacts, pinned:

- a public repository: github.com/openai/math at commit 0364b3e06d1c3b91010358658966a9ae79491f15 (2026-12-26); licence Apache-2.0; 256817 Lean files; no lakefile at the root
- a PDF write-up: https://github.com/openai/math/blob/main/preprints/Quasipolynomial-Bounds-for-Arithmetic-Progressions-September-23-2026/paper.pdf (1510724 bytes, git blob 491c9cdcb1ba3c9aa4e8054bd43fdbcf1e276d87 at the pinned commit)

Status on the problem page as of 2026-12-28: listed as open, with a Lean formalisation recorded; not marked accepted by the site.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos3.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
