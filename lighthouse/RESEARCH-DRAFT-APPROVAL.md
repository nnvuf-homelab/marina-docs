# Bounded Research with Draft Approval

**Status: implemented and deployed for Microsoft Learn research and manual-source
draft approval. Authenticated, owner-driven production acceptance is still
pending. The agentic RAG conversation-worker changes are implemented in source
but still require image promotion and the production rollout gate.**

This feature extends the [Lighthouse development plan](DEVELOPMENT-PLAN.md).

## Managed MCP connector work in progress

The Trawler-managed connector implementation is enabled in production as of
2026-12-04; authenticated user-session approval and execution remain unverified.
Lighthouse plans calls and records the owner's approval; Trawler owns connector
credentials, discovery and external MCP calls.
Chartroom displays the connector endpoint, tool and exact JSON arguments before
approval. Tool permissions and connector configuration are per owner. The model
may include private information in its proposed arguments, so the owner must
review the entire JSON object. Arbitrary tools may have side effects.

The managed mode replaces, rather than migrates, the legacy Microsoft Learn
configuration. Users must add `https://learn.microsoft.com/api/mcp` as a
connector without authentication, discover its tools and grant permissions
again. Legacy pending plans cannot execute in managed mode. Disabling managed
mode restores the legacy configuration but does not migrate managed credentials.
One approved plan permits one tool invocation; fetching a URL or invoking
another tool needs another reviewed plan. MCP output is attributed to the
connector endpoint, not independently verified as a primary source.

Trawler records each approved turn ID before invoking a tool and retains
successful results. A timeout, crash or failed response can leave the outcome
uncertain: retries with that ID do not execute the tool again. Inspect the
external system before explicitly approving a new plan. Cancellation cannot
undo a call already sent. At-most-once protection depends on the durable
Trawler journal; do not restore an older journal and resume queued turns without
reconciling potentially completed calls first.

