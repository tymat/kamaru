## ADDED Requirements

### Requirement: Versioned external synthetic-enterprise contract
The validation harness SHALL consume a separately versioned Dockerized synthetic enterprise through an explicit contract containing CRM/messaging services, manifest, content digests, synthetic seeds, scale variants, and expected answers.

#### Scenario: Compatible artifact is supplied
- **WHEN** the external artifact provides contract version `1` and all required manifest/data/fixture fields
- **THEN** the harness verifies source paths/media/byte sizes/source-byte digests before parsing, verifies canonical digests/triple counts only afterward, checks expected-file kind/conditional requirements against each case, and uses its deterministic synthetic systems/data

#### Scenario: External artifact is missing or incompatible
- **WHEN** the reference is absent, has an unsupported contract, or has a digest mismatch
- **THEN** setup fails clearly without downloading an unpinned latest version or substituting private/customer data

### Requirement: Symbolic fixture identity resolution
Fixtures SHALL use symbolic IDs/IRIs and resolve server-generated UUID/artifact/overlay mappings through ordinary public ontology, DSL, and administration operations during setup; no privileged fixture-only path is permitted.

#### Scenario: Expected answer references a symbolic entity
- **WHEN** a reviewed fixture names a synthetic entity, rule, overlay, or artifact symbol
- **THEN** the harness resolves it through the captured public-operation mapping before comparison and never fabricates or directly injects a server UUID

### Requirement: Fully Dockerized offline validation environment
The end-to-end environment SHALL run Kamaru, PostgreSQL, KM, local embeddings, synthetic services, and test runners inside containers with no required host project toolchains or external provider.

#### Scenario: Offline journey runs
- **WHEN** the documented one-shot Compose end-to-end command runs with external network unavailable
- **THEN** the complete required journey executes using the pinned local embedding provider and returns actual test results

#### Scenario: Real container restart is required
- **WHEN** restart/down/up evidence requires real Docker lifecycle behavior
- **THEN** host-side CI orchestrates Compose directly, no application/workload container receives Docker control, and the run still tears down cleanly

#### Scenario: Test run finishes
- **WHEN** the one-shot workflow succeeds or fails
- **THEN** its services/processes stop, redacted result artifacts are written, and no independent development server is left running

### Requirement: End-to-end administrative and execution journey
The harness SHALL exercise tenant/account/role/token/policy administration, RDF import/default selection, definition publication, session creation, idempotent asynchronous DSL execution, polling, and exact expected query/traversal answers.

#### Scenario: Ontology query is executed through the public API
- **WHEN** an orchestrator submits an authorized program against the pinned synthetic snapshot
- **THEN** its final result matches reviewed expected entities/values/order/completeness and its audit identifies exact policy/snapshot/definition versions

#### Scenario: Admin dashboard is exercised
- **WHEN** the browser journey publishes a role, token, policy, access pattern, or DL-safe rule
- **THEN** actual browser forms and service evidence confirm capability checks, immutable versions, validation, and audit references

### Requirement: Scriptable deployment and recovery journey
The harness SHALL deploy the synthetic ontology, access patterns, reasoning rules, role/policy, and default through the noninteractive JSON administration CLI and SHALL verify idempotent reapplication, stale-plan conflict, partial-deployment recovery, and default-last behavior.

#### Scenario: Deployment plan is applied and retried
- **WHEN** the reviewed synthetic deployment plan is applied and then resumed with identical bundle/content/target identities
- **THEN** JSON output and server/audit evidence identify the same immutable resources without duplicate versions and existing sessions retain their pinned snapshots

#### Scenario: Deployment fails before default promotion
- **WHEN** an injected mid-deployment failure follows one or more committed actions
- **THEN** the CLI reports partial with exact per-action outcomes, subsequent defaults remain unchanged, and a reconciled resume or forward-only plan recovers without automatic immutable rollback

### Requirement: Reasoning and private-assertion journey
The harness SHALL assert untrusted overlay claims, invoke exact KM reasoning contexts, and verify class/property/relationship/custom-rule answers, inconsistency/completeness, trust, and derived lineage.

#### Scenario: Untrusted overlay affects reasoning
- **WHEN** a model assertion participates in an explicitly selected reasoning invocation
- **THEN** expected derived answers carry `model_asserted` or `mixed` trust and base snapshot content remains unchanged

