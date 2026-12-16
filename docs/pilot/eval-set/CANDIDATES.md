# Candidate Evaluation Cases: `rishikeshydv/toolsmith`

Last updated: 2026-12-16
Status: **All 21 candidates now have AI-drafted labels in `cases/<id>.json`** (see `README.md`; none is human-reviewed). This table was written first, from the GitHub API only (commit metadata, file lists, line counts), and its "likely kind" column is the original guess from commit subjects. Where the labeled `kind` differs from the guess, the case file wins: `b7d000aee2` was guessed negative and labeled positive (borderline, see its `label_notes`), and `0402024ac8` was guessed positive and labeled negative (a weak negative).

`toolsmith` has one real PR and no more. Every other case is a **commit pair**: `base` is the commit's first parent, `head` is the commit. All commits are on `main`, so these do not test unmerged PR branches.

Languages are detected from file extensions. "other" means files with no analyzer in mind (config, JSON, images). "Tests" counts changed files whose path looks like a test.

## Real PR

| Case | Base | Head | Files, +/- | Languages | Tests | Likely kind |
|------|------|------|-----------|-----------|-------|-------------|
| `toolsmith-pr-1` | `4bedb4d032e3bdc40cf1a2b0c37cee95f54ac392` | `e0ab9eb7ad1cb5c4b8e8bf38771dccf8c0891525` | 30, +2140/-195 | ts, py, md, other | 9 | positive (credential guard, importer fixes) |

## Feature commits (likely positive)

| Case | Base | Head | Subject | Files, +/- | Languages | Tests |
|------|------|------|---------|-----------|-----------|-------|
| `toolsmith-5a92b12635` | `411cb8675fb6124d15629a3b6f78fc5174307d38` | `5a92b12635c5eb480782cddefe708f3bbda332a3` | M8-T1: import an MCP server's tools and call one | 13, +1485/-14 | ts 11, other 2 | 2 |
| `toolsmith-2d8823fe0b` | `5a92b12635c5eb480782cddefe708f3bbda332a3` | `2d8823fe0b021b489ccf217019a21e7ecc23ffd1` | M8-T2: vault credential for the upstream, scrubbed from results | 6, +295/-9 | ts 6 | 2 |
| `toolsmith-ef50919d27` | `2d8823fe0b021b489ccf217019a21e7ecc23ffd1` | `ef50919d2717805310941ed8c83aafdbb59bd914` | M8-T3: refusals and a hostile upstream | 5, +410/-21 | ts 5 | 2 |
| `toolsmith-33a0484c2e` | `afbd1513aa522bec3fb54a38a1d12f02ead5e694` | `33a0484c2e8e4a2bd77a3bc3d9d15cc1132c5730` | M7-T2: a private function becomes a suggested tool | 17, +2314/-13 | ts 14, other 3 | 1 |
| `toolsmith-0402024ac8` | `d924bc6052de3761598b74c1a1e5accacce0f8c2` | `0402024ac8b600791365ecb797c2533f8c0306e7` | M7-T7: a file that looks like it holds a credential is never sent to the model | 3, +119/-2 | ts 3 | 1 |
| `toolsmith-7bf8448f50` | `b7d000aee22833a52d68ea7ee79c478502dc440e` | `7bf8448f5051b39fcf98e6f2e459160141c97382` | M9: a Pydantic model parameter becomes an input schema | 4, +487/-3 | py 4 | 1 |
| `toolsmith-c865df4530` | `7bf8448f5051b39fcf98e6f2e459160141c97382` | `c865df453002e77cc2af114b35483768e864ecab` | M9: the sandbox builds model, dataclass, NamedTuple, TypedDict, Enum arguments | 2, +282/-1 | py 2 | 1 |
| `toolsmith-5060210baf` | `cfd7bb48a3e2cc52d8f047d34d29704c700118d7` | `5060210baf0aa4cadd248a4895d92f80f2491d71` | M4: seccomp filter in the Linux box | 5, +280/-9 | py 3, md 2 | 1 |
| `toolsmith-cae60d09dd` | `784de9b8fc5770d040dbf870ab72610a827473b3` | `cae60d09dd9bc9a65fb9c3903b5d1089ea69c2c1` | M5: publish versions, access keys, internal gateway API, Go MCP gateway | 35, +4224/-47 | ts 15, py 6, go 8, md 1, other 5 | 2 |

## Fix commits (likely positive; may carry independent ground truth)

These follow verification or code-review rounds. A commit's **parent** holds the problem, and the commit itself shows the fix. That gives a possible source of ground truth: review the parent state and check whether Dumbledore finds what the fix later corrected. This is an idea, not yet checked against the diffs or the `docs/verification/` reports.

