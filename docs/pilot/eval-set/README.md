# Evaluation Set

A fixed collection of labeled PRs used to measure Dumbledore. It is version-pinned so results can be compared across changes.

## Rules
- One file per case in `cases/`, named `<repo>-<pr-number>.json`.
- Every case pins `repo`, `base_sha` and `head_sha` (full 40-character SHAs). Branch names are never used.
- Labels are written by a person who did not build the system, and reviewed by a second person.
- The set must include **negative cases**: PRs with no real issue, and PRs where a plausible-looking complaint would be wrong.
- Cases are never edited after the first baseline run. Corrections are new case versions, noted in `CHANGELOG` below.

## Case format
```json
{
  "id": "example-repo-123",
  "repo": "owner/example-repo",
  "base_sha": "<40 hex chars>",
  "head_sha": "<40 hex chars>",
  "language": "python",
  "kind": "positive",
  "relevant_files": ["path/to/file.py"],
  "relevant_symbols": ["module.function"],
  "relevant_tests": ["tests/test_file.py::test_case"],
  "expected_findings": [
    {
      "location": "path/to/file.py:40-52",
      "summary": "Missing None check before dereference",
      "severity": "bug"
    }
  ],
  "known_non_issues": ["path/to/file.py:10-20 looks suspicious but is correct"],
  "test_gaps": ["No test covers the empty-input branch"],
  "labeled_by": "name",
  "reviewed_by": "name"
}
```
`kind` is `positive` (real issues expected) or `negative` (no issues expected). A negative case has an empty `expected_findings`.

## What is scored
- **Retrieval:** recall of `relevant_files`, `relevant_symbols` and `relevant_tests`.
- **Findings:** valid / useful / missed, judged by a human against `expected_findings` and `known_non_issues`.
- **Test recommendations:** compared against `test_gaps`.
- **Citations:** each cited location is checked against the source at `head_sha`.

## Candidate cases from `rishikeshydv/toolsmith`
The pilot repo is `rishikeshydv/toolsmith` (see `../PILOT.md`). It has one real PR so far. Cases beyond that are commit pairs (`base_sha` = parent, `head_sha` = commit), picked from the milestone branches and `main` once someone reads the diffs. The `kind` of any case is a guess until it is labeled.

Twenty-one unlabeled candidates (1 real PR, 20 commit pairs) are listed with full SHAs in [`CANDIDATES.md`](CANDIDATES.md). They were drawn from GitHub API metadata only; no diffs were read. A candidate becomes a case once it is labeled and written to `cases/<id>.json`. Labeled cases so far: 0.

That is 21 candidates and 0 labeled cases against the 20 to 30 target below. Each case lists the languages its diff touches. Files in a language with no analyzer are labeled "not analyzed", and expected findings only cover analyzed files.


## Size target
**NEEDS OWNER.** A first useful set is usually 20 to 30 PRs with at least a quarter of them negative. Start small and grow it.

## CHANGELOG
- 2026-12-16 — Format defined. No cases yet, because the pilot repository is not chosen.
- 2026-12-16 — Pilot repo changed from `coda` (no PRs) to `toolsmith`. Candidate list now holds open PR #1; the earlier `coda` commit candidates were dropped.
- 2026-12-16 — Added `CANDIDATES.md` with 21 unlabeled candidates (full SHAs, API metadata only).