See [Trawler's connector configuration and recovery gates](../trawler/README.md#managed-mcp-connectors)
before any rollout. Restricted private service access, backup/restore acceptance, release ordering
and live end-to-end verification remain required. Private service-to-service
TLS is not a rollout prerequisite; the HTTP trade-offs are documented there.

## Use case and scope

The agreed use case is: "Tell me about Azure Foundry." Conversation mode answers
from the owner's saved knowledge. Research mode can search Microsoft Learn after
the owner approves the exact public query, then gather evidence and prepare a
knowledge draft. Separately, manual-source research accepts a small list of
owner-supplied URLs. Clicking **Approve** makes that exact draft version ready
for citation. Research permission is not publication approval.

This is user-directed research, separate from background knowledge lifecycle
learning. The Chartroom Research conversation uses the durable
`knowledge-learning` connector workflow; manual URL acquisition uses the
`knowledge-worker` research queue. It is not authorization for unrestricted
crawling, model training, or live cluster changes. Follow the
[research and workload boundaries](../Infrastructure/docs/analysis/agentic-knowledge-system.md)
without treating the full target architecture as already implemented.

## Current foundations and gaps

- Lighthouse already provides owner-scoped collections, documents, chunks,
  vector retrieval, exact source citations, and durable ingestion/deletion jobs.
- Trawler already provides controlled single-URL public HTTPS acquisition,
  provenance, retained outcomes, retries, and an operator-authenticated upload
  helper. See [Trawler's contract](../trawler/README.md).
- Research conversations can use the allow-listed Microsoft Learn MCP
  connector after the owner enables it and approves the exact public query;
  private conversation text is not sent as the search query. This is not
  general web search.
- The manual-source research-run API, durable worker, staging boundary,
  versioned reports, exact-hash publication approval, and Chartroom review UI
  are implemented and deployed. Live readiness was verified on 2026-11-10;
  an authenticated end-user run through publication has not yet been accepted.
- Question-mode conversations use the agentic RAG worker: it decomposes a
  request into at most five answer parts, searches for each part plus the
  original question, and selects evidence across those searches within the
  configured context budget. Multipart generation must return a result for
  every part; unsupported parts are disclosed instead of silently omitted.
  Answers remain constrained to retrieved passages and citations. Recent
  conversation context can resolve follow-ups, but is not treated as evidence.
  Exact code/command requests preserve source text. The model's hidden
  reasoning is not returned.
- Research-mode conversations remain a separate workflow. `knowledge-learning`
  uses the owner-approved Microsoft Learn query and produces a cited response;
  it does not claim question-mode turns. Neither mode automatically starts a
  manual research run when evidence is insufficient.
- General web discovery beyond Microsoft Learn is not configured. Any later
  provider integration must preserve bounded budgets, source review, and the
  existing publication gate.
- An ordinary document upload is not a staging mechanism: once ingestion finishes,
  that document becomes retrievable. Research requires an explicit visibility
  boundary before reusing ingestion.

The UI keeps these paths distinct: **Conversations** answers from the library;
**Research** gathers external evidence and prepares a reviewed draft. The
question-mode conversation worker runs in `agentic-rag`; its desired Fleet
replica is now one, subject to image promotion and the separate rollout gate.

## Workflow and approval rules

These are the target safety rules. In the deployed UI, library Q&A and Research
are separate modes; insufficient evidence in a Q&A does not automatically start
a research run.

1. Search authorized saved knowledge and assess evidence sufficiency. A dependency
   outage is an error, not evidence that the topic is unknown. If research is
   disabled, preserve the current insufficient-evidence response.
2. With research enabled and a destination collection selected, create a durable,
   owner-scoped research run. Return its ID promptly so the UI can poll progress
   and cancel without holding the question request open.
3. Discover candidate URLs through a configured search provider, initially
   preferring official documentation for product questions. Enforce explicit
   query, URL, byte, time, and model-call budgets; no recursive crawling or
   unbounded planner loops.
4. Fetch selected URLs through Trawler's existing policy boundary. Retain the
   requested/final URLs, acquisition time, content hashes, and exact normalized
   evidence used by the report. Treat source instructions as untrusted data.
5. Index acquired evidence in research staging, isolated from normal collection
   search and question answering. Research retrieval and owner-authorized draft
   preview may access it; ordinary source/original endpoints must not bypass
   staging restrictions.
6. Generate and save an immutable draft report version with material claims
   linked to exact evidence versions/chunks, model identity, and uncertainty.
   Partial research must expose gaps; an unsupported report cannot be approved.
7. Let the owner inspect the saved draft and its evidence. Approval names the
   expected version and content hash and records the approver and timestamp.
   Reject stale approval requests with a conflict; never approve whatever version
   happens to be latest when the request arrives.
8. Publish approved evidence and the report through a recoverable, idempotent
   transition. Report publication states are `draft`, `publishing`,
   `ready_for_citation`, `rejected`, and `withdrawn`; ingestion status is separate.
   Only ready reports and their approved evidence are eligible for ordinary
   citations, regardless of vector-index contents.
9. Editing or regenerating creates a new draft version, never mutates an approved
   version. The previously approved version stays active until an explicit
   replacement or withdrawal. Retain report-to-evidence lineage and approval
   history under the documented retention/deletion policy.

Source approval means eligibility for retrieval, not proof that every source
claim is true. Approval does not publish unrelated staged acquisitions. Unapproved
source revisions remain staged even if their URL or bytes match approved content;
reuse must preserve owner and publication scope. A generated report must remain
distinguishable from primary evidence so it cannot corroborate itself in later
research.

## Ownership and API

- `knowledge-api` owns authenticated conversation/research APIs, durable turn
  submission, and persisted conversation state. `agentic-rag` claims only
  question-mode turns and performs bounded query planning, Qdrant retrieval,
  and cited answer synthesis. It uses the shared authorization/publication checks
  and does not fetch external URLs or mutate the corpus.
- `knowledge-api` owns authenticated run submission, report review, exact-version
  approval, withdrawal, and the publication boundary.
- `knowledge-worker` owns durable research orchestration, acquisition handoff,
  staged ingestion, report generation/verification, and publication work.
  Separate job kinds and dispatch explicitly: the existing ingest/delete worker
  must not claim research jobs as deletion work.
- `knowledge-learning` owns Research-mode conversation turns, allow-listed
  Microsoft Learn connector calls, and auxiliary evidence save/publication jobs;
  it does not claim question-mode turns or publish library documents without the
  separate draft review and approval action.
- Trawler owns public acquisition and SSRF enforcement. It must not receive
  browser sessions, Lighthouse bearer tokens, or database/vector credentials.
  Design a narrow, owner-bound asynchronous handoff; do not retain user session
  cookies in queued jobs or reuse read-only MCP tokens for writes.
- Chartroom owns the research toggle, destination selection, run progress,
  draft/evidence review, and explicit approval action.

Implemented owner-scoped routes:

| Route | Purpose |
| --- | --- |
| `POST /v1/research-runs` | Submit a bounded, idempotent research request |
| `GET /v1/research-runs/{id}` | Inspect progress, failures, budgets, and draft link |
| `POST /v1/research-runs/{id}/cancel` | Cancel without discarding retained outcomes |
| `POST /v1/research-runs/{id}/retry` | Retry an exhausted failed run using retained evidence |
| `GET /v1/reports/{id}/versions/{version}` | Review one saved version and its evidence |
| `POST /v1/reports/{id}/versions/{version}/approval` | Approve the exact hash/version |
| `POST /v1/reports/{id}/versions/{version}/rejection` | Reject a draft with a recorded decision |
| `POST /v1/reports/{id}/versions/{version}/withdrawal` | Stop an approved version supporting new answers |

## Implementation sequence and exit gates

1. **Persistence and visibility (implemented):** research runs, separate
   research jobs, report versions, evidence associations, and approval records
   through additive migrations. Enforce owner and publication checks in search,
   questions, direct source access, and post-generation citation rechecks before
   enabling acquisition. Keep workload-only services inside their workload
   packages, one top-level class per module; retain `workload.py` as the
   composition entry.
2. **Manual-source vertical slice (implemented and deployed):** accept a small
   list of permitted public URLs in an explicitly submitted research run. Reuse
   Trawler for fetches, stage evidence, save a verified draft, and implement
   exact-version approval. This proves the workflow before adding autonomous
   source selection.
3. **Broader bounded discovery (not implemented):** add a configured search
   provider beyond Microsoft Learn, evidence-sufficiency routing, budgets,
   cancellation, durable retries, and duplicate-run handling. Reuse the same
   review/publication path; do not silently send private conversation text to a
   provider.
4. **Review UI and recovery (UI and deterministic recovery paths implemented;
   live restore acceptance pending):** Chartroom progress and approval are
   wired. Backup/restore, deletion, vector rebuild, readiness, and metrics
   include research data and staged artifacts. Any future runtime changes still
   require a separate Infrastructure/Fleet handoff and explicit rollout gate.

Acceptance requires:

- The Azure Foundry scenario saves a cited draft, survives restart, and exposes
  exact supporting evidence for review.
- Before approval, draft text and staged sources never appear in ordinary search,
  answers, direct source/original access, or read-only MCP results.
- Approval makes only the named version and selected evidence eligible for
  citation; changed versions require fresh approval. Concurrent approval,
  rejection, withdrawal, and deletion cannot bypass publication checks.
- Cross-owner IDs, forged/stale hashes, injected source instructions, private
  URL targets, redirects, and budget exhaustion have explicit tested outcomes.
- Crashes between database and vector writes do not leak drafts; retries do not
  duplicate reports or publish an unintended version.
- A second question can cite the approved report with traceable primary evidence.
  Withdrawal/deletion prevents new citations, including during answer generation.
- Real-model evaluation checks summary support, coverage, provenance, uncertainty,
  and latency separately; the existing source-first acceptance gates still pass.
- Restore and index rebuild preserve both approval state and staging isolation.
  Deterministic fixtures prove the workflow; a live official-source Azure Foundry
  run is a separate acceptance check, not a network-dependent unit test.

## Implementation progress

The deployed Lighthouse and Chartroom implementation includes the manual-source
slice:

- Additive migration chain for owner-scoped runs, isolated research jobs,
  immutable report versions, source lineage, and decision history.
- One-to-three explicitly supplied HTTPS URLs are acquired by the durable
  knowledge-worker research queue through Trawler's existing single-URL API.
  Staged Lighthouse document IDs are reconciled back to Trawler's retained
  acquisition handoff record on retries.
  URL policy, DNS, redirects, MIME type, and byte/time limits remain Trawler's
  responsibility. No browser cookie or Lighthouse credential is sent to Trawler.
- Acquired normalized text and provenance are persisted as staged evidence.
  Staged documents have no active retrieval version or vector points, and
  ordinary search, answers, document listing/status, direct source, and original
  access recheck publication state.
- The worker creates a versioned, hash-addressed draft with source IDs and
  URLs, model identity, and an explicit unverified/uncertainty notice. Approval
  requires the exact version hash, records the owner and timestamp, and queues
  idempotent report and evidence publication. Approved reports have their own
  indexed documents; citations include report identity, version, and supporting
  chunk IDs to distinguish generated text from primary sources.
  Rejection and withdrawal are recorded;
  withdrawal hides evidence in PostgreSQL before vector cleanup.
- Artifact cleanup addresses are saved before object writes. Failed evidence
  storage retries reuse the retained Trawler acquisition without refetching;
  partial vector publication remains invisible until PostgreSQL admits the exact
  version. Deleting supporting evidence invalidates report citations.
- Backup quiescence and original verification include research jobs and staged
  originals; reindex includes only published evidence and can rebuild approved
  research documents from their normalized text. These recovery paths have
  deterministic local checks; an actual backup/restore round-trip remains to
  be verified.

The deployed Research workspace supports Microsoft Learn queries when the owner
has enabled the connector and approved the exact query. The connector restricts
results to `learn.microsoft.com` and bounds tool calls, response bytes, and
elapsed time. The Chartroom UI separates the private conversation message from
the public search query; only the approved query is sent to Microsoft Learn.

Remaining gaps: general web search outside Microsoft Learn, a handoff from an
insufficient-evidence conversation into a research run, replacement-version
workflow, an authenticated end-user production acceptance run, and a real
research-aware backup/restore round-trip. Generated claim support is not
independently proven by the model; owner review remains mandatory.

### Validation and live status (2026-11-10)

- Full Lighthouse backend and evaluation suite: **307 passed, 10 skipped**,
  using local fixtures for application behavior. These tests do not establish
  live model quality or a production research publication.
- Chartroom unit tests: **26 passed**. Research browser E2E: **24 passed**,
  including manual submission, durable reload, exact-version review,
  asynchronous publication, and withdrawal using test fixtures.
- Chartroom production build and ESLint passed.
- Read-only cluster checks: Lighthouse API, knowledge worker (including the
  research worker), and learning worker all reported Ready; conversation,
  learning, and connector capabilities were enabled. The API exposed research
  run/report decision routes, and `MARINA_TRAWLER_URL` was configured.
- The deployed Chartroom entrypoint referenced the same Vite JS/CSS asset names
  as the local production build.

Local test coverage includes staged-source isolation, exact-hash approval,
approved report retrieval with primary-evidence lineage, rejection, withdrawal,
cross-owner access, idempotent submission, cancellation, expired leases,
retained-source storage retries, partial vector-write recovery, reindexing, and
citation invalidation after supporting-evidence deletion.

- No live research run, model generation, approval, or production mutation was
  performed during this verification. An authenticated user must still accept
  the real-source-to-approved-library workflow.
