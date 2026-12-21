# Kamaru Implementation Plan

**Status:** Specification and contributor-coordination baseline; no implementation authorized or completed by this document

**Architecture baseline:** [Kamaru Architecture](../docs/ARCHITECTURE.md)

This plan covers the complete initial-release specification set. Every change has a proposal, design, capability deltas, scenarios, and an unchecked implementation checklist under `openspec/changes/`. Read the architecture and the owning change before starting a task.

## 1. Work rules

1. **One owner per change.** Assign exactly one contributor, agent, or harness as the change owner. That owner coordinates its checklist, tests, and handoff. A workstream label below is an assignment role, not an additional person or agent.
2. **Complete prerequisites first.** A later change consumes completed, tested contracts. Do not implement against another contributor's unfinished branch or guessed interface.
3. **Keep capability ownership stable.** Edit only the owning change's specification and implementation area. Do not resolve a dependency by editing another owner's capability spec.
4. **Preserve scope.** No V8, JavaScript, Lua, dynamic host evaluation, arbitrary SPARQL, shared overlays, fine-grained ACLs, independent orchestrator authority, JVM, production Konclude, visual ontology IDE, or provider/model migration may appear incidentally.
5. **Use Docker for everything.** Builds, dependencies, services, test tools, reasoners, local models, and checks run in containers. Do not install project toolchains on contributor workstations.
6. **Report evidence honestly.** Check a task only after its implementation and required verification are complete. Failed and unrun tests are not passes; benchmark figures require raw measurements.
7. **Integrate through contracts.** Cross-change behavior belongs in the owning contract below. If it is insufficient, pause the dependent task and propose a contract clarification or new change rather than silently adding behavior.
8. **Run acceptance spikes before dependent implementation.** RDF parser/security/scale evidence precedes snapshot-ingestion acceptance; exact KM/rule/checker/materialization evidence precedes KM integration; exact semantic-search/cursor/dimension/provider evidence precedes semantic integration. Operational spikes cover queue/audit contention, malformed tenant settings, fencing/revocation, cleanup, and coordinated backup/restore. Spikes remain unchecked until actually run.
9. **Serialize integration conflicts.** Dependency lockfiles, application supervision, routers, capability registries, migration ordering, and Compose files have identified owners below. Later changes make minimal additive changes through review rather than rewriting them.

### Frozen decision boundary

Every change implements the owner-ratified architecture frozen on 2026-12-21. The four accepted tradeoffs are normative: KM remains the only production reasoner with a defect-driven fork contingency; reasoning remains asynchronous without an interactive-latency guarantee; version 1 retains every ready base snapshot and graph index; and a stale semantic cursor may disclose only one aggregate stale/not-stale bit, never member-specific information.

Exactly two benchmark-gated implementation choices remain: base-plus-normalized-delta versus full merged derived-graph representation, and the pinned local embedding model/artifacts. Neither candidate is preselected. Numeric ceilings, optional reasoning reuse/incremental execution, optional ANN/`halfvec`, dependency pins, and other measured behavior follow their settled requirements and acceptance gates; they are not additional deferred architectural choices. Evidence may block release or resolve the two stated choices within their settled boundaries, but it does not silently reopen the frozen architecture.

## 2. Dependency waves

A change may start when all earlier dependencies are complete. Changes in the same wave are intended to be independently assignable and safe to develop in parallel through the contracts in section 4.

