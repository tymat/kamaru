# Kamaru Architecture

**Status:** Ratified and frozen initial architecture baseline; owner decision recorded 2026-12-21

**Last updated:** 2026-12-21

This document records the architectural decisions reached during the initial Kamaru brainstorm. It is not an OpenSpec implementation specification. Behavioral changes to this baseline must go through the project's OpenSpec workflow.

Kamaru is pre-implementation. This document describes intended behavior, not completed functionality.

## 1. Architectural principles

### 1.1 Server-side Code Mode

Kamaru executes compact, model-generated programs on the server. Its token efficiency comes from keeping tool calls, control flow, intermediate results, filtering, and aggregation outside the model context—not from using JavaScript.

The model receives a shaped final result and references to server-side artifacts rather than every intermediate value.

### 1.2 A purpose-built ontology DSL

The model-facing language is a restricted, ontology-aware DSL. It is not JavaScript, Lua, unrestricted Elixir, raw WASM, or another general-purpose language.

The DSL and its orchestration interface are open and documented so self-hosted users can build or train their own orchestrators.

### 1.3 Native Elixir coordination

The DSL parser, validator, interpreter, and execution coordinator are implemented natively in Elixir and run on the BEAM. Kamaru uses BEAM processes for concurrency, supervision, cancellation, and scalability, while recognizing that storage and reasoning can become bottlenecks before the BEAM does.

V8, JavaScript, and embedded Lua are excluded.

### 1.4 The model proposes; the runtime decides

An orchestrator can generate plans and invoke permitted operations, but it has no intrinsic authority to override Kamaru's parser, validator, policies, capabilities, or resource limits.

Fine-tuning or locally hosting the orchestrator improves DSL reliability and user control; it does not make model output inherently trustworthy.

### 1.5 Complete FOSS operation

The FOSS runtime is model-agnostic and does not require a hosted Kamaru service. Users can supply their own models, orchestration, and embedding providers. Semantic memory retrieval must work offline with local embedding models; external providers are optional.

### 1.6 Controlled initial scope

The initial release favors a small number of explicit, demonstrable capabilities over general-purpose extensibility. New features must not be introduced incidentally during implementation.

## 2. Initial functional scope

Kamaru initially supports:

- Ontology query and access-controlled retrieval
- Graph traversal
- Class inheritance and relationship inference
- Administrator-published, DL-safe custom rules
- OWL 2 description-logic reasoning
- Durable cross-turn artifact memory
- Natural-language semantic memory retrieval
- Session-private model assertion overlays
- Structured, machine-readable audit evidence
- Whole-ontology authorization and delegated authority
- Administrative and operational dashboard functionality
- Scriptable administration CLI for validated, versioned deployment bundles

The base ontology is read-only during DSL execution. Model-generated assertions are allowed only in explicit session-private overlays; they never silently become trusted ontology facts.

### Initial non-goals

- Base ontology or instance mutation through execution-time DSL programs
- General-purpose programming in the DSL
- `while`, recursion, or model-defined functions
- Shared assertion overlays across users or sessions
- Entity-, relationship-, triple-, or property-level authorization
- Autonomous orchestrator service identities with independent authority
- Ordered or prioritized firewall-style access rules
- External triplestores as the ontology source of truth
- An embedded JVM or production Konclude deployment
- Built-in human-readable reasoning explanations
- Embedding-model migration and reindexing
- Visual ontology editing, graph exploration, or a visual DSL builder
- Streaming execution events
- S3-compatible snapshot storage

These are deferred capabilities, not rejected permanently.

## 3. System context

```mermaid
flowchart TD
    Users["Users, ontology administrators, and operators"]
    Operators["Operators and CI"]
    Dashboard["Kamaru dashboard"]
    CLI["Containerized Kamaru CLI"]
    Management["Account, role, token, policy,<br/>snapshot, and definition management"]
    AdminAPI["Versioned administration<br/>HTTP/JSON and deployments"]
    Orchestrator["Model orchestrator"]
    API["Kamaru API and execution lifecycle"]
    Validation["Authentication → authorization →<br/>DSL parse/static validation"]
    Runtime["Native Elixir interpreter and<br/>execution coordinator on the BEAM"]
    PostgreSQL["PostgreSQL metadata, graph indexes,<br/>policies, rules, sessions,<br/>audit, and vectors"]
    RDF["Local immutable<br/>RDF snapshot files"]
    KM["KM external<br/>reasoner subprocess"]
    Memory["Durable memory<br/>and semantic artifacts"]
    Embedding["Embedding provider:<br/>local container or external provider<br/>per tenant"]
    LocalEmbedding["Unprivileged local container<br/>with private interface and<br/>offline model artifacts"]
    Audit["Audit records"]
    Konclude["Konclude (C++/Qt)<br/>differential-testing environment only"]

    Users --> Dashboard
    Operators --> CLI
    Dashboard --> Management
    CLI --> AdminAPI
    Management --> API
    AdminAPI --> API
    Orchestrator -->|"Versioned HTTP/JSON"| API
    API --> Audit
    API --> Validation
    Validation --> Runtime
    Runtime --> PostgreSQL
    Runtime --> RDF
    Runtime --> KM
    Runtime --> Memory
    Runtime --> Embedding
    Embedding -.->|Local deployment| LocalEmbedding
    KM -.->|Test-only differential comparison| Konclude
```