#### Scenario: Assertion is retracted
- **WHEN** a later overlay version retracts an input assertion
- **THEN** current dependent artifacts become stale/excluded while historical reasoning and audit evidence remain reproducible

### Requirement: Derived graph and reasoning equivalence
The harness SHALL select only active, ready, `complete` derived graphs and SHALL compare base-plus-delta versus merged representations and fresh versus exact-context reused/retained/incremental KM execution for correctness, lineage, and measured behavior.

#### Scenario: Derived representations are compared
- **WHEN** the same complete reasoning context is materialized through supported candidate representations
- **THEN** deduplicated instances/values/related/traversal answers, deterministic order/cursors, provenance, and trust are equivalent, while raw timing/resource differences are recorded

#### Scenario: Reuse or incremental execution differs from fresh reasoning
- **WHEN** a reused or retained/incremental KM result differs from the fresh complete result for the exact semantic context
- **THEN** the case fails and no optimization is accepted; incomplete/inconsistent graphs never become query sources

### Requirement: Cross-turn offline memory journey
The harness SHALL store/load artifacts across turns and application restart and verify exact, metadata, text, and local semantic retrieval with authorized snippets and lineage. It SHALL activate the pinned local provider in a fresh tenant with no active identity before the first semantic query, observe index readiness, and use separate fresh tenants for alternative-provider/set-once lock cases.

#### Scenario: Restart occurs before retrieval
- **WHEN** Kamaru restarts after an artifact and its embedding commit
- **THEN** the same session can retrieve the exact value and authorized semantic candidate with unchanged digest/provenance

#### Scenario: Materialized semantic cursor changes underneath pagination
- **WHEN** artifacts are inserted, deleted, revoked, expired, or made ineligible between semantic pages
- **THEN** later inserts are excluded, every page is reauthorized, stale continuations return generic `semantic_cursor_stale` without member/reason/count/rank-gap/snippet/score/metadata disclosure while retaining the documented one-bit aggregate stale signal, and unrelated writes do not invalidate the cursor

#### Scenario: Provider and chunking edge cases run
- **WHEN** tests exercise deterministic chunks/dead letters, exact authorized scans, 384/2,000+/3,072/unsupported dimensions, OpenRouter substitution, missing egress confirmation, or provider retirement
- **THEN** actual results enforce frozen identity and dimensions, explicit corpus/query egress, no silent fallback/quantization/migration, and degradation of semantic operations only

#### Scenario: Natural-language search returns a candidate
- **WHEN** a reviewed semantic fixture is queried using the pinned local model
- **THEN** expected candidate inclusion and deterministic configuration-bound results match the fixture without treating scores as truth

### Requirement: Lifecycle, recovery, and operational evidence
The harness SHALL verify session close/delete and cascading cleanup/tombstones, account erasure without audit rewriting, audit archive/checkpoint/retention/capacity behavior, coordinated PostgreSQL/blob backup and tested restore, health/metrics/logs, and current-authority heartbeat cancellation. It SHALL also verify the ratified version 1 rule that every ready base-snapshot record, payload reference, and graph index remains retained, including when only historical audit references remain.

#### Scenario: Session deletion and account erasure retain evidence boundaries
- **WHEN** authorized lifecycle operations remove active payloads and separate mutable identity mappings
- **THEN** tombstones expose no deleted payload, queued/running work is handled by the execution contract, and original audit event bytes/digests remain unchanged

#### Scenario: Cleanup encounters a ready base snapshot without active dependents
- **WHEN** bounded staging/orphan and separately owned derived/memory cleanup run while a ready base snapshot has only historical audit references
- **THEN** its base record, canonical payload reference, and graph index remain intact and usable, while no unsupported availability claim is made for separately owned payloads

#### Scenario: Backup and upgrade are validated
- **WHEN** a coordinated database/blob recovery point is restored or a new KM pin is proposed
- **THEN** restore proves matching identities/dependencies and usable payloads, and the new reasoner remains inactive until published rules are revalidated and required acceptance/regression checks pass

### Requirement: Operational dashboard and audit journey
The harness SHALL inspect/cancel executions, manage artifact deletion, inspect/export audit evidence, verify chain status, configure local embeddings, and test configuration locking through actual operational services/UI.

#### Scenario: Audit export is inspected
- **WHEN** an authorized auditor downloads the journey's NDJSON/manifest
- **THEN** events contain required delegated/policy/reasoning/lineage/resource evidence and manifest range/count/verification agree with exported data