| Wave | Changes and sole-owner assignment | Prerequisites and parallelization |
| --- | --- | --- |
| **1 — Required executable core** | `bootstrap-core-runtime` (`runtime-1`) | First implementation change. Establishes Docker, OTP, DSL grammar/AST, static validation, bounded execution, and cancellation. |
| **2 — Required persistence core** | `add-postgresql-foundation` (`data-1`) | After bootstrap. Not parallel with identity/snapshot schema work because it defines their tenant/RLS foundation. |
| **3 — Independent resource foundations** | `add-tenant-identity-access` (`security-1`); `add-ontology-snapshots` (`ontology-1`) | After persistence. These two can run in parallel; snapshots use tenant contexts but do not depend on account/role tables. The pinned RDF acceptance spike precedes dependent ingestion implementation. |
| **4 — Independent policy, graph, and evidence features** | `add-structured-audit` (`audit-1`); `add-ontology-access` (`ontology-2`) | Audit after identity. Ontology access after identity and snapshots. They can run in parallel; ontology access emits through the agreed audit proposal contract and completes audit integration after the audit contract is available. |
| **5 — Required public execution core** | `add-execution-api` (`api-1`) | After bootstrap, persistence, identity, snapshots, and audit. This is the production integration point for registered DSL operations. |
| **6 — Durable memory and web foundation** | `add-artifact-memory` (`memory-1`); `add-dashboard-foundation` (`web-1`) | Artifact memory after execution API. Dashboard foundation after identity and the API's Phoenix HTTP foundation. These can run in parallel. |
| **7 — Independent memory extensions** | `add-assertion-overlays` (`memory-2`); `add-semantic-memory` (`semantic-1`) | After artifact memory. Semantic memory also needs identity/RLS/audit; overlays need snapshots/execution. They can run in parallel. |
| **8 — Reasoning integration** | `add-km-reasoning` (`reasoning-1`) | After overlays, ontology access, artifact memory, execution API, and audit. The exact KM/checker/rule/materialization acceptance spike precedes integration; KM is enabled only after required evidence passes. This change owns the full derived-graph path. |
| **9 — Independent administration features** | `add-admin-dashboard` (`web-2`); `add-operations-dashboard` (`web-3`); `add-administration-cli` (`automation-1`) | Admin after dashboard foundation, identity, snapshots, ontology access, and KM rule definitions. Operations after dashboard foundation, execution API, artifact memory, semantic memory, and audit. CLI after execution API, identity, snapshots, ontology access, audit, and KM rule definitions; it does not depend on dashboard UI. All three can run in parallel. |
| **10 — Whole-system acceptance** | `add-end-to-end-validation` (`validation-1`) | After all runtime, dashboard, and CLI changes. Owns the external synthetic-enterprise contract, whole-system tests, CLI deployment/recovery journeys, and scale/release evidence. |

### Required-first path

Waves **1–5** are the prerequisite core: Docker/DSL, persistence/RLS, identity/policy, snapshots/graph, audit, ontology operations, and asynchronous execution. Waves **6–8** build the initial release's differentiating memory and reasoning behavior. Dashboard and scriptable-administration feature work waits until wave **9**, and whole-system release validation is wave **10**.

The longest dependency chains run through artifact memory and overlays into KM, and through artifact memory into semantic memory and operations. Starting identity and snapshots together in wave 3, then audit and ontology access together in wave 4, removes avoidable serialization.

## 3. Capability ownership

| Change | Owned capabilities |
| --- | --- |
| `bootstrap-core-runtime` | `containerized-development`, `dsl-programs`, `bounded-dsl-execution` |
| `add-postgresql-foundation` | `postgresql-persistence`, `tenant-data-isolation` |
| `add-tenant-identity-access` | `tenant-identity`, `delegated-authorization` |
| `add-ontology-snapshots` | `ontology-snapshots`, `graph-indexing` |
| `add-structured-audit` | `structured-audit` |
| `add-execution-api` | `orchestrator-http-api`, `asynchronous-executions` |
| `add-ontology-access` | `ontology-dsl-operations`, `published-access-patterns` |
| `add-artifact-memory` | `durable-artifacts`, `artifact-retrieval-lifecycle` |
| `add-assertion-overlays` | `session-assertion-overlays`, `assertion-validation` |
| `add-km-reasoning` | `dl-safe-rule-definitions`, `km-reasoning` |
| `add-semantic-memory` | `embedding-provider-configuration`, `semantic-artifact-retrieval` |
| `add-dashboard-foundation` | `dashboard-web-security`, `dashboard-shell` |
| `add-admin-dashboard` | `identity-policy-admin-ui`, `ontology-definition-admin-ui` |
| `add-operations-dashboard` | `execution-memory-operations-ui`, `audit-embedding-operations-ui` |
| `add-administration-cli` | `administration-http-api`, `administration-cli`, `deployment-bundles` |
| `add-end-to-end-validation` | `synthetic-enterprise-validation`, `scale-and-release-validation` |