The orchestrator-facing API, administration API/CLI, and administrative dashboard share the same authorization and policy-enforcement boundaries. The CLI has no direct database, BEAM, LiveView, or host-runtime side channel.

## 4. DSL and execution model

### 4.1 Two trusted usage contexts

The DSL supports two distinct contexts:

- **Definition-time programs:** Authorized ontology administrators publish and version access patterns and custom reasoning rules.
- **Execution-time programs:** Model orchestrators submit plans under delegated user authority.

The syntax may be shared, but publication and execution capabilities are separate. An orchestrator cannot modify shared access patterns or rules.

### 4.2 Language capabilities

Initial execution-time programs support:

- Named intermediate values
- Explicit whitelisted ontology and memory operations
- Conditional branching with `if`
- Bounded iteration with `foreach`
- Mandatory semicolon terminators for top-level `let` and `return`; newlines are ordinary expression whitespace
- Query, traversal, reasoning, filtering, aggregation, shaping, and return operations
- References to durable artifacts from earlier turns

Initial programs do not support `while`, recursion, arbitrary function definitions, dynamic code evaluation, ambient filesystem access, ambient network access, or unrestricted host calls.

### 4.3 Validation and execution

Untrusted DSL source is parsed into a Kamaru-controlled AST. Kamaru performs static validation before execution and capability checks during execution. Source-byte/token limits and a parser nesting/recursion counter cover every AST construct, not only brackets; validation independently checks complete-AST depth. Signed integer parsing handles the minimum signed 64-bit value without overflow or whitespace-sensitive grammar.

The interpreter must never use `Code.eval_string`, equivalent dynamic Elixir evaluation, or unsafe deserialization to execute model or user input. BEAM supervision provides failure isolation, not a complete security boundary.

### 4.4 Intermediate state

Execution-local bindings live on the server. Large intermediate results need not enter the model context. Durable values are represented by opaque references that can be used by later authorized programs in the same session. Durable means restart-surviving, not cross-session visibility. Result-row and response-byte ceilings apply during value construction and final serialization, before side-effect activation, with one stable `result_too_large` outcome. Result rows use one recursive materialized-value accounting rule: roots, list elements, and map member values contribute exactly once, existing references do not recount their targets, and response bytes are checked independently.

## 5. Ontology representation and snapshots

### 5.1 External and internal representations

Kamaru accepts RDF-compatible ontology input and supports RDF-compatible export. Internally, it uses a Kamaru-controlled representation optimized for DSL execution, indexing, provenance, authorization, and memory.

The DSL exposes ontology and graph concepts rather than requiring users or models to manipulate raw triples. Its result contracts distinguish IRI values, literals, named entity references, and scoped blank-node references. Instances, neighbors, and traversal paths can contain blank nodes; traversal completeness covers every selected path through the requested depth, with path/visited truncation reported separately and distinct visited nodes counted including the start.

### 5.2 Kamaru-managed source of truth

Kamaru owns imported ontology snapshots and their lifecycle. An external triplestore is not required.

Initial storage consists of:

- Canonical immutable RDF payloads on local filesystem storage
- PostgreSQL snapshot metadata and Kamaru-managed graph indexes stored in PostgreSQL
- A storage abstraction that can support an S3-compatible backend later

### 5.3 Immutable versions

Every imported update creates a new immutable snapshot rather than modifying an existing snapshot. Each import receives a distinct server-generated snapshot UUID; its canonical content digest is a separate immutable integrity/equivalence value. Identical content does not implicitly deduplicate an import.

Existing sessions remain pinned to their original snapshot. New sessions explicitly select a snapshot or use the deployment's selected default.

Reasoning results, memory artifacts, and audit records reference exact snapshot identities so results remain reproducible. Version 1 retains every ready base-snapshot record, payload reference, and graph index. Cleanup is limited to staging and confirmed crash orphans; separately owned derived/memory lifecycles do not trigger ready base-snapshot retirement.

## 6. Reasoning architecture

### 6.1 Supported reasoning

The initial reasoning scope includes:

- Class and property inheritance
- Transitive, inverse, and other supported relationship inference
- Administrator-published custom rules
- OWL 2 description-logic reasoning

Custom DSL rules use the exact accepted KM profile. Every variable has an explicit `named(?variable)` O-guard, occurs in a positive body fact, ranges only over named individuals, and every head variable is body-bound. Variables cannot denote literals or predicates. Ground data-property facts use only pinned constant RDF literal/datatype/language forms; built-ins, arithmetic, negation, disjunction, existentials, and source blank nodes are excluded. KM must compile every accepted atom without omission or approximation.

Publication validates each isolated rule, including self-recursion. Construction of an exact reasoning context separately validates the selected rule set for cross-rule recursion, explicit-plus-derived body matching, and interaction with selected semantics; unsupported combinations fail before KM invocation without dropping, reordering, or approximating rules. Accepted recursive sets use KM-native same-invocation finite fixpoint, not a Kamaru fixpoint loop. Exact parser/rule/checker pins and W3C, certificate, round-trip, concurrency, sandboxing, distribution/license, and 1M/5M behavior are acceptance evidence, not claims made by this document.

