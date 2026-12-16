# Product Spec

Last updated: 2026-12-14
Status: Draft (derived from docs/MILESTONES.md; items marked **[ASSUMPTION]** or **[OPEN]** need confirmation in Milestone 1)

## Outcome
Dumbledore reviews pull requests and recommends tests. For each PR it gives a developer evidence-backed findings and test recommendations. Each one points to exact code at the exact commit that was reviewed. It gets this context from a versioned knowledge graph of the repository, not from loading the whole codebase into a model.

## Users
- **PR author:** wants fast, trustworthy feedback on a change before human review.
- **Reviewer:** wants to see what a change affects (callers, dependencies, tests) without tracing it by hand.
- **Pilot owner / stakeholder:** wants measurable evidence on quality, latency, freshness and cost to decide go/no-go.

## In Scope
- **Detect the languages in a repository** (from file extensions and manifests such as `package.json`, `pyproject.toml`, `go.mod`) and index each supported language into one repository knowledge graph (files, definitions, imports, calls, tests; uncertain links marked as uncertain). No language is hard-coded as the default.
- For files in a language with no analyzer, say so in the result ("not analyzed") instead of implying full coverage.
- Keep the graph current as commits land, with correct base/head revisions for concurrent PR branches.
- For a PR: map the diff to graph entities and retrieve callers, dependencies and associated tests within a fixed context budget.
- Produce structured review findings. Each has the reviewed commit, source locations, reasoning, an actionable suggestion, and a label separating **inferred risk** from **verified behavior**.
- Recommend existing and additional tests, with explicit behaviors and rationale.
- Optionally generate test code, and run it in an isolated sandbox if execution is approved. Report suggested, generated and executed tests separately.
- Deliver results through the agreed PR integration, with status, reviewed revision, evidence links and feedback (useful / incorrect / already addressed).
- Suppress or mark stale results after a new PR head; keep an audit trail.
- Operate the pilot: monitoring, alerts, access controls, retention/deletion, backup and restore.

## Out of Scope
- Languages that have no analyzer yet. They are detected and reported as not analyzed, not guessed at. Repositories beyond the pilot are also out of scope.
- Auto-merging, auto-approving, or pushing commits to a PR.
- Running tests when execution has not been approved. In that case it is shown as "unavailable".
- Training or fine-tuning models.
- General code search, chat, or IDE features unrelated to PR review.
- Multi-tenant SaaS concerns (billing, self-serve onboarding). **[ASSUMPTION]**
- Wider rollout. It depends on the Milestone 10 go/no-go decision.

## Constraints & Assumptions
- **Backend:** Rust workspace with separated modules (API, jobs, indexing, graph, analysis, shared types), initially deployable together.
- **External infrastructure** (need not be Rust): graph database, PostgreSQL, object storage, isolated test runner.
- **Parsing:** Tree-sitter for syntax. Cross-file semantics (what a call really resolves to) need language-aware analysis on top.
- **Candidate defaults, not confirmed:** GitHub as Git provider, Neo4j as graph database. **[OPEN]**
- **[OPEN]** Deployment environment and numeric targets for indexing time, update freshness, review latency, finding usefulness/accuracy and cost.
- **Revision correctness:** a query targets exactly one revision. The system never mixes revisions, and never serves an incomplete index as complete.
- **Grounding:** every citation is validated against the source at the reviewed commit before it is shown.
- **Security:** scoped Git credentials, secrets kept out of code and config files, defined retention and deletion of source and results, access controls exercised before the pilot ends.

## Functional Requirements
| ID | Requirement |
|----|-------------|
| F1 | Ingest commits and PR metadata for the pilot repo; store immutable snapshots keyed by repo + commit; handle deletes, renames and excluded content. |
| F2 | Deduplicate events; retry failed jobs without duplicating work; expose indexing status and errors. |
| F3 | Build a graph with stable entity identity, revision association and provenance; link entities to exact paths and spans. |
| F4 | Process additions, modifications, deletions and renames incrementally; provide a full rebuild/reconciliation path. |
| F5 | Track readiness per revision; defer or flag analysis when the requested revision is not indexed. |
| F6 | Retrieve PR context (callers, dependencies, tests) with configurable limits and ranking, returning snippets, graph evidence, revision IDs and uncertainty. |
| F7 | Generate findings through a configurable model integration with structured output, timeouts, retries and cost tracking. |
| F8 | Validate that cited locations and excerpts exist at the reviewed revision. |
| F9 | Mark or suppress findings after a new PR head; preserve audit information. |
| F10 | Recommend tests; optionally generate and execute them in an isolated, resource-limited environment, capturing commands, results and failures. |
| F11 | Show results in the PR workflow; capture feedback tied to finding + revision; avoid duplicate or outdated notifications. |
| F12 | Handle permission failures, unavailable indexes, empty findings and superseded reviews with clear messages. |

## Acceptance Criteria
Each maps to a milestone verification step.
- [ ] **M1:** The evaluation set (known relevant code, tests, independently reviewed findings, negative cases) can be reproduced from recorded base and head commits; stakeholders approve scope and baseline metrics.
- [ ] **M2:** A clean checkout starts the local stack, passes CI, and connects to every service; restart and migration procedures work.
- [ ] **M3:** A fixture repo ingested at two commits reproduces each snapshot; duplicate events and a failed-job retry produce the correct state.
- [ ] **M4:** On a fixture with cross-file calls, tests, ambiguous references and two revisions, nodes, edges and locations match manual labels; resolution precision and recall are recorded.
- [ ] **M5:** After a commit sequence (including delete, rename, duplicate event, branch divergence, missed event), each incremental result equals a clean rebuild of the same revision; update latency and memory are recorded.
- [ ] **M6:** On the labeled PR set, recall of relevant files, symbols and tests, plus latency and context size, are measured; cross-branch and stale-index cases are correct.
- [ ] **M7:** Human review of the historical set scores validity, usefulness and misses; fabricated citations are rejected and an updated PR head marks results stale; latency and cost are reported.
- [ ] **M8:** Test recommendations are compared with manually identified gaps; where execution is enabled, a passing test, a failing test and a timeout are each reported correctly.
- [ ] **M9:** An end-to-end PR plus a follow-up push, walked through with a pilot developer, shows correct links, statuses, feedback persistence, permissions and stale-result behavior.
- [ ] **M10:** An end-to-end pilot review at a known revision reproduces its metrics from stored evidence; restore and recovery are demonstrated; stakeholders review results against the Milestone 1 targets and record go/no-go.

## Success Metrics
Targets are **[OPEN]** until Milestone 1. Each needs a number, a measurement method and a baseline.
- Indexing time and update freshness (commit pushed → graph ready)
- Review latency (PR event → findings posted)
- Finding usefulness and accuracy (human-rated, plus developer feedback)
- Retrieval recall of relevant files, symbols and tests
- Cost per review
- Citation validity (should be 100% of shown citations)

## Decisions Log
Format: `YYYY-MM-DD — what was decided; one-line reason.`
- 2026-12-14 — Spec drafted from docs/MILESTONES.md with candidate defaults left open; the pilot choices belong to Milestone 1.
- 2026-12-16 — Pilot repo is `rishikeshydv/toolsmith` (first picked `coda`, dropped because it has no PRs); other defaults accepted. Details in docs/pilot/PILOT.md.
- 2026-12-16 — Owner decision: no default language. Dumbledore detects a repo's languages and analyzes the ones it has analyzers for; the rest are reported as not analyzed. Reason: the pilot repo is polyglot, and a fixed language would misrepresent coverage.
