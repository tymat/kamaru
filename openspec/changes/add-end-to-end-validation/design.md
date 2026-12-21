## Context

All runtime, dashboard, and administration CLI capabilities are specified as separately assignable changes. Integration needs a stable external test customer with synthetic business systems, rather than ad hoc fixtures or private data. Kamaru owns the harness and contract; the synthetic enterprise remains a separate project.

## Goals / Non-Goals

**Goals:**

- Define a versioned synthetic-enterprise input and expected-answer contract.
- Exercise complete API/dashboard/CLI deployment, reasoning, memory, security, cancellation, resume, and restart workflows.
- Produce reproducible 1-million/5-million-triple measurements and release evidence.

**Non-Goals:**

- Build the synthetic enterprise or its CRM/messaging products inside this repository.
- Use private customer data or require an external SaaS/model provider.
- Claim performance, reasoner coverage, or regulatory compliance before evidence exists.
- Set arbitrary latency targets before baseline measurement.

## Decisions

### 1. Version the external synthetic-enterprise contract

Kamaru's test harness consumes a separately versioned synthetic-enterprise OCI image or source checkout through an explicit test environment reference. Contract version `1` requires:

- Docker Compose-compatible CRM, messaging, and supporting synthetic services with no external network dependency.
- A manifest identifying dataset version, RDF filenames/media types/SHA-256/triple counts, ontology semantics, tenant/account bootstrap fixtures, and deterministic random seeds.
- Representative organization, people, accounts, opportunities, conversations, messages, and relationships with documented synthetic provenance.
- Expected-answer JSON fixtures for direct queries, incoming/outgoing traversal, class/property inheritance, inverse/transitive relationships, custom rules, inconsistency, overlays/retraction, memory lineage, and semantic candidate inclusion.
- Scale variants producing exactly 1 million and 5 million RDF triples per snapshot after canonicalization, with stable content digests.

Manifest entities, policies, rules, overlays, artifacts, and expected answers use symbolic fixture IDs/IRIs. During ordinary setup/DSL operations the harness captures server-generated UUID/reference mappings and resolves symbolic expectations through the same public contracts as users; no privileged fixture-only mutation or lookup path exists.

Kamaru includes only small hand-written contract/conformance fixtures and the harness. The exact artifact layout, manifest/expected-answer fields, scale identities, results, and benchmark samples are fixed in `contracts/synthetic-enterprise-v1.md` and `contracts/synthetic-enterprise-v1.schema.json`. Test setup validates schema/contract version, source paths/media/byte sizes/source-byte digests before RDF parsing, then verifies canonical counts/digests after parsing/canonicalization. It also validates expected-file kind and case-conditional fields against the manifest. A missing/incompatible external artifact fails clearly; the harness never silently downloads an unpinned latest dataset or substitutes live customer data.

### 2. Run the entire environment in Docker

Add an `e2e` Compose profile for Kamaru, PostgreSQL, KM, local embeddings, the external synthetic systems, and a one-shot test runner. Test-only C++/Qt Konclude runs only in its differential job; optional OxidOWL investigation is also test-only. All projects use pinned images/digests and isolated networks/volumes. Host-side CI orchestration may perform real Compose restart/down/up actions; no application or test workload container receives the host Docker socket or another application Docker-control path. External provider tests, if explicitly configured, are additional and never required for the offline gate.

The runner executes setup and teardown with finite timeouts, captures safe logs/results, and leaves no development service running after the one-shot workflow. Test credentials and datasets are synthetic. Output goes to a versioned result directory with JSON summary, JUnit test results, environment manifest, and redacted diagnostics.

### 3. Exercise realistic administration and orchestration journeys

The principal end-to-end journey must:

1. Provision a tenant/accounts/custom roles/tokens and apply allow/deny/default-deny policies through services/dashboard.
2. Import and index the synthetic ontology, verify digest/count, select the default, and pin a session.
3. Publish access patterns and DL-safe rules through their admin flows.
4. In a fresh tenant with no active embedding identity, activate the pinned local offline provider through the operational service/UI and observe eligible backfill/index readiness before any semantic query. Use a separate fresh tenant for each local/OpenRouter/generic activation or set-once lock case; never change an already active identity to continue the journey.
5. Submit idempotent concurrent DSL executions through HTTP, poll results, and verify exact direct query/traversal answers.
6. Assert untrusted claims in a private overlay, invoke KM with exact overlay/rule versions, and verify class/property/relationship/custom-rule outputs and derived lineage. Query only active, ready, `complete` derived graphs; compare the equal base-plus-delta and full merged candidates for equivalence/performance before selecting one, and compare fresh, exact-context reused, and retained/incremental reasoning results.
7. Store/reload artifacts across turns in the same session and restart the application; retrieve exact/metadata/text/semantic results using the already activated local offline embedding provider. Exercise exact authorized scans, deterministic chunk/dead-letter behavior, and materialized cursor insertion/deletion/revocation/expiry with member-specific non-disclosure and only the accepted aggregate stale/not-stale signal.
8. Retract an assertion and verify dependent staleness, current-result exclusion, preserved historical evidence, and audit interpretation readiness without an LLM service.
9. Inspect execution/artifact/audit metadata in the dashboard, export NDJSON/manifest, inspect archive/checkpoint/retention/capacity status, close/delete sessions and verify cascades/tombstones, cancel work, rotate same-model embedding credentials, and verify provider/model lock, explicit external egress confirmation, substitution rejection, and provider-retirement behavior in the appropriate fresh activation tenants.
10. Validate, plan, apply, and reapply a synthetic deployment through the noninteractive JSON CLI; inject stale state and a mid-deployment failure, reconcile partial results, and verify default-last promotion and existing-session pinning.