### 6.2 External reasoner

Kobayashi-MaRust (KM) is the initial production reasoner. It runs as an external native binary behind a narrow Kamaru adapter. No JVM is required.

KM adoption is conditional on passing Kamaru's own conformance, integration, and synthetic-enterprise tests.

### 6.3 Single-invocation composition

Kamaru does not recursively feed results between separate native and description-logic reasoning engines.

Each reasoning execution constructs one immutable context:

```mermaid
flowchart LR
    Snapshot["Ontology snapshot"]
    Overlays["Selected assertion overlays"]
    Rules["Versioned DL-safe rules"]
    Semantics["Enabled inference semantics"]
    Configuration["Reasoner and execution configuration"]
    Context["Immutable reasoning context"]
    Invocation["One KM reasoner invocation"]

    Snapshot --> Context
    Overlays --> Context
    Rules --> Context
    Semantics --> Context
    Configuration --> Context
    Context --> Invocation
```

Kamaru submits that context to one reasoner invocation. Each successful DSL `reason` call has a domain outcome of `complete`, `incomplete`, or `inconsistent`; incomplete results are never presented as complete or exposed as graph sources. Adapter-detected hard output-byte/triple overflow is `reasoner_output_limit` and fails the execution; only declared, validated non-exhaustive output within retention ceilings can be a successful incomplete descriptor. Other operational failures make the enclosing execution fail, cancel, or time out. They are not additional descriptor outcomes.

The `add-km-reasoning` change owns the complete derived path: validated finite KM-output-to-RDF conversion, separate service-produced raw/checker evidence, normalized inferred deltas or a benchmark-selected merged representation, graph indexes/readiness, logical deduplication/order/cursors/traversal, retention, invalidation, and bounded derived-graph garbage collection. Authorized operators can export retained evidence through the artifact service with digest/size verification; ordinary DSL loading returns only a bounded evidence descriptor and cannot select a storage target. Base reads are explicit-only. Inference-bearing queries and traversals explicitly select an active, ready, `complete` reasoning graph; incomplete/inconsistent output remains inspectable evidence and is not a graph source.

Fresh reasoning is the default. Optional reuse requires an exact complete semantic cache key, current authorization, and new session-local result/graph artifacts; invocation IDs/timestamps are lineage rather than semantic identity. Retained/incremental KM sessions are separately benchmarked and equivalence-tested against fresh reasoning.

### 6.4 Differential validation

Konclude is the non-JVM, C++/Qt differential-testing reference for supported description-logic behavior. It is a test-only dependency, is not part of the production runtime, and cannot validate Kamaru custom rules by itself. Expected-answer fixtures, KM certificate checks where their actual coverage applies, and a bounded independent custom-rule oracle cover that gap. OxidOWL is optional investigative test-only tooling and never sufficient acceptance evidence by itself.

Reasoner validation includes:

- W3C conformance cases
- KM certificate checks where applicable
- Normalized KM/Konclude result comparisons
- Minimized regression ontologies for disagreements and defects
- Expected-answer tests from the synthetic enterprise

A disagreement requires investigation; neither reasoner is automatically assumed correct.

## 7. Identity, roles, and authorization

### 7.1 Delegated authority

The initial orchestrator acts with authority delegated from the current user account. It does not have an independent service identity or model-specific override. The initial delegation record is **account → token/web session → execution**, including any narrowing scope; there is no autonomous intermediate identity.

Effective authority is bounded by the account, currently eligible unchanged assigned role version, exact originating token/web-session credential and scope, current ontology policy, and active session context. An orchestrator can receive broader capabilities than a subordinate worker only when those capabilities are explicitly granted within that boundary. One current-eligibility predicate is checked at lease acquisition, bounded heartbeat, and fenced terminal commit; role reassignment, credential/web-session loss, scope/source-policy narrowing, or account/tenant/session disablement safely cancels continuation without rewriting original authorization evidence.

### 7.2 Accounts, roles, and tokens

The dashboard manages accounts, user-defined roles, and API tokens. A usable baseline set of role templates is provided, but roles are not limited to a fixed built-in set.

Each API token belongs to a specific account and carries an explicit role or narrower scope. Tokens can expire and be revoked. High-entropy API-token and web-session secrets use versioned keyed HMAC-SHA-256 verifiers with rotating deployment-managed keys and constant-time comparison; Argon2id remains the human-password KDF. Audit records identify the account, role, and credential reference without storing the secret. Assignments reference immutable role versions, but disabling the assigned role/version makes it ineligible for new requests and current execution-eligibility checks.

Publishing access patterns and reasoning rules is a separate administrative capability from executing programs. Role creation/assignment and token creation are non-escalating: grants fit the actor's current delegable boundary, token scope also fits the target account's eligible role, and cross-account token creation additionally requires `accounts.manage`. `policies.manage` is explicitly root-equivalent for tenant ontology-grant administration, not a narrow read-only policy role.