The set contains **16 changes and 33 capabilities**. All current deltas are `ADDED` because no capability has been archived as a baseline yet.

## 4. Cross-change contracts

| Owning change | Contract supplied | Required consumers and boundary |
| --- | --- | --- |
| Bootstrap | Versioned data-only AST, parser/validator, operation registry, DSL values/errors, limits, cancellation context, Docker toolchain | Ontology access, memory, overlays, KM, and semantic memory register exact operations; they do not add host evaluation or alter pure-language semantics. |
| PostgreSQL foundation | `Kamaru.Context`, `Kamaru.Repo.with_tenant/2`, tenant-safe keys, RLS helpers, migration/store conventions, query cancellation | Every database-backed change uses these; no domain creates an unscoped repository path or bypass role. |
| Identity/access | Capability registry, accounts/roles/tokens, delegated principal, authorization snapshots, policy decision/evidence | API, dashboard, graph, reasoning, memory, audit, and provider operations use the same authorizer; no local role checks or model override. |
| Ontology snapshots | Immutable snapshot IDs/digests, storage adapter, default resolution/session-pinning values, bounded graph reader/cursors | Execution pins snapshots; ontology access reads graphs; KM receives exact payloads; artifacts/audit retain identities. |
| Structured audit | Versioned event envelope, canonical digest chain, append-only writer, reader/export and fail-closed behavior | All producers use typed event details and verified actor context; no producer updates events or logs secrets instead. |
| Execution API | `/api/v1` schemas, sessions/executions and close/delete, idempotency, fencing generation, unique attempt/staging identities and side-effect bookkeeping, effective limits, deterministic scheduling, cleanup callbacks | Side-effecting operations commit with the execution fence. Memory/overlays/KM/providers implement cleanup and fenced commit, not separate job states. |
| Ontology access | Typed entity/RDF values, explicit-only base graph operations/completeness, access-pattern registry, graph-source interface, central result limits | KM supplies active, ready, `complete` derived graph sources; patterns cannot expand authority or call nested patterns; no raw SPARQL is added. |
| Artifact memory | Versioned value codec/reference, staged payload store, lineage/trust, lifecycle/dependency events, shared text projection | Overlays invalidate dependents; KM produces derived artifacts; semantic memory indexes the same text/lifecycle; dashboard uses metadata services. |
| Assertion overlays | Exact overlay/version references, untrusted provenance, single-writer optimistic changes, retraction events | KM selects exact versions only; artifact memory propagates staleness; no consumer mutates base snapshots or shares overlays. |
| KM reasoning | Exact accepted rule profile, immutable rule versions, reasoning-context manifest, per-call complete/incomplete/inconsistent outcomes, normalized derived RDF plus separate evidence, benchmark-selected base-plus-delta or full merged indexes with neither preselected, deduplicated reads/traversal, readiness, retention/invalidation/GC, and exact-context reuse | Ontology access explicitly selects only active, ready, complete derived graphs; audit preserves context; E2E gates production adoption. C++/Qt Konclude and optional OxidOWL stay test-only. |
| Semantic memory | Set-once frozen embedding identity, provider adapters, tenant/configuration-pinned vectors, exact authorized same-session scans, materialized cursors with member-specific non-disclosure and only the accepted aggregate stale/not-stale signal, deterministic chunks, semantic-search results/status | Operations dashboard configures/rotates only with explicit external egress confirmation; artifact memory remains source of truth; no consumer substitutes a model, silently quantizes, or mixes vector spaces. |
| Dashboard foundation | Local web principal/session, tenant-bound routes, mount/event authorization, shared components/security | Admin and operations register screens only; all domain mutations call owning services and recheck authorization. |
| Administration CLI | `/api/v1/admin` OpenAPI, bundle/plan/output schemas, CLI commands/exit codes, idempotent apply/resume, partial/default-last semantics | Operators/CI and E2E use the public administration API; CLI reuses domain services and delegated authority with no database, BEAM, LiveView, arbitrary host-code, or secret-lifecycle side channel. |
| E2E validation | External synthetic-enterprise contract, result/evidence manifests, benchmark method | All prior changes supply test hooks through public/service contracts; the separate enterprise is not imported into the runtime. CLI deployment/recovery evidence is a required release journey. |

