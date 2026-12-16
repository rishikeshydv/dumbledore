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

Twenty-one candidates (1 real PR, 20 commit pairs) are listed with full SHAs in [`CANDIDATES.md`](CANDIDATES.md). They were drawn from GitHub API metadata, then each was labeled by an AI agent that read the diff, the verification reports and the later commits. The result is one file per case in `cases/<id>.json`.

**Draft cases: 21** (15 positive with 61 findings in total, 6 negative). All carry `labeled_by: "claude (draft, unreviewed)"` and `reviewed_by: null`, so **none counts as an approved case yet**. The M1 verification needs independent human review. Each case file has a `label_notes` field listing what the labeler did not read or verify. Check it before trusting a label.

| Strength | Cases |
|----------|-------|
| Strong: most findings backed by a later fix commit or a run-confirmed report | `33a0484c2e` (5), `5060210baf` (4), `c865df4530` (4), `5a92b12635` (6), `40b5bfddb7` (5), `411cb8675f` (6), `cae60d09dd` (4), `ef50919d27` (5), `7bf8448f50` (4) |
| Mixed: one solid finding plus weaker ones | `2d8823fe0b` (2), `63f3b1fa1a` (2, a merge) |
| Weak or borderline: documented residuals or spec-vs-build gaps, no strong evidence | `toolsmith-pr-1` (4), `fd6ee4f284` (3), `76a87d209f` (3), `b7d000aee2` (4; the labeler suggests a reviewer may prefer negative) |
| Negative | `4bedb4d032` (docs-only), `9be3218af6` (pure formatting, read line by line), `d4dc0ee0f6` (placeholder-only `.env.example`, one unresolved note), `28f087b3fd` (ADR, medium-high confidence), `9db1ebaf4a` (plans, medium confidence), `0402024ac8` (weak: "no known defect") |

The number in brackets is the finding count. All SHAs in the case files were checked against `CANDIDATES.md` and match.

**Known weaknesses of this set**
- **Findings overlap.** Several cases share the same underlying defect. `411cb8675f` findings 2 and 3 repeat `c865df4530` finding 4 and `7bf8448f50` finding 3. `40b5bfddb7` findings 1 and 2 are two sides of one regex list. The 61 findings are therefore not 61 independent defects, so do not count them that way in scoring.
- **Negatives are mostly easy.** Four of the six are docs or config changes. Only `9be3218af6` (formatting) is a code change where a reviewer could be tempted to complain. A set that cannot catch false alarms on real code changes will flatter the tool.
- **Narrow time and topic range.** Almost all cases come from three milestones (M7 to M9) plus M4, M5 and M8 security work in the same repo, written by the same author in a few days.
- **Evidence is mostly the repo's own verification rounds.** See the ground-truth rule below.
- **Some evidence is a commit message, not a read patch.** `40b5bfddb7` cites `78a08fa4` and `e0ab9eb7`, which are PR #1 commits that are not on `main`; the labeler read their messages and the reports but not their patches. Its `label_notes` says so.
- **Nothing was run.** Labelers read code, patches and reports through the GitHub API. No test suite was executed. Line numbers were read from the head version, with a few stated exceptions where a range is approximate (for example the `docs/DECISIONS.md` range in `5060210baf`).

Set size is now inside the 20 to 30 target below, but the target is about reviewed cases, and 0 are reviewed.

**Ground-truth rule used for the drafts:** a finding is listed only if there is independent evidence: a verification report or handoff entry, or a later fix commit. A finding that exists only in the labeler's own reasoning is left out. This keeps labels honest but biases the set toward bugs that the repo's own verification rounds already found, so it will understate what a good reviewer could find. Each case lists the languages its diff touches. Files in a language with no analyzer are labeled "not analyzed", and expected findings only cover analyzed files.


## Size target
**NEEDS OWNER.** A first useful set is usually 20 to 30 PRs with at least a quarter of them negative. Start small and grow it.

## CHANGELOG
- 2026-12-16 — Format defined. No cases yet, because the pilot repository is not chosen.
- 2026-12-16 — Pilot repo changed from `coda` (no PRs) to `toolsmith`. Candidate list now holds open PR #1; the earlier `coda` commit candidates were dropped.
- 2026-12-16 — Added `CANDIDATES.md` with 21 unlabeled candidates (full SHAs, API metadata only).
- 2026-12-16 — Labeled all 21 candidates as AI drafts in `cases/` (15 positive, 6 negative). None reviewed. PR #1's live head moved to `2537f49`; `toolsmith-pr-1` stays pinned to `e0ab9eb`.
- 2026-12-16 — Added 7 AI-drafted cases in `cases/`, unreviewed. PR #1's live head moved to `2537f49` after the candidate list was written; `toolsmith-pr-1` stays pinned to `e0ab9eb`.
