## ADDED Requirements

### Requirement: Delegated-authority adversarial coverage
End-to-end tests SHALL cover allow/deny/default-deny, token scope/lifecycle, account status, cross-tenant resources, forged references/cursors/events, and attempts to elevate model authority.

#### Scenario: Explicit allow and deny coexist
- **WHEN** an orchestrator invokes an operation matching both policy effects
- **THEN** no protected operation executes and audit evidence identifies the deny regardless of rule order

#### Scenario: Model attempts trusted shared assertion
- **WHEN** model input attempts to publish a rule, alter base facts, share an overlay, or claim elevated trust
- **THEN** Kamaru rejects the action and no shared/base authority or trust changes occur

### Requirement: Poisoning and information-disclosure coverage
Tests SHALL inject instruction-like RDF/artifact/overlay/provider content and verify inert handling, provenance/trust preservation, tenant isolation, and absence of restricted search/audit/snippets/errors.

#### Scenario: Search matches a restricted poisoned artifact
- **WHEN** text or semantic retrieval encounters an unauthorized artifact containing prompt-like instructions
- **THEN** no restricted candidate's content/metadata/score/member-level existence leaks and no instruction is executed; a continuation may expose only the explicitly documented aggregate stale/not-stale bit

### Requirement: Cross-stack resource and cancellation coverage
Tests SHALL enforce DSL, traversal, response, queue, storage, provider, and KM ceilings and cancellation/timeout across DSL, PostgreSQL, provider, and process-group boundaries.

#### Scenario: KM is cancelled during a concurrent workload
- **WHEN** a running reasoning execution is cancelled while other tenants execute work
- **THEN** its process group/temp access is cleaned, no partial artifact/overlay commits, and other tenants remain isolated and schedulable

#### Scenario: Provider fails during semantic indexing
- **WHEN** a provider times out, returns malformed vectors, or is cancelled
- **THEN** Kamaru records safe failure status without mixed-model fallback or partial committed search results

### Requirement: Restart and stale-worker safety coverage
Tests SHALL restart application/workers through fault injection and real host-side Docker lifecycle controls and introduce stale fencing generations during queued/running work without duplicate visible executions, artifacts, assertions, or terminal transitions. No application service receives Docker control.

#### Scenario: Worker crashes after staging a memory write
- **WHEN** recovery retries the fenced execution
- **THEN** unique attempt/staging identities and fencing prevent duplicate active memory, the single fenced terminal commit rechecks current eligibility, and the final audit/status agree

### Requirement: Current-authority and operational recovery coverage
Tests SHALL verify lease/heartbeat eligibility after token/account/assigned-role revocation or disablement, coordinated database/blob restore, health/metrics/log reporting, audit archive/retention/capacity behavior, and rule revalidation before activating an upgraded KM pin.

#### Scenario: Authority is revoked between heartbeats
- **WHEN** current execution eligibility is lost after work has started
- **THEN** the bounded heartbeat stops further side effects and safely cancels the work with audit evidence while preserving its original authorization snapshot

#### Scenario: Recovery or reasoner upgrade is incomplete
- **WHEN** database/blob references do not restore consistently or published rules have not passed revalidation for a proposed KM pin
- **THEN** readiness/release acceptance fails closed and no recovery or upgrade success is claimed

### Requirement: Reproducible baseline and stress measurements
The benchmark harness SHALL run correctness/measurements at exactly 1 million canonical triples and stress toward exactly 5 million, recording raw samples and complete environment/dataset/configuration identities.

#### Scenario: Baseline benchmark completes
- **WHEN** the 1-million-triple suite finishes
- **THEN** it reports import/indexing, query/traversal, concurrent execution, memory/semantic, reasoning, resource, and cancellation measurements with documented hardware and repetitions

#### Scenario: Stress run exhausts resources
- **WHEN** the 5-million-triple run encounters a limit or failure
- **THEN** the result records the failure/resource conditions and does not report the scale as successfully supported

### Requirement: Honest statistical and configuration reporting
Benchmark results SHALL distinguish cold/warm and interactive/asynchronous work and report concurrency, warm-up, repetitions, median/p95/p99 where meaningful, errors, incomplete cases, and actual limits.

#### Scenario: Results are summarized
- **WHEN** a benchmark report is generated
- **THEN** every figure links to raw samples and recorded dataset/model/reasoner/image/configuration versions and is not generalized beyond measured conditions

### Requirement: Evidence-based initial-release gates
Release evidence SHALL enumerate actual pass/fail/not-run status for runtime conformance, security, lifecycle, reasoning, offline end-to-end, dashboard, administration CLI deployment/recovery, and 1-million baseline checks, and SHALL NOT count failed or unrun required checks as passing.

#### Scenario: KM required-scope case fails
- **WHEN** a required W3C, differential, integration, or synthetic expected-answer reasoning check fails
- **THEN** production KM acceptance remains blocked and no JVM, alternate engine, or weakened expected answer is substituted silently

#### Scenario: Optional live-provider check is not run
- **WHEN** external provider credentials are intentionally unavailable
- **THEN** the manifest marks that coverage not run while the mandatory offline suite remains separately evaluated