### Normative supporting contracts

These artifacts remove implementation ambiguity without adding capabilities or changing the dependency waves:

| Contract | Owning change and contents |
| --- | --- |
| [Core DSL v1](changes/bootstrap-core-runtime/contracts/dsl-core-v1.md) | `bootstrap-core-runtime`: lexical rules, complete grammar, precedence, scopes, evaluation, scalar JSON values, errors, and step/iteration accounting. |
| [Capabilities and baseline roles v1](changes/add-tenant-identity-access/contracts/capabilities-v1.md) | `add-tenant-identity-access`: exact operation capability names, resource semantics, baseline role membership, and registry evolution. |
| [Orchestrator OpenAPI v1](changes/add-execution-api/contracts/openapi-v1.json) | `add-execution-api`: machine-readable OpenAPI 3.1 routes, parameters, bodies, responses, status values, errors, and resource metadata. |
| [Ontology DSL v1](changes/add-ontology-access/contracts/ontology-dsl-v1.md) | `add-ontology-access`: graph/RDF values, derived graph selection, exact operation options/results, traversal paths, collection helpers, and pattern parameter schemas. |
| [Artifact format v1](changes/add-artifact-memory/contracts/artifact-format-v1.md) | `add-artifact-memory`: canonical payload envelopes, tag registry, metadata/lineage, memory calls, lifecycle versions, and deletion. |
| [Assertion DSL v1](changes/add-assertion-overlays/contracts/assertion-dsl-v1.md) | `add-assertion-overlays`: lazy default overlay, RDF constructors, assertion/retraction results, current-version reads, and exact reasoning references. |
| [Reasoning DSL v1](changes/add-km-reasoning/contracts/reasoning-dsl-v1.md) | `add-km-reasoning`: rule grammar, safety/publication envelope, `reason` options/results, manifest fields, and errors. |
| [Semantic search v1](changes/add-semantic-memory/contracts/semantic-search-v1.md) | `add-semantic-memory`: search options/results, fixed-decimal scores, cursor identity, authorization sequence, and errors. |
| [Dashboard routes v1](changes/add-dashboard-foundation/contracts/dashboard-routes-v1.md) | `add-dashboard-foundation`: browser routes, capability requirements, LiveView event names/fields, downloads, and shared responses. |
| [Administration CLI v1](changes/add-administration-cli/contracts/cli-v1.md), [administration OpenAPI v1](changes/add-administration-cli/contracts/admin-openapi-v1.json), [bundle schema](changes/add-administration-cli/contracts/deployment-bundle-v1.schema.json), [plan schema](changes/add-administration-cli/contracts/deployment-plan-v1.schema.json), and [output schema](changes/add-administration-cli/contracts/cli-output-v1.schema.json) | `add-administration-cli`: exact commands/configuration/digests/idempotency/output/exit codes, 20 administration operations, seven deployment resource kinds, and content/tenant-bound plan state. |
| [Synthetic enterprise v1](changes/add-end-to-end-validation/contracts/synthetic-enterprise-v1.md) and [manifest schema](changes/add-end-to-end-validation/contracts/synthetic-enterprise-v1.schema.json) | `add-end-to-end-validation`: external artifact layout, scale identities, expected answers, service/account fixtures, results, and benchmark samples. |

Contracts are read together with their owning requirements and designs. An implementation must not weaken an exact contract to make a check pass; changes follow the interface-change protocol below.

### Interface change protocol

If implementation reveals a missing field or incompatible assumption:

1. Stop the affected dependent task and record the exact contract mismatch.
2. The contract owner evaluates the issue with the integrator; a dependent owner does not patch the owner's spec independently.
3. Keep clarification non-behavioral only when it does not change requirements. Otherwise create a new OpenSpec change with full deltas and review.
4. Update downstream conformance fixtures and rerun every affected consumer before marking the contract task complete.

## 5. Shared-file and conflict rules

