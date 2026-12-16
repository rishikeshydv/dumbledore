# Architecture

Last updated: 2026-12-14
Status: Proposed design. Nothing is built yet. Items marked **[OPEN]** are decided in Milestone 1 or by an early spike.

## Core idea
Dumbledore keeps a **versioned knowledge graph** of a repository: files, definitions, imports, calls and tests as nodes, and their relationships as edges, each tied to a commit. For a PR it finds the graph entities touched by the diff and walks outward to callers, dependencies and tests. It then gives only that slice, with exact source snippets, to a model. The model's findings are checked against the real source before anyone sees them.

## Stack
| Layer | Choice | Why |
|-------|--------|-----|
| Application backend | Rust workspace | Decided in the milestones. Strong typing, predictable resource use for indexing. |
| Syntax parsing | Tree-sitter | Fast, incremental, multi-language syntax trees. It only understands syntax within a file. |
| Language detection | Extensions plus manifests (`package.json`, `pyproject.toml`, `go.mod`, ...) | Decides, per file, which analyzer runs. No default language. |
| Cross-file resolution | One language-aware analyzer per supported language, behind a common interface **[OPEN: which tools]** | Tree-sitter can't tell which function a call refers to across files or modules, so each language needs its own resolver. |
| Graph store | Neo4j (candidate) **[OPEN]** | Mature graph queries. The Rust driver is evaluated in Milestone 2. |
| Application database | PostgreSQL | Jobs, ingestion state, review results, feedback, audit trail. |
| Artifact storage | Object storage | Immutable source snapshots and evidence bundles. |
| Git provider | GitHub (candidate) **[OPEN]** | Provider-specific code is isolated in one module. |
| Model | Configurable provider | Selected by configuration, not code. Cost and latency are tracked per call. |
| Test sandbox | Isolated runner, optional | Only used when execution is approved. Resource-limited. |

## Structure
Rust workspace. Modules start deployed together and can be split later.

```
crates/
  shared-types/   Revision IDs, entity IDs, evidence and finding types, error types
  api/            HTTP API, webhook receiver, health checks, auth
  jobs/           Job queue, retries, idempotency, scheduling
  ingest/         Git provider client, commit/PR ingestion, snapshot capture
  indexing/       Language detection, Tree-sitter parsing, per-language extractors, orchestration
  analysis/       Cross-file resolution, PR diff mapping, context retrieval, review, test recommendation
  graph/          Graph schema, driver wrapper, revision-scoped queries
  review/         Model integration, prompts, structured output, citation validation, staleness
  runner/         Optional sandboxed test execution client
docs/             Prod-Spec.md, Architecture.md, MILESTONES.md
```

Rule: only `graph` talks to the graph database, and only `ingest` talks to the Git provider. Each of those is a seam where a different implementation could be swapped in.

## Main flows

### 1. Ingestion and indexing
1. A webhook, or a poll to recover missed events, delivers a commit or PR event to `api`.
2. `jobs` records the event under an idempotency key (repo + commit + event type), so duplicates do nothing.
3. `ingest` fetches the commit and stores an immutable snapshot in object storage.
4. `indexing` parses changed files and `analysis` resolves cross-file references. Edges it can't resolve are stored as **unresolved** or **uncertain**.
5. `graph` writes entities and edges tagged with the revision. When it finishes, the revision is marked **ready** in PostgreSQL.

### 2. Incremental update
For each new commit, only added, modified, deleted and renamed files are reprocessed. Relationships that point at changed files are invalidated and re-resolved. A full rebuild path exists, and tests compare incremental output against a clean rebuild of the same revision.

### 3. PR review
1. A PR event gives base and head SHAs.
2. If either revision isn't **ready**, the review is deferred or marked partial. It is never silently run on incomplete data.
3. `analysis` maps the diff to graph entities (handling deleted or unmapped code), then traverses callers, dependencies and associated tests under configured limits and ranking, within a context budget.
4. `review` sends that context to the model and requests structured findings.
5. Every cited location and excerpt is checked against the snapshot at the reviewed commit. Findings that fail are dropped or flagged.
6. Findings and test recommendations are posted through the PR integration and stored with the reviewed commit.
7. If a new head SHA arrives, earlier results are marked stale or suppressed. Audit records are kept.

### 4. Test recommendation and execution
Existing tests are linked from graph and repository evidence. Additional cases are proposed with explicit behaviors and rationale. If generation is supported for the pilot language, code is produced. If execution is approved, `runner` runs it in an isolated, resource-limited environment and records the command, result and failure output. Results are always labeled **suggested**, **generated** or **executed**.

## Data model (high level)
- **Graph (per revision):** `File`, `Definition`, `Import`, `Call`, `Test` nodes; edges such as `DEFINES`, `IMPORTS`, `CALLS`, `TESTS`. Each carries a stable entity ID, a revision, provenance (what produced it), a path and a span, and a confidence (`resolved`, `uncertain`, `unresolved`).
- **PostgreSQL:** repositories, ingestion events and jobs, revision readiness, review runs, findings with evidence, feedback, model cost records, audit log.
- **Object storage:** source snapshots by repo + commit, evidence bundles.

## Key Decisions
Format: what was decided, then a one-line reason.
- **Backend in Rust; databases and test runner are external services.** The milestones make Rust the backend language and don't require the infrastructure to be Rust.
- **Modules in one workspace, deployed together at first.** Clear boundaries without early microservice overhead.
- **Revision is part of every graph entity and every query.** Prevents mixing commits, which would give confidently wrong reviews.
- **Uncertain and unresolved edges are stored, not dropped.** Retrieval can show uncertainty instead of overstating it.
- **Readiness is tracked per revision.** An incomplete index is reported as incomplete.
- **Citations are validated against source at the reviewed commit.** Catches fabricated or stale model output before users see it.
- **Idempotent, retryable jobs keyed by event.** Duplicate webhooks and missed-event recovery are normal.
- **Incremental updates must match a clean rebuild.** This is the correctness test for the incremental path.
- **The model is behind a configurable interface.** The provider can change without rewriting review logic, and cost is tracked per call.
- **Test execution is optional and sandboxed.** Running generated code is risky. If it's off, the result says "unavailable".

## Open Questions
- Which analysis tool provides cross-file resolution for each supported language (for the pilot repo: TypeScript, Python, Go) and how it is called from Rust. Detection is easy; accurate resolution per language is the real work, so the supported set grows one language at a time. **[OPEN]**
- Handling for polyglot repos: edges that cross languages (for example a TypeScript service calling a Go gateway) are likely unresolved at first and are recorded as such. **[OPEN]**
- Neo4j vs. another graph store, pending a Rust driver evaluation (Milestone 2). **[OPEN]**
- Git provider and PR integration form (comments, checks, or both). **[OPEN]**
- Model provider and cost ceiling per review. **[OPEN]**
- Deployment environment, secret management, and the sandbox technology for test execution. **[OPEN]**
- Whether to store full snapshots or fetch from the provider on demand (retention and cost trade-off). **[OPEN]**
- Source-code retention period and what is sent to the model provider. **[OPEN]**