| Case | Base | Head | Subject | Files, +/- | Languages | Tests |
|------|------|------|---------|-----------|-----------|-------|
| `toolsmith-fd6ee4f284` | `eef9a6c6c338a9624a3ad8542b2ba41641d0fc63` | `fd6ee4f284347b020f9f93d921673f621dc00d7f` | M8: code review fixes (refresh keeps local name and credential) | 15, +448/-41 | ts 11, md 1, other 3 | 3 |
| `toolsmith-411cb8675f` | `c6b2c002eb27f5d550f67ffe897e11236b5ca63b` | `411cb8675fb6124d15629a3b6f78fc5174307d38` | M9: fixes from the code review | 9, +335/-42 | py 5, ts 3, md 1 | 3 |
| `toolsmith-76a87d209f` | `9be3218af6a84c545f948c39d0eeb6e09fb68b45` | `76a87d209f43c57b1f926234740199105a5eff92` | M7: fixes from the code review | 7, +311/-14 | ts 4, py 1, md 2 | 1 |
| `toolsmith-40b5bfddb7` | `fd6ee4f284347b020f9f93d921673f621dc00d7f` | `40b5bfddb71cb7768c1558803373cd123f10e65f` | M7-M9: independent verification attempt 1 and fixes | 25, +925/-28 | ts 10, py 9, md 6 | 8 |

## Docs-only or non-behavioral (likely negative)

| Case | Base | Head | Subject | Files, +/- | Languages | Tests |
|------|------|------|---------|-----------|-----------|-------|
| `toolsmith-b7d000aee2` | `9db1ebaf4af85348f76a1c82af9455147b027874` | `b7d000aee22833a52d68ea7ee79c478502dc440e` | Specs for M8, M9 and P6 | 3, +242/-0 | md 3 | 0 |
| `toolsmith-9db1ebaf4a` | `28f087b3fdb6af942e4760f42be84c131471d915` | `9db1ebaf4af85348f76a1c82af9455147b027874` | Plans: M9 importer readiness and P6 | 3, +115/-0 | md 3 | 0 |
| `toolsmith-28f087b3fd` | `0d8a537efd467c03002dbbd6c0ad1ad07205e487` | `28f087b3fdb6af942e4760f42be84c131471d915` | ADR 0002 and glossary | 2, +11/-0 | md 2 | 0 |
| `toolsmith-d4dc0ee0f6` | `398b0908cd3335e4a745d23ea840201bd8e4346c` | `d4dc0ee0f6c081371cb829f91d996b6a31f4ddb8` | Ignore .env files; add .env.example | 2, +11/-0 | other 2 | 0 |
| `toolsmith-4bedb4d032` | `40b5bfddb71cb7768c1558803373cd123f10e65f` | `4bedb4d032e3bdc40cf1a2b0c37cee95f54ac392` | docs: add the mascot to the README and security score page | 3, +8/-0 | md 2, other 1 | 0 |
| `toolsmith-9be3218af6` | `e3128c0f9d842da090c89a39285c05b2b6fff783` | `9be3218af6a84c545f948c39d0eeb6e09fb68b45` | M7: format the new test and fixture | 2, +69/-30 | ts 1, other 1 | 2 |

The last row is a negative candidate only if the change is pure formatting. +69/-30 may hide a real change, so check it.

`toolsmith-d4dc0ee0f6` adds `.env.example`. A reviewer should confirm it holds no real secrets, which would make it a positive case.

## Merge commit (branch divergence)

| Case | Base (first parent) | Second parent | Head | Subject | Files, +/- |
|------|---------------------|---------------|------|---------|-----------|
| `toolsmith-63f3b1fa1a` | `cc3686d9cc0eb5a1c8afcd77541e31b18037c3c6` | `949a0e639cb55daecf31b155353ca75e5fa00216` | `63f3b1fa1a0fcfdc78c179377c51534c91a22d0d` | Merge `m2-import` (M2 fixes through attempt 21) into `mvp` | 21, +1695/-53 |

The history has several merges (`p=2` commits such as `ff128a2f27` and `24895ba566`) where `m2-import`, `m3-shape` and `m4-run` were merged into each other. A merge case tests whether the index handles two parents correctly. It needs a rule for what "the diff" means: first-parent diff, or each parent separately. That rule is a design decision for Milestone 5.

## Summary
- 21 candidates: 1 real PR, 9 feature commits, 4 fix commits, 6 docs/non-behavioral negatives, and 1 merge.
- Negatives are 6 of 21, about 29%, but all are guesses.
- Language mix: TypeScript is in most code cases. Python is the main language of the M9 commits, so the set exercises both. Go appears only in the M5 gateway commit, which is also the only clearly cross-language case.
- The real PR and fix commits touch security-sensitive code (credential handling, sandboxing). Findings there may carry real stakes, so labeling needs care.
- **Not done:** reading any diff, writing expected findings, checking whether the `docs/verification/` reports can serve as ground truth.