- **Mix dependencies/lockfile:** Bootstrap owns the initial file; each change adds only its reviewed pinned dependencies. Integration resolves lockfile conflicts by preserving reviewed versions, not taking latest.
- **Supervision/configuration:** Bootstrap owns the initial OTP shell; PostgreSQL owns repository setup; execution API owns endpoint/queue setup; later changes register their own supervised services through small reviewed additions.
- **HTTP routing:** Execution API owns `/api/v1` and its session/execution routes; administration CLI owns only `/api/v1/admin`; dashboard foundation owns `/t/:tenant_slug` and login/logout; admin/operations own only their nested feature routes.
- **Database migrations:** Each change owns its domain migrations. Apply prerequisite order and allocate migration versions at integration to avoid duplicate timestamps; never rewrite an already applied migration.
- **Capability registry:** Identity owns names and semantics. Later changes may consume existing names; a genuinely new capability requires review in the owning contract rather than an undeclared string. The administration CLI adds no authorization capabilities.
- **DSL registry/codecs:** Bootstrap owns core mechanics; ontology access owns graph values; artifact memory owns artifact values; overlays own assertion values. Use explicit versions and conformance fixtures to prevent ambiguous tags.
- **Audit event taxonomy:** Audit owns the envelope/integrity; producers own domain details using registered event names. Never fork the envelope for convenience.
- **Compose/tool images:** Bootstrap owns core Compose; semantic memory owns its local inference service; KM owns its worker; administration CLI owns its pinned unprivileged CLI image/entry point; E2E owns its isolated test profile. No service grants host Docker control or unnecessary network access.
- **Documentation:** Each owner documents its implemented behavior and actual limitations. Architecture or roadmap changes require separate review; implementation does not silently rewrite the agreed baseline.

## 6. Architecture coverage matrix

