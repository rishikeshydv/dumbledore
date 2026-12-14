# Dumbledore — Build Milestones

## Direction and assumptions

Dumbledore reviews pull requests and recommends tests using a versioned repository knowledge graph. Build the application backend in Rust. The graph database, PostgreSQL, object storage, and any isolated test runner are external infrastructure; they do not need to be written in Rust. Use a Rust workspace with clearly separated modules, initially deployable together where practical.

Choose the first target programming language, Git provider, pilot repository, deployment environment, and measurable latency and quality targets before the relevant milestones. GitHub and Neo4j are candidate defaults, not confirmed requirements. Tree-sitter provides syntax parsing; cross-file semantics require language-aware analysis. Milestones build on one another; complete each verification before treating that milestone as done.

## 1. Define the pilot and evaluation baseline

**Goal:** Agree on a narrow first use case and a measurable definition of success.

**Complete when:**
- [ ] Select a pilot repository, first analyzed language, Git provider, deployment environment, and representative PRs.
- [ ] Agree on initial review and test recommendation scope, permissions, code handling, and retention.
- [ ] Define targets for indexing time, update freshness, review latency, finding usefulness and accuracy, and cost. Record baseline repository size and test environment.
- [ ] Create a version-pinned evaluation set with known relevant code, tests, and independently reviewed findings, including negative cases.

**Verification:** A reviewer can reproduce the evaluation set from recorded base and head commits; stakeholders approve the scope and baseline metrics.

## 2. Rust workspace and operational foundation

**Goal:** Establish a runnable, observable, testable backend.

**Complete when:**
- [ ] Create a Rust workspace for API, jobs, indexing, graph, analysis, and shared types; document local setup.
- [ ] Configure formatting, linting, tests, CI, configuration, structured logs, and health checks.
- [ ] Provision local development services for the graph store, application database, and artifact storage; evaluate the Rust graph driver.
- [ ] Establish secret management, migrations, dependency checks, and failure reporting.

**Verification:** A clean checkout starts the local stack, passes CI checks, and connects to each service; restart and migration procedures are exercised.

## 3. Repository ingestion and source snapshots

**Goal:** Reliably capture the exact repository state used for analysis.

**Complete when:**
- [ ] Connect a pilot repository using scoped credentials and ingest commits and PR metadata.
- [ ] Store or access immutable source snapshots identified by repository and commit; handle deleted files, renames, and excluded content.
- [ ] Track ingestion state and retries without duplicating jobs; expose indexing status and errors.

**Verification:** Ingest a fixture repository at two commits, reproduce each snapshot, and verify duplicate events and a failed job retry yield the correct state.

## 4. Initial repository knowledge graph

**Goal:** Build a queryable graph for the first supported language.

**Complete when:**
- [ ] Define stable entity identities, revision association, provenance, and graph schema for files, definitions, imports, calls, and tests where resolvable.
- [ ] Parse source using Rust-compatible tooling; add language-aware resolution for cross-file references and record unresolved or uncertain edges.
- [ ] Persist graph data and link entities to exact source paths and spans; document graph-driver limitations.
- [ ] Support querying a specified repository revision without silently mixing revisions.

**Verification:** Index a fixture with cross-file calls, tests, ambiguous references, and two revisions. Compare nodes, edges, and source locations against manually labeled expectations; record resolution precision and recall.

## 5. Incremental updates and revision correctness

**Goal:** Keep graph context current as repositories and PR branches change.

**Complete when:**
- [ ] Incrementally process additions, modifications, deletions, and renames; invalidate affected relationships and re-resolve impacted files.
- [ ] Support base and head revisions, concurrent PR branches, idempotent event processing, and recovery from missed events.
- [ ] Track index readiness per revision and expose failures instead of serving incomplete context as complete.
- [ ] Provide a full rebuild or reconciliation path.

**Verification:** Apply a sequence of commits and compare each incremental result with a clean rebuild of the same revision, including deletion, rename, duplicate event, branch divergence, and missed-event recovery. Record update latency and memory.

## 6. PR context retrieval

**Goal:** Assemble traceable context for a specific PR without loading the entire graph into the model.

**Complete when:**
- [ ] Ingest base/head SHAs and diff; map changes to graph entities and handle deleted or unmapped code.
- [ ] Traverse relevant callers, dependencies, and associated tests with configurable limits and ranking.
- [ ] Return exact source snippets, graph evidence, revision IDs, and uncertainty within an explicit context budget.
- [ ] Defer or clearly flag analysis if the requested revision is not indexed.

**Verification:** Run the labeled PR set and measure recall of relevant files, symbols, and tests, plus latency and context size. Inspect cross-branch and stale-index cases for revision correctness.

## 7. Evidence-backed review

**Goal:** Produce useful, grounded findings for a PR.

**Complete when:**
- [ ] Add a configurable model integration and review orchestration with structured outputs, timeouts, retries, and cost tracking.
- [ ] Each finding identifies the reviewed commit, changed or supporting source locations, its reasoning, and an actionable suggestion.
- [ ] Validate that cited locations and excerpts exist at the reviewed revision; distinguish inferred risk from verified behavior.
- [ ] Suppress or mark stale results after a new PR head; preserve audit information.

**Verification:** Run the historical evaluation set with human review of validity, usefulness, and missed issues. Include fabricated citations and an updated PR head to confirm validation and staleness handling; report latency and cost.

## 8. Test recommendations and execution

**Goal:** Identify relevant tests and propose meaningful additional coverage.

**Complete when:**
- [ ] Link existing tests using available graph and repository evidence; recommend cases with explicit behaviors and rationale.
- [ ] Generate test code when supported by the pilot language and record whether it has been executed.
- [ ] If test execution is approved and available, run it in an isolated, resource-limited environment and capture commands, results, and failures. Otherwise present execution as unavailable.
- [ ] Separate suggested, generated, and successfully executed tests in the result.

**Verification:** For selected PRs, check recommendations against manually identified test gaps. Where execution is enabled, run a passing test, a failing test, and a timeout; confirm status and evidence are correctly reported.

## 9. Developer experience and feedback

**Goal:** Make results easy to understand and act on in the selected workflow.

**Complete when:**
- [ ] Provide the agreed PR integration or interface with analysis status, reviewed revision, evidence links, and test recommendations.
- [ ] Allow useful, incorrect, and already-addressed feedback; retain it with the finding and revision.
- [ ] Handle permission failures, unavailable indexes, empty findings, retries, and superseded reviews clearly.
- [ ] Prevent duplicate or outdated notifications during repeated events.

**Verification:** Walk through an end-to-end PR and a subsequent push with a pilot developer; verify links, statuses, feedback persistence, permissions, and stale-result behavior.

## 10. Pilot hardening and release decision

**Goal:** Determine whether Dumbledore is reliable and valuable enough for wider use.

**Complete when:**
- [ ] Run the agreed pilot and compare review quality, test usefulness, latency, freshness, and cost against milestone 1 targets.
- [ ] Add monitoring and alerts for job failures, queue backlog, indexing lag, graph health, model errors, and resource usage.
- [ ] Exercise access controls, retention/deletion, backup and restore, incident response, and recovery procedures.
- [ ] Document known language and graph limitations, operating procedures, and a prioritized list of pilot findings.
- [ ] Record a go/no-go decision and owners for unresolved issues.

**Verification:** Complete an end-to-end pilot review at a known revision, reproduce metrics from stored evidence, demonstrate restore and recovery, and have stakeholders review the results against agreed targets.
