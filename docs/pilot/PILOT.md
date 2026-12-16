# Milestone 1: Pilot and Evaluation Baseline

Last updated: 2026-12-16
Status: Draft. Every row marked **PROPOSED** is a default chosen so work can continue. It is not an approved decision. Rows marked **NEEDS OWNER** cannot be filled in without you.

## 1. Pilot decisions

| Decision | Value | Status | Reason / what would change it |
|----------|-------|--------|-------------------------------|
| Pilot repository | `rishikeshydv/toolsmith` (public, default branch `main`) | **CHOSEN** by owner 2026-12-16 | Platform for building MCP servers. Replaces `rishikeshydv/coda`, which has no PRs. See the baseline in section 1a. |
| Analyzed languages | **Detected per repository, no default** | DECIDED by owner 2026-12-16 | `toolsmith` is polyglot (about 1.77 MB TypeScript, 257 KB Python, 32 KB Go, 112 KB shell). Dumbledore detects languages and analyzes the ones it has analyzers for; the others are reported as not analyzed. Which analyzers exist at pilot time is a build decision (see Architecture.md open questions). |
| Git provider | GitHub | PROPOSED | The origin of this repo is on GitHub. |
| Graph database | Neo4j | PROPOSED | Candidate from the milestones; the Rust driver is evaluated in Milestone 2. |
| Deployment environment | Local Docker Compose first | PROPOSED | Cheapest way to prove the loop before choosing hosting. |
| Model provider | Anthropic API, behind a config setting | PROPOSED | Provider stays swappable (see Architecture.md). |
| Test execution | Off for the pilot | PROPOSED | Running generated code needs a sandbox. Recommendations are shown as "execution unavailable". |

The owner said "go with defaults", so every other PROPOSED row in this table is now treated as accepted for the pilot. Formal stakeholder sign-off is still the last verification box.

## 1a. Pilot repository baseline
Measured through the GitHub API on 2026-12-16, not by cloning, so it reflects `main` on that day.

| Fact | Value |
|------|-------|
| Files on `main` | 371 |
| TypeScript files (`.ts`, `.tsx`) | 146 |
| TypeScript test files (`*.test.*`, `*.spec.*`) | 40 |
| Python files / Go files | 46 / 8 |
| Largest directories | `app/` 177 files, `docs/` 104, `importer-python/` 28, `scripts/` 17, `sandbox/` 15, `gateway/` 10 |
| Commits on `main` | 100 or more (the API listing stopped at 100; exact count not checked) |
| Branches | 9: `main`, `mvp`, `m1-foundation`, `m2-import`, `m3-shape`, `m4-run`, `m5-gateway`, `m6-export`, `worktree-m0-decisions` |
| Pull requests | **1**, still open |
| Baseline commit (`main`) | `4bedb4d032e3bdc40cf1a2b0c37cee95f54ac392` |
| Test runtime, machine used for timing | _TBD: measure after cloning_ |

**Open PR #1** ("M7-M9: fixes from independent verification, credential guard and importer readiness"): 30 files changed, +2140 / -195, base `4bedb4d032e3bdc40cf1a2b0c37cee95f54ac392`, head `e0ab9eb7ad1cb5c4b8e8bf38771dccf8c0891525`. This is the first real, reproducible evaluation case. It is also small evidence: one PR cannot measure quality, so more cases are needed.

**Consequence:** Only one real PR exists. I checked `m6-export` and it is already merged into `main` (0 commits ahead, 77 behind). The history also contains merge commits where `m2-import`, `m3-shape` and `m4-run` were merged into each other, so past branch divergence is visible as merge commits, not as open PRs. Commit pairs on `main` fill the rest of the evaluation set. See `eval-set/CANDIDATES.md` for 21 candidates. I only checked `m6-export`, not the other branches.

**Mixed-language note:** TypeScript dominates, but the repo also has Python (importer), Go (gateway) and shell code. Each file is routed by detected language. A PR that touches a language without an analyzer is reviewed only where analyzers exist, and the result says which files were not analyzed.

## 2. Scope, permissions, code handling, retention

| Topic | Proposed rule |
|-------|---------------|
| Review scope | Correctness and risky-change findings on the PR diff. No style nits, no auto-approve, no auto-merge. |
| Test scope | Link existing tests and recommend additional cases with rationale. No execution. |
| Permissions | Read-only repo access (contents, pull requests) plus permission to post PR comments or checks. Scoped to the pilot repo only. |
| Code handling | Source snapshots stored in object storage and sent to the model only as retrieved snippets. |
| Retention | Snapshots and findings kept for the pilot period (**NEEDS OWNER**: how long?), then deleted. |

## 3. Targets
All values are **NEEDS OWNER** until a baseline is measured on the pilot repo. Each target needs a number, how it is measured, and who approves it.

| Metric | How it is measured | Target |
|--------|--------------------|--------|
| Initial indexing time | Wall-clock, full index of the pilot repo at the baseline commit | _TBD_ |
| Update freshness | Push time to the revision being marked ready | _TBD_ |
| Review latency | PR event to findings posted | _TBD_ |
| Finding accuracy | Share of findings a human marks valid on the evaluation set | _TBD_ |
| Finding usefulness | Share marked useful by the reviewer or developer | _TBD_ |
| Retrieval recall | Relevant files, symbols and tests found, against the labeled set | _TBD_ |
| Citation validity | Shown citations that exist at the reviewed commit | 100% (from Prod-Spec.md) |
| Cost per review | Model plus infrastructure cost per PR | _TBD_ |

Baseline to record once the repo is chosen: lines of code, file count, number of tests, test runtime, and the machine used for measurements.

## 4. Evaluation set
Defined in `docs/pilot/eval-set/README.md`. The set is version-pinned: every case records a repo, a base SHA and a head SHA, so a reviewer can reproduce it.

## 5. Open items for the owner
1. ~~Choose the pilot repository.~~ Done: `rishikeshydv/toolsmith`. Language: detected per repo, no default (decided).
2. ~~Confirm or change the other PROPOSED rows.~~ Done: defaults accepted.
3. Set retention length and numeric targets after a first baseline measurement.
4. Name a second reviewer who labels evaluation cases independently of whoever builds the system. Today the repo owner is also the system builder, so independence is weak. Say so in any results.
5. Decide whether to open a few more real PRs on `toolsmith` (including a negative one, a force-push and a diverging branch) so milestones 5, 7 and 9 can be tested. Only PR #1 exists.

## 6. Verification (from MILESTONES.md)
- [ ] A reviewer can reproduce the evaluation set from recorded base and head commits.
- [ ] Stakeholders approve scope and baseline metrics.