| Architecture section | Owning specification changes | Coverage |
| --- | --- | --- |
| 1. Architectural principles | `bootstrap-core-runtime`; `add-ontology-access`; `add-execution-api`; `add-semantic-memory` | Native restricted DSL, model-agnostic server execution, no hosted dependency, controlled scope. |
| 2. Initial functional scope | All changes | Query/traversal/reasoning/memory/overlays/audit/policy/dashboard/scriptable deployment plus explicit non-goals. |
| 3. System context | `add-execution-api`; `add-structured-audit`; `add-postgresql-foundation`; `add-ontology-snapshots`; `add-km-reasoning`; `add-semantic-memory`; dashboard changes; `add-administration-cli` | Orchestrator/administration API, dashboard/CLI, PostgreSQL/files, KM, memory/provider boundaries, and test-only Konclude. |
| 4. DSL and execution model | `bootstrap-core-runtime`; `add-ontology-access`; `add-artifact-memory`; `add-assertion-overlays`; `add-km-reasoning` | Definition/execution separation, bounded control flow, registered operations, validation, server-side values. |
| 5. Ontology representation and snapshots | `add-ontology-snapshots`; `add-execution-api`; `add-ontology-access` | RDF import/export, canonical immutable files, PostgreSQL indexes, defaults and exact pinning. |
| 6. Reasoning architecture | `add-km-reasoning`; `add-assertion-overlays`; `add-ontology-access`; `add-artifact-memory`; `add-end-to-end-validation` | KM, conservative DL-safe rules, one immutable invocation, explicit outcomes, derived graphs, Konclude differential validation. |
| 7. Identity, roles, and authorization | `add-tenant-identity-access`; `add-structured-audit`; `add-execution-api`; dashboard changes; `add-administration-cli` | Delegated authority, custom roles/tokens, coarse deny-over-allow/default-deny and matched-rule evidence at browser, orchestrator, and CLI entry points. |
| 8. Memory architecture | `add-artifact-memory`; `add-assertion-overlays`; `add-semantic-memory` | Durable values, private assertions, provenance/trust, lifecycle, exact/metadata/text/semantic retrieval. |
| 9. Embedding architecture | `add-semantic-memory`; `add-operations-dashboard` | Offline local default, OpenRouter/generic adapters, set-once tenant identity, credential rotation, no mixed spaces. |
| 10. Orchestrator API and lifecycle | `add-execution-api`; `add-operations-dashboard` | Versioned HTTP/JSON, sessions, idempotency, asynchronous states, polling, cancellation, shaped results. |
| 11. Audit and provenance | `add-structured-audit`; all producers; `add-operations-dashboard`; `add-administration-cli` | Versioned evidence, exact context/lineage/resources, independent access/export, separate derived interpretations, and audited CLI administration. |
| 12. Limits, cancellation, and isolation | `bootstrap-core-runtime`; `add-postgresql-foundation`; `add-execution-api`; `add-km-reasoning`; `add-semantic-memory`; `add-administration-cli`; `add-end-to-end-validation` | System ceilings, tenant queues, DB/provider/KM cancellation, upload/request bounds, RLS, process isolation, no partial execution commits, and honest partial deployments. |
| 13. Persistence and local infrastructure | `bootstrap-core-runtime`; `add-postgresql-foundation`; `add-ontology-snapshots`; `add-semantic-memory`; `add-km-reasoning`; `add-administration-cli` | Docker-only Elixir/PostgreSQL/files/KM/local-provider infrastructure and pinned unprivileged CLI packaging. |
| 14. Dashboard scope | `add-dashboard-foundation`; `add-admin-dashboard`; `add-operations-dashboard` | Identity/policy/snapshot/definition/provider/execution/artifact/audit screens and excluded visual features. |
| 15. Performance and validation targets | `add-ontology-snapshots`; `add-ontology-access`; `add-artifact-memory`; `add-km-reasoning`; `add-semantic-memory`; `add-end-to-end-validation` | Separate synthetic enterprise, 1M baseline/5M stress, measured latency/resource/cancellation behavior. |
| 16. Testing strategy | Every change plus `add-end-to-end-validation` | Unit/integration/security/lifecycle/conformance/differential/browser/CLI/resume/partial-deployment/derived-graph/semantic-cursor/operations/E2E evidence. |
| 17. Deferred implementation details | Owning change designs/tasks and this plan | Concrete grammar, schemas/routes, versions, limits, index/storage algorithms, UI details, and deployment packaging without scope expansion. |
| 18. Administration CLI and scriptable deployment | `add-administration-cli`; `add-end-to-end-validation` | Container CLI, administration OpenAPI, seven bundle resource kinds, expiring exact-content validation tickets, stable output/exit codes, idempotent resume, partial reporting, and default-last release journeys. |
| 20. Initial deployment and operational evidence | `add-postgresql-foundation`; `add-execution-api`; `add-artifact-memory`; `add-structured-audit`; `add-semantic-memory`; `add-km-reasoning`; `add-operations-dashboard`; `add-end-to-end-validation` | Single-node maintenance-window operation, health/metrics/logs, coordinated database/blob backup and tested restore, restart/fencing, retention/archive status, and KM-pin revalidation. |
| 21. Final decision ratification | All changes; direct evidence owned by `add-ontology-snapshots`, `add-km-reasoning`, `add-semantic-memory`, and `add-end-to-end-validation` | Four ratified tradeoffs remain normative; exactly two benchmark-gated implementation choices remain. Other measured behavior follows settled policies, and no specification reopens architectural selection. |

## 7. Completion and handoff gates

A change is ready for its dependents only when:

- Its owning tasks are actually implemented and honestly checked.
- All capability requirements and scenarios have implementation evidence and applicable tests.
- Its containerized formatting, compilation, unit, integration, security, and failure-path checks pass.
- Its public/service schemas and examples match actual behavior.
- Its strict OpenSpec validation passes and any required archive/baseline workflow is completed according to the project process.
- Early dependency-acceptance spikes required by its contracts have actual recorded pass/fail/not-run outcomes before dependent implementation.
- Derived-graph equivalence/readiness/GC, semantic-cursor member non-disclosure with only the accepted aggregate stale/not-stale signal, ready-base-snapshot retention, operations, backup/restore, real restart, and revocation-heartbeat evidence is supplied by the owning changes where applicable.
- Its limitations, numeric settings, dependency versions, and unrun optional checks are documented accurately.

The initial public release additionally requires the wave-10 offline end-to-end suite, KM/W3C/Konclude acceptance evidence, critical dashboard flows, administration CLI deployment/resume/partial-recovery journeys, security/cancellation/restart checks, and the documented 1-million-triple baseline. The 5-million-triple stress run must report actual behavior, including failures. Neither the architecture nor these specifications themselves constitute a release, a benchmark result, production hardening, or a regulatory-compliance claim.