### 7.3 Whole-ontology rules

Initial authorization granularity is the whole ontology. The accepted trade-off is coarse exposure: an ontology grant can expose anything derived from that ontology under the same scope.

Policy evaluation is deterministic and independent of rule order:

1. Any matching explicit deny produces denial.
2. Otherwise, any matching explicit allow produces access.
3. Otherwise, default denial applies.

There are no first-match rules or priority values initially. Creating a new ontology, including its initial RDF import, requires `ontologies.import` but cannot require a policy for a resource that does not yet exist. This creation exception creates no implicit allow and grants no read, publication, default-selection, or subsequent import authority.

Sessions and executions have one immutable owning account. Submission is owning-account-only. Cross-account operational read, cancellation, artifact, evidence-export, and session actions require `accounts.manage` in addition to the domain capability and every source policy. Close requires `executions.cancel`; delete additionally requires `memory.delete`. Lease acquisition, bounded worker heartbeats, and fenced terminal commits recheck the complete current-eligibility predicate while preserving the original authorization snapshot as unchanged evidence.

Query, traversal, reasoning, memory, audit, and definition-publication permissions are separate capabilities. Named access patterns can constrain permitted behavior but cannot expand the principal's ontology grant.

All entry points apply the same policy model, and audit records include the matched rules and policy version.

## 8. Memory architecture

### 8.1 Memory scopes

Kamaru distinguishes:

- **Execution memory:** Intermediate bindings within one DSL execution
- **Durable artifact memory:** Serializable results retained across later turns in the same session and server restarts, never across sessions in version 1
- **Session assertion overlays:** Session-private, single-writer, versioned assertions that can participate in later reasoning

Persistent shared assertion overlays and arbitrary serialization of running BEAM processes are outside the initial scope.

### 8.2 Serializable artifacts

Durable artifacts include result sets, subgraphs, reasoning outputs, evidence references, and computed values. They use an explicit, versioned value format rather than arbitrary Elixir-term serialization.

Each artifact has an opaque identifier and appropriate metadata:

- Tenant, owner, and session scope
- Artifact type and schema version
- Payload location and size
- Ontology snapshot and reasoning-context references
- Provenance and input lineage
- Authorization and trust labels
- Creation and expiration information

Derived artifacts retain dependency links, including immutable server-assigned definition/rule UUIDs and exact overlay versions whose canonical records have specified SHA-256 coverage. Changes or retractions can therefore mark dependent conclusions stale or invalidate them. Trust is artifact-level and assigned at publication: direct base data is `base`, base-only derivation is `derived`, model-only ancestry is `model_asserted`, and mixed ancestry is `mixed`. Direct untrusted stores are conservatively `model_asserted`; exact lineage remains available. Ordinary `store` accepts computed values/result sets, not caller-selected managed evidence targets.

### 8.3 Assertion trust and poisoning controls

Model assertions begin as untrusted claims in session-private overlays. They do not modify the base ontology or shared trusted memory.

The runtime—not the model—assigns provenance, ownership, source, and trust metadata. Assertions require structural and schema validation at write time; logical consistency is reported by reasoning, which must explicitly select the overlays it uses.

Retrieved text remains data, never executable instructions. Derived conclusions inherit the provenance, trust, and access restrictions of their inputs. Retraction and expiration propagate to dependent artifacts.

### 8.4 Lifecycle and concurrency

Definition-owned lifecycle policy is not part of version 1. Runtime policy, bounded execution options, and explicit administrative lifecycle controls govern ownership, visibility, expiration, versioning, and conflicts. The runtime enforces authorization, atomicity, isolation, version checks, expiration, and cleanup; a program cannot extend its own privileges or lifecycle limits.

Initial assertion overlays are session-private and single-writer with versioned snapshots and non-extending effective expiry. Mutating executions serialize per session while compatible read-only work may overlap. Attempt-local provisional artifacts/overlay versions are visible only to later operations in the same attempt. Bounded staging reservations are acquired before provisional bytes are written and count toward attempt/session/tenant/overall ceilings. Every read, reasoning selection, and fenced terminal commit evaluates expiration directly rather than relying on an asynchronous projection. One fenced terminal transaction rechecks current eligibility, quotas, expected versions, expiration, and dependencies before committing anything; stale attempts commit nothing and bounded orphan cleanup removes abandoned staging.

### 8.5 Retrieval

Initial memory retrieval supports:

- Exact opaque-reference retrieval
- Metadata filters
- Text search where applicable
- Natural-language semantic retrieval

Metadata `find` uses artifact-UUID-ascending keyset pages with cursors bound to tenant/account/session, normalized filters, limit, and schema versions. Semantic retrieval discovers candidate artifacts; it does not grant access or establish truth. Initial retrieval uses exact cosine search over already-authorized active artifacts in the same session. Search and subsequent retrieval recheck current tenant, account/session, direct expiration/lifecycle, capability, and every source-ontology policy; restricted member snippets, scores, ranks, and metadata must not leak through search results. Historical audit references do not pin active derived/memory payload availability; reproducibility after their retention requires the corresponding verified archive.

## 9. Embedding architecture

Embedding providers and models are configurable per tenant through the dashboard.