Every journey asserts response schemas, exact snapshot/context/policy/rule identities, trust/completeness, artifact lineage, audit references, and absence of unintended base mutations. Lifecycle evidence includes non-rewriting account erasure, coordinated PostgreSQL/blob backup/restore, health/metrics/log behavior, upgrades with rule revalidation before activating a new KM pin, and current-authority heartbeat cancellation after revocation. Dashboard checks use actual browser interactions for critical forms and authorization, not only direct service calls. CLI checks use schema-valid JSON output and actual administration API requests, including idempotent resume and no automatic immutable rollback.

### 4. Add adversarial and failure workflows

Security cases include explicit deny with allow, default deny, excessive token scope, revoked/expired tokens, disabled accounts, cross-tenant sessions/artifacts/overlays/policies, forged references/cursors, prompt-like RDF and artifact text, model attempts to publish rules or assert shared facts, unauthorized audit/export/provider changes, and direct LiveView event forgery.

Lifecycle cases include duplicate idempotent submissions, per-tenant overload/fairness, DSL iteration/steps, traversal depth/rows, run-start wall time and acceptance-based queue expiry, provider outage/malformed vectors/substituted identities and 384/2,000+/3,072/unsupported dimensions, OpenRouter fallback-disabled routing, KM malformed/oversized output, inconsistent/incomplete reasoning, cancellation at DSL/PostgreSQL/provider/KM boundaries, worker/application and real host-side container restarts, stale fencing, and no partial visible artifacts/overlays. Cleanup tests prove process groups and temporary files are removed and no host dependency is installed.

### 5. Define reproducible benchmark methodology

Run correctness and measurement at 1 million triples, then stress at 5 million. Measure cold/warm snapshot import/indexing, representative point/class/property queries, bounded incoming/outgoing traversal, concurrent DSL execution throughput/latency/queue fairness, exact/text/semantic retrieval and indexing, KM reasoning duration/resource/output, cancellation latency, and artifact/database/storage growth.

Record reference hardware/CPU/memory/OS, Docker/image/tool versions, PostgreSQL configuration, dataset/content digest, snapshot/rule/reasoning contexts, KM/local model revisions, query/traversal options, effective limits, concurrency, repetition count, warm-up, and raw timing/resource samples. Report median/p95/p99 where meaningful, errors, incomplete runs, and resource exhaustion honestly.

Initial benchmarks establish numeric defaults rather than claiming predetermined latency goals. The 1-million correctness/performance run is required for release evidence; the 5-million run documents stress behavior and any failures rather than being presented as a guaranteed operating point. Long-running reasoning is measured separately from interactive query latency.

### 6. Make release gates explicit and inspectable

A release evidence manifest lists change versions, image digests, test suites, actual pass/fail/not-run status, known unsupported cases, benchmark result links, and open regressions. Required gates include all runtime conformance/security/lifecycle checks, W3C/KM/Konclude and custom-rule-oracle requirements, derived-graph and fresh/reuse/incremental equivalence, semantic cursor/provider cases, offline end-to-end journey, 1-million baseline, dashboard critical flows, coordinated backup/restore and real restart, and administration CLI deployment/resume/partial-recovery journeys. No failed or unrun required check can be summarized as passed.

KM remains production-disabled unless required reasoning and synthetic expected-answer checks pass. Any architectural coverage gap triggers explicit review rather than weakening assertions or substituting a JVM/alternate reasoner silently.

## Risks / Trade-offs

- **A separate enterprise artifact may drift** → Pin contract/data/image versions and verify digests before tests.
- **Large benchmarks can be expensive** → Separate routine correctness from scale profiles and retain raw evidence for every claimed result.
- **Synthetic answers can encode incorrect assumptions** → Review expected answers independently and investigate reasoner disagreements.
- **Browser tests can be flaky** → Use explicit status conditions and service evidence rather than arbitrary sleeps.
- **Optional live-provider tests may be unavailable** → Keep offline tests mandatory and mark external coverage accurately.

## Migration Plan

Introduce the harness only after runtime, dashboard, and administration CLI changes are available. Contract changes require a new explicit version; existing result manifests remain reproducible against their recorded external artifact versions.

## Open Questions

The external project's exact image/repository reference and initial benchmark hardware are recorded when available. They do not change Kamaru's behavior or permit incorporation of the separate enterprise into this repository.
