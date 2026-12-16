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

## Candidate cases from `rishikeshydv/coda`
`coda` has no PRs, so cases are commit pairs (`base_sha` = parent, `head_sha` = commit). These are candidates picked from commit subjects only. I have not read the diffs, so the `kind` is a guess until someone labels it.

| Head commit | Subject | Likely kind |
|-------------|---------|-------------|
| `230ebeceab3a` | Add shadow mode: check and record what Coda would block, without blocking | positive (new behavior, likely needs tests) |
| `3bf0d5585ea8` | Support Python, TypeScript, Go and Rust; time limits that adapt to the toolchain | positive (large change) |
| `b44e8c557dcd` | Milestone 10: sensitivity (mutation) checker | positive |
| `aaf03d01ed87` | Milestone 7: execution checker with deny-list and evidence | positive (security-sensitive) |
| `a03452de8b30` | Dogfood on Dumbledore: fix over-eager name extraction, add struct fields | positive (bug fix) |
| `f7fc2c9223c0` | Style: import modules not classes, one import per line, split pipeline/rules/engine | negative candidate (refactor, behavior should not change) |
| `df7a9ca309ff` | Style: type the public API, add docstrings, make the language registry thread-safe | mixed (the thread-safety change is behavioral) |
| `eafb5043339f` | Stop tracking local Serena tool state | negative candidate (no code behavior) |
| `9aaf3694a985` | Docs: refresh README, add contributing, security, releasing, changelog | negative candidate (docs only) |

That is 9 cases against the 20 to 30 target below. More commit pairs from the milestone commits can fill the gap, and real PRs are better when available.

## Size target
**NEEDS OWNER.** A first useful set is usually 20 to 30 PRs with at least a quarter of them negative. Start small and grow it.

## CHANGELOG
- 2026-12-16 — Format defined. No cases yet, because the pilot repository is not chosen.