Supported integration styles include:

- A local provider for fully offline FOSS deployments
- OpenRouter for users who choose it
- Additional providers through a generic adapter interface

A documented local default will be selected during implementation and benchmarking. `BAAI/bge-small-en-v1.5` with 384 dimensions is a benchmark candidate, not a settled default. Local inference runs in a separate unprivileged container with a private interface, bounded resources, and offline pinned model/tokenizer artifacts.

Each vector index is pinned to one frozen embedding identity covering provider, exact model/revision, tokenizer/preprocessing, per-kind text/chunk projections, dimensions, vector type, normalization, distance metric, and index schema version. Ingestion and queries use the same configuration. Kamaru must not silently mix embedding spaces, quantize vectors, or fall back to another model. Deterministic bounded chunks select the best chunk by descending unrounded similarity, ascending chunk index, then text digest, followed by artifact deduplication and explicit ready/pending/degraded states. Inclusive `min_score` compares the exact parsed cutoff against unrounded similarity before six-place display rounding.

Exact search is initially authoritative and uses `vector` storage within the pinned pgvector release's actual supported dimensions. The 2,000-`vector`/4,000-`halfvec` figures are optional ANN/product acceptance ceilings, not exact-search storage limits; `halfvec` is a distinct explicitly selected identity requiring precision/recall evidence, never automatic quantization. Optional ANN requires identical authorization and recall evidence. A first semantic page materializes a bounded expiring candidate set with original ranks/scores. Later inserts are excluded and every page is reauthorized. Stale/ineligible continuations return generic `semantic_cursor_stale` without member, reason, count, rank-gap, snippet, score, or metadata disclosure; they intentionally expose one accepted aggregate stale/not-stale bit rather than claiming absolute non-disclosure. Candidate-ceiling truncation is not complete.

For the initial release, the provider and model are set once per tenant. Credentials may be rotated without changing the model. Changing the provider or model requires migration and reindexing support, which is deferred. External activation requires separate corpus-and-query egress confirmation and controlled network policy. With an existing corpus it additionally requires `embedding.configure`, `memory.read`, and every current source authorization; an empty-corpus known-input probe needs no corpus access. Activation is tenant-policy consent for later eligible indexing, not payload-reading authority; callers still require memory/source authority and revoked sources become ineligible. OpenRouter disables fallback, enforces an approved `provider.only` routing allowlist, and validates returned model identity/dimensions on every response; it does not require a returned provider-identity field absent from the documented embeddings response. Provider retirement disables semantic operations only, while exact/metadata/text retrieval continues.

## 10. Orchestrator API and execution lifecycle

The orchestrator interface is a versioned HTTP/JSON API.

### 10.1 Sessions

A session is created idempotently or resumed explicitly and is bound to an ontology snapshot. Executions reference the session and explicit input or memory references. Close/delete uses central ownership, current source policy, and an expected lifecycle version. Close requires `executions.cancel`; delete additionally requires `memory.delete`; cross-account use additionally requires `accounts.manage`. Close prevents/cancels work; delete also tombstones the session and schedules cascading cleanup of artifacts, overlays, vectors, staged files, and queued work without rewriting audit history. Exact last-action replay is a no-op; closed-to-delete at current version advances once, deleted-to-close at current version is a no-op, and every other stale version conflicts. Optional administrator-configured TTL/idle expiry invokes the same lifecycle service, and tombstones remain inspectable without deleted payloads. Quota pressure does not trigger surprise eviction.

### 10.2 Submission and validation

The orchestrator submits DSL source with an idempotency key scoped to tenant, account, session, and key. Retrying the same submission must not accidentally execute the program twice, including under a different token. Within that immutable session scope, only changed source or canonical requested limits conflict; equal keys in other sessions are independent.

Kamaru authenticates, authorizes, parses, and statically validates the request. Invalid requests are rejected with structured errors and an audit reference. Accepted requests return an execution identifier.

### 10.3 Lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    queued --> cancelled : cancellation before run
    running --> succeeded
    running --> failed
    running --> cancelled
    running --> timed_out
    running --> queued : expired attempt with new fencing generation/attempt
