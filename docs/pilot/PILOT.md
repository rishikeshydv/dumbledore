# Milestone 1: Pilot and Evaluation Baseline

Last updated: 2026-12-16
Status: Draft. Every row marked **PROPOSED** is a default chosen so work can continue. It is not an approved decision. Rows marked **NEEDS OWNER** cannot be filled in without you.

## 1. Pilot decisions

| Decision | Value | Status | Reason / what would change it |
|----------|-------|--------|-------------------------------|
| Pilot repository | `rishikeshydv/coda` (public, default branch `main`) | **CHOSEN** by owner 2026-12-16 | Python CLI/plugin that checks coding-agent work. See the baseline in section 1a. |
| First analyzed language | Python | CONFIRMED | `coda` is mostly Python (about 402 KB of Python versus under 2 KB each of Shell, Go, TypeScript, Rust and Batchfile). Other languages are out of scope for the pilot. |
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
| Files on `main` | 360 |
| Python files | 118 |
| Test files (`test_*.py` or `*_test.py`) | 35 |
| Commits | 28 (all on `main`; the only branch) |
| Pull requests | **0** |
| Baseline commit | `ec0ab0cb904d` (full SHA to be pinned when cloned) |
| Test runtime, machine used for timing | _TBD: measure after cloning_ |

**Consequence:** `coda` has no PR history, so there are no real PRs to build the evaluation set from. Until real PRs exist, a **commit-pair case** stands in for a PR: `base_sha` is a commit's parent and `head_sha` is the commit. This tests retrieval and review on real diffs, but it won't exercise branch divergence or force-pushed heads. Those need real or deliberately created PRs.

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
1. ~~Choose the pilot repository and language.~~ Done: `rishikeshydv/coda`, Python.
2. ~~Confirm or change the PROPOSED rows.~~ Done: defaults accepted.
3. Set retention length and numeric targets after a first baseline measurement.
4. Name a second reviewer who labels evaluation cases independently of whoever builds the system. Today the repo owner is also the system builder, so independence is weak. Say so in any results.
5. Decide whether to create a few real PRs on `coda` (including a negative one, a force-push and a diverging branch) so milestones 5, 7 and 9 can be tested.

## 6. Verification (from MILESTONES.md)
- [ ] A reviewer can reproduce the evaluation set from recorded base and head commits.
- [ ] Stakeholders approve scope and baseline metrics.