```

The orchestrator polls execution status and can request cancellation. Crash recovery explicitly persists `running -> queued` with a new fencing generation and unique attempt/staging identity before normal leasing. Submission/cancellation responses expose only mutation-safe state, while execution GET separately requires `executions.read` and conditionally requires terminal result/error/resource fields. Streaming execution events are deferred.

Successful completion returns a shaped result plus artifact and audit references. Intermediate data remains in server-side memory unless explicitly included in the result.

## 11. Audit and provenance

Audit evidence is structured, versioned, and machine-readable. Built-in human-readable reasoning explanations are not required initially; authorized LLM investigation can interpret the structured records later.

Audit records preserve applicable information about:

- Tenant, account, role, token reference, and delegated-authority chain
- DSL program and execution references
- Authorization decisions, including denials and matched policy versions
- Ontology snapshot, overlays, custom rules, and inference semantics
- Reasoner identity, version, configuration, and outcome
- Inputs, outputs, artifact references, and derivation lineage
- External calls, timestamps, errors, cancellation, and resource consumption

Audit access is separately authorized because records can reveal sensitive activity. Canonical audit JSON uses RFC 8785 JCS over an exact versioned envelope with safe-integer-only JSON numbers. Event digests exclude the entire integrity member; chain digests concatenate raw 32-byte previous/event digests, with 32 zero genesis bytes. A short serialized per-tenant chain-head transaction preserves one previous-digest chain; workers do not cache sequence ranges. Read-heavy activity uses bounded summaries. Exact archive-byte digests and HMAC-SHA-256-protected checkpoints with deployment-managed key IDs support verified retention; filtered export selection is separate from a contiguous verification range, and filtered NDJSON alone is not a chain proof. Capacity alerts and retention policy are operational requirements; retention never silently deletes evidence to admit work, and a checkpoint is not represented as an external anchor.

Accounts use opaque random UUIDs. Account erasure deletes or restricts separate mutable identity mappings under policy and never rewrites historical event bytes. The FOSS runtime emits immutable structured evidence and does not create LLM interpretations initially. A future optional commercial interpretation would be a separate derived artifact with its own authorization and provenance, never a modification of original evidence.

This architecture supports auditability and compliance work; it does not by itself claim regulatory compliance.

## 12. Resource limits, cancellation, and isolation

### 12.1 Resource limits

Kamaru enforces configurable ceilings for:

- Execution wall-clock time and evaluation steps
- `foreach` iterations and traversal depth
- Result rows and response bytes
- Committed artifact storage and bounded attempt/session/tenant/overall provisional staging reservations
- Queued and concurrent executions per tenant
- KM subprocess CPU, memory, and runtime
- API request and embedding-provider rates

System policy sets maximum ceilings. An orchestrator may request lower limits but cannot raise them. Queue admission uses deterministic deficit round-robin over tenant UUID with per-tenant FIFO and bounded deficits. Execution wall time starts at actual run start; optional queue expiry is measured separately from acceptance. Numeric defaults are established through benchmarking rather than guessed in this document.

### 12.2 Cancellation

Cancellation applies across the execution stack:

- Cooperative checks between DSL operations and loop iterations
- Cancellation of associated PostgreSQL work
- Termination of the KM subprocess and its process group
- Abortion of active provider requests
- Audit recording of cancellation and resource usage

Partial memory mutations must not become visible as committed results.

### 12.3 Tenant isolation

Every account, token, web session, orchestration session, snapshot, artifact, policy, and audit record carries a mandatory tenant identity. This does not imply that these records share one lifetime or delegation scope; the explicit account → token/web session → execution relationship and owning-session boundaries apply.

Isolation combines:

- Tenant-scoped application data access
- Forced PostgreSQL row-level security for tenant domain tables as defense in depth, plus narrowly granted separate non-RLS scheduler tables/roles whose rows retain validated tenant references
- Enumerated logical role/callable boundaries for acceptance, cancellation, lease/recovery, fenced commit, and audit append; ordinary tenant runtime roles receive no general scheduler or audit-writer access
- Logically separated tenant embedding indexes
- Tenant-bound API tokens and sessions
- Restricted, unprivileged KM subprocesses with access only to assigned input and output paths
- A separate unprivileged local embedding container with private networking and no application Docker-socket access

Single-tenant FOSS deployments and multi-tenant deployments use the same enforcement path.

## 13. Persistence and local infrastructure

The initial runtime is a **single-node deployment** with maintenance windows; it does not promise HA, distributed coordination, rolling multi-node upgrades, or zero-downtime upgrades. It uses:

- Elixir and the BEAM for API, coordination, DSL execution, and dashboard backend functionality
- PostgreSQL for metadata, graph indexes, policies, sessions, artifacts, audit data, and vector indexes
- Local filesystem storage for immutable canonical RDF snapshot payloads
- KM as an external native reasoning binary
- A separate local embedding inference container or a configured external embedding provider

Konclude belongs only to test infrastructure.

### Containerized development

All development, builds, services, and tests run inside Docker containers, isolated from the contributor's workstation. Project toolchains and dependencies must not be installed directly on the host machine.

Container images will provide the pinned Elixir/Erlang toolchain, PostgreSQL, KM, test-only C++/Qt Konclude, local inference, and other project dependencies. Pinned source builds, SBOM/notices, corresponding-source/build materials, and redistribution review are required for external native dependencies; process separation alone is not a license-compliance conclusion. The host requires only the container runtime and ordinary development tools such as an editor and version-control client.

Dockerfiles, container orchestration, source-mounting behavior, and development commands will be defined with the executable scaffold. Running host-level Elixir, PostgreSQL, reasoner, or language-package installations is not the supported development path.

Toolchain versions, database schemas, concrete index layouts, and deployment manifests are implementation-specification concerns.

## 14. Dashboard scope

The initial dashboard is administrative and operational. It includes:

- Tenant and account management, including non-escalating role assignment and invocable non-rewriting account erasure
- User-defined roles with baseline templates
- API-token creation, scoping, expiration, and revocation
- Whole-ontology explicit allow and deny policies
- RDF snapshot import, validation status, version listing, and default selection for new sessions
- Publication and versioning of DSL access patterns and DL-safe rules
- One-time embedding provider and model configuration with explicit external corpus/query egress confirmation, plus credential rotation
- Execution status, error inspection, and cancellation
- Session close/delete, TTL/idle-expiry status, tombstones, cascading cleanup, and artifact metadata/deletion
- Structured audit-record inspection/export and read-only chain/archive/checkpoint/retention/capacity status

It does not initially include visual ontology editing, graph exploration, a visual DSL builder, embedding migration, or LLM-assisted audit interpretation.

## 15. Performance and validation targets

The provisional sizing target is:

- 1 million RDF triples per ontology snapshot as the baseline
- Stress testing toward 5 million triples

These targets will be validated against a separate synthetic-enterprise project containing synthetic systems and datasets, including representative business systems such as CRM and messaging. That separate project will provide Docker-based end-to-end demonstrations and tests; it is not a Kamaru runtime feature.

Measurements include:

- Interactive query and traversal latency on documented reference hardware
- Snapshot import and indexing time
- Semantic-memory retrieval latency
- Concurrent DSL executions
- Reasoning duration and resource consumption
- Cancellation and limit enforcement

Long-running reasoning is asynchronous and is not assigned ordinary interactive-query latency guarantees. Final performance claims require documented datasets, hardware, configurations, and test methods.

## 16. Testing strategy

Verification is layered:

- Unit tests for DSL parsing, validation, evaluation, serialization, and policy decisions
- PostgreSQL, KM, provider, and execution-lifecycle integration tests
- Authorization tests for allows, denies, default denial, revocation, and cross-tenant access attempts
- Cancellation, timeout, concurrency, resource-limit, and subprocess-cleanup tests
- W3C conformance, KM certificate, expected-answer/custom-rule oracle, and supported KM/Konclude differential reasoning tests
- Base-plus-delta versus merged derived-graph equivalence/performance and fresh/reused/incremental reasoning comparisons
- Semantic cursor insertion/deletion/revocation/expiry/non-disclosure, deterministic chunking/dead-letter, exact-search, dimension, egress, model-substitution, and provider-retirement tests
- Regression fixtures for defects and reasoner disagreements
- Administration API/CLI schema, authorization, idempotency, interruption, resume, validation-ticket expiry, and partial-deployment tests
- Browser/accessibility, session close/delete/cascade, account erasure without audit rewriting, archive/retention/capacity, coordinated backup/restore, health/metrics/log, and upgrade/KM-revalidation evidence
- Host-side real container restart/down tests in CI; application services never receive Docker control
- End-to-end tests against the separate synthetic enterprise

Customer or private production data is not required for the public test suite.

## 17. Implementation details deferred to OpenSpec

No architectural questions remain open. The following are implementation details or evidence-gated choices under the frozen baseline, not invitations to add features:

- Concrete DSL grammar, AST schemas, and error formatting
- PostgreSQL schemas, migrations, indexes, and row-level-security policies
- Exact HTTP routes and JSON schemas
- Numeric resource-limit defaults
- Pinned Elixir, PostgreSQL, KM, Konclude, and provider versions
- Base-plus-delta versus full merged derived-graph representation, deferred to equivalence and performance evidence
- Default local embedding model and its exact pinned artifacts, deferred to benchmark evidence
- Snapshot index construction and bounded staging/crash-orphan cleanup algorithms
- Detailed dashboard presentation and interaction design
- Deployment manifests and release packaging

These details must implement the decisions above rather than silently expand or contradict them.

## 18. Administration CLI and scriptable deployment

Kamaru provides a native Elixir `kamaru` CLI in a pinned, unprivileged container image. It uses a versioned `/api/v1/admin` HTTP/JSON API and ordinary scoped API tokens. The CLI and API reuse the same delegated account authority, whole-ontology policies, domain validation, tenant isolation, immutable versions, and audit evidence as the dashboard. Neither provides direct PostgreSQL, BEAM, LiveView-event, server-filesystem, or Docker-control access.

Version 1 deployment bundles are JSON manifests with exact source-file digests. They support ontologies, RDF snapshots, access patterns, reasoning rules, custom role versions, whole-ontology policies, and default-snapshot selections. They do not deploy arbitrary Elixir or other host code, install runtime extensions, upgrade Kamaru containers, manage accounts/tokens/passwords/embedding credentials, or create autonomous orchestrator identities.

The CLI provides `deploy validate`, `deploy plan`, `deploy apply`, and `deploy status`. Validation uses authoritative server-side DSL, DL-safety/KM, role, and policy checks when their dependencies exist. Successful definition/role/policy validation returns an expiring server ticket bound to exact normalized request/source bytes, validator versions, tenant/ontology, and ticket identity. Publication requires exact unexpired content; changed or expired tickets require fresh validation. DSL failures use `dsl_parse_error`/`dsl_validation_error`, while general role/policy validation retains `validation_failed`. A definition or policy that needs a bundle-created ontology or role is explicitly `deferred_to_apply`; after that dependency is created, apply validates before publication. RDF preflight verifies original bytes, media type, size, and references but is explicitly not full RDF validation; actual ingestion determines ready/failed status.

A plan binds exact content, target server and tenant, resolved existing versions, symbolic bundle-key/action references for resources not yet created, expected mutable versions, and deterministic per-action idempotency keys. Apply resolves symbolic references only from verified creating-action results, rechecks current authority and state, stops at the first unresolved failure, and resumes through server reconciliation rather than trusting local status files. Stable JSON output and exit codes support CI and other automation.

An ordered deployment is not falsely presented as a cross-resource transaction. Already committed immutable versions are not automatically deleted or rolled back after a later failure. Partial results retain exact per-action and audit identities, recovery is forward-only, and every default-snapshot change waits until all non-default actions succeed. Existing sessions remain pinned to their original snapshot. Existing-ontology reads/import status require `ontologies.read` plus applicable policy; only new-ontology creation/initial import has the `ontologies.import` no-preexisting-policy exception. Default changes pass through the central snapshot service with `ontologies.default.manage`, matching policy, and expected version.

The administration CLI's OpenAPI, bundle, plan, and output contracts are owned by `add-administration-cli`. Its deployment and recovery journeys are required end-to-end release evidence.

## 19. Complete initial specification set

The initial release is decomposed into 16 independently owned OpenSpec changes and 33 capabilities. The [implementation plan](../openspec/IMPLEMENTATION_PLAN.md) defines their prerequisite waves, safe parallelization, cross-change contracts, ownership boundaries, and architecture coverage.

The specifications describe planned behavior and unchecked implementation work. Their presence does not indicate that development has begun.

## 20. Initial deployment and operational evidence

Version 1 is operated as one Kamaru node with its PostgreSQL service and local blob storage. Backup coordinates a PostgreSQL-consistent recovery point with a verified manifest of immutable RDF/artifact/export blobs; restore tests must prove matching identities, dependency references, and usable payloads rather than calling independent database/file copies a backup. Every ready base snapshot and its graph indexes remain retained in version 1. Derived/memory retention and garbage collection are separately owned, distinguish active payload pins from historical audit references, and never erase audit evidence merely to admit work; base cleanup addresses staging/crash orphans only.

Health/readiness endpoints, structured redacted logs, and metrics expose database/storage/KM/provider availability, queue depth/fairness, execution and reasoner resources, semantic indexing/dead letters, derived-graph readiness/GC, audit chain/archive/capacity state, and cleanup failures. Health does not bypass authorization or expose sensitive payloads. The operations dashboard presents only authorized, read-only operational status and the explicitly scoped lifecycle controls.

Application and worker restart recovery uses persisted leases, fencing generations, unique attempt/staging identities, and fenced terminal commits. A new KM pin remains inactive until published rules are revalidated against it and required acceptance/regression evidence passes. Container replacement uses an announced maintenance window; no rolling-upgrade claim is implied. Host-side CI performs real Compose restart/down tests, while application containers receive no Docker socket or host-control path.

## 21. Final decision ratification

The project owner ratified the complete initial architecture on 2026-12-21. The decision set is frozen, internally coherent, and has no open architectural questions. Kamaru remains pre-implementation: ratification is not a claim of runtime verification, dependency acceptance, benchmark passage, legal compliance, or production readiness.

### 21.1 Four ratified tradeoffs

1. **KM adoption and contingency.** KM is the only production reasoner. Correctness, security, distribution, and scale evidence can block release but do not leave the selection open. There is no silent substitute or production Konclude/JVM fallback; a maintained fork remains conditional on a demonstrated required defect.
2. **Asynchronous reasoning and scale uncertainty.** Reasoning has no interactive-latency guarantee. The 1-million-triple baseline and 5-million-triple stress target are evidence gates after freezing. Fresh reasoning remains the default; exact reuse and retained/incremental execution require separate equivalence and benchmark evidence.
3. **Ready-snapshot retention.** Version 1 retains every ready base-snapshot record, payload reference, and graph index, accepting storage growth and capacity obligations. Only staging and confirmed crash-orphan cleanup applies to base snapshots; retirement requires a later architecture change.
4. **Aggregate semantic-cursor stale signal.** A generic stale response may reveal one aggregate stale/not-stale bit. It must not reveal member identity, reason, count, rank gap, snippet, score, or metadata; absolute non-disclosure is not claimed.

### 21.2 Two benchmark-gated implementation choices

1. **Derived-graph representation.** Select base-plus-normalized-delta or full merged storage through equivalence and performance evidence. Logical graph contents, deterministic reads/traversal, authorization, readiness, and outcome semantics cannot differ.
2. **Local embedding default.** Select and pin the offline model, revision, tokenizer/preprocessing, runtime artifacts, dimensions, normalization, metric, and checksums through reproducible retrieval, performance, resource, license, and offline evidence. `BAAI/bge-small-en-v1.5`/384 is a candidate only; set-once tenant identity remains fixed.

These are the only deferred implementation choices in the architectural decision set. Other measured behavior, including optional reuse/incremental execution, optional ANN/`halfvec`, and numeric ceilings, follows settled policies and acceptance gates. Any evidence-driven change to the frozen decisions requires the project's OpenSpec architecture-change workflow rather than informal reinterpretation.
