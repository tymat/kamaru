## Context

Kamaru has explicit graph access and private untrusted assertions but no inference. KM is the selected production reasoner, conditional on passing conformance, integration, and synthetic-enterprise tests. Konclude is a differential reference only. No JVM is permitted.

## Goals / Non-Goals

**Goals:**

- Publish a conservative, provably DL-safe custom-rule fragment.
- Construct one deterministic immutable reasoning bundle per invocation.
- Run KM with hard resource boundaries and coordinated cancellation.
- Preserve outcome completeness and derivation provenance in durable artifacts.
- Establish W3C, certificate, differential, and regression validation.

**Non-Goals:**

- Recursive feedback between engines or production Konclude deployment.
- General Datalog, negation-as-failure, recursive DSL programs, or arbitrary native plugins.
- Automatic trust promotion, hidden base-ontology mutation, or built-in human-readable explanations.
- Claiming KM coverage that has not passed the project's tests.

## Decisions

### 1. Publish a deliberately conservative DL-safe rule language

A rule-definition envelope contains tenant, ontology, normalized name, positive immutable version, source, source digest, AST/schema version, description, publisher, and timestamps. Publication requires `definitions.publish`, exact ontology policy, static validation, and an audit event. Execution programs cannot publish or alter rules.

The initial textual rule form is:

```text
rule "organization-membership"
when
  named(?member) and
  named(?org) and
  named(?parent) and
  fact(?member, "https://example/memberOf", ?org) and
  fact(?org, "https://example/partOf", ?parent)
then
  fact(?member, "https://example/memberOf", ?parent)
end
```

Variables begin with `?`, occur only in subject/object positions, and range only over named individuals. Each variable requires an explicit `named(?variable)` O-guard in the body, and every head variable occurs in a positive body `fact`. Body and head are conjunctions of `fact` atoms with constant absolute predicate IRIs and constant or variable subject/object RDF terms. A variable cannot denote a literal. Ground data-property facts may use constant `rdf_literal` terms with at most one datatype/language option; literal options are not executable built-ins. The exact grammar is fixed in `contracts/reasoning-dsl-v1.md`.

Publication validates each isolated rule, including self-recursion. Reasoning-context construction separately validates the exact selected rule set for cross-rule recursion and body matching. The accepted profile uses KM-native same-invocation finite fixpoint for accepted recursive rule sets. Kamaru never runs its own fixpoint loop. Body matching is explicit-plus-KM-derived only for constructs for which the pinned accepted profile proves that behavior; otherwise context construction fails before KM invocation with `rule_compilation_failed`. No atom is silently omitted or approximated. No predicate variables, negation, disjunction, existential/blank-node creation, aggregation, arithmetic, built-in functions, general recursion through DSL constructs, or dynamic IRIs are allowed. Definition conformance includes missing O-guards, unsafe head variables, literal variables, predicate variables, existentials, recursive/native escape attempts, malformed RDF, recursive sets, and determinism tests.

### 2. Compile one immutable reasoning context

`reason(options)` requires `reasoning.execute` and matching source-ontology policies. Options select exact overlay references/versions, exact rule name/version pairs, an explicit set of inference semantics, and optional lower resource limits. Dynamic rule versions are resolved during pre-execution validation if a dashboard selects them, but the immutable context always stores exact versions.

A versioned canonical JSON manifest records:

- Context UUID, tenant, delegated account, execution, and source program digest.
- Exact base snapshot UUID/content digest and canonical payload reference.
- Ordered overlay UUID/version/content digest and trust/provenance references.
- Ordered rule name/version/source/AST digests.
- Enabled semantics: class inheritance, property inheritance, relationship characteristics, OWL 2 DL, and custom rules.
- KM binary/version, adapter/schema version, supported reasoning profile, normalized configuration digest, and resource limits.

The adapter translates snapshot, overlays, and rules into a versioned interchange actually supported by pinned KM. It validates every input/output against recorded fixtures; unsupported constructs are rejected before invocation rather than silently dropped. Input files are canonical, deterministic, immutable for the invocation, and assigned only to that context. The manifest digest is the reasoning-context identity used by artifacts and audit.

One invocation consumes the complete bundle. Kamaru does not run KM, feed its output to another engine, then feed results back. Konclude never participates in production composition.

### 3. Run KM behind a narrow isolated adapter

`Kamaru.Reasoner` defines validation, invocation, cancellation, and normalized outcome callbacks. `Kamaru.Reasoner.KM` is the only production adapter initially. It resolves a pinned KM binary, verifies version/digest at startup, builds argument lists without shell interpolation, and accepts only bounded canonical input.

The KM worker runs as an unprivileged UID with no capabilities, read-only base filesystem, private assigned input/output work directories, no secrets or application environment, no external network route, and OS/container-enforced CPU, memory, process-count, file-size, and wall-time limits. Only the coordinator can submit a context through the bounded worker interface. KM cannot access PostgreSQL sockets, artifact storage roots, other tenants' directories, or the Docker control socket.

The coordinator streams or reads bounded output, checks exact context identity, sizes, RDF/result schemas, certificates where available, and resource metadata before creating artifacts. Cancellation and timeout terminate the entire KM process group, reap children, clean private work files, and record actual outcome. A worker crash or stale execution fence cannot publish partial results.

### 4. Separate per-call reasoning outcomes from execution status

Per-call domain outcomes are exactly `complete`, `incomplete`, and `inconsistent`; operational failure outcomes are `failed`, `cancelled`, and `timed_out`:

- `complete`: KM reports successful supported reasoning and all required validation passes.
- `incomplete`: KM returns a declared, validated, non-exhaustive result within hard output-retention ceilings, or reports supported saturation that yields inspectable partial evidence; details identify the reason. Adapter-detected hard byte/triple overflow is instead `reasoner_output_limit` and execution failure.
- `inconsistent`: the input context is logically inconsistent under enabled semantics.
- `failed`: adapter, validation, reasoner, storage, or unexpected execution failure.
- `cancelled`: caller cancellation completed.
- `timed_out`: the effective deadline/resource runtime expired.

An inconsistent or incomplete result must never be relabeled complete. Unsupported OWL features trigger explicit unsupported/incomplete evidence and block relevant release conformance if within required scope; they are not omitted from input to obtain a successful response. No reasoning call silently falls back to another model or engine.

A reasoning call with `complete`, `incomplete`, or `inconsistent` returns a result descriptor containing outcome, context reference/digest, derived artifact references when output is retained, completeness, counts, trust, and safe diagnostics; these domain outcomes may accompany a succeeded execution without implying a complete graph. `failed`, `cancelled`, and `timed_out` produce the corresponding execution failure/cancellation/timeout with safe reason/context details and no active derived result artifact. Exact options, manifest fields, result shapes, and error codes are fixed in `contracts/reasoning-dsl-v1.md`.

### 5. Materialize only explicit derived artifacts

For complete outcomes, the Kamaru adapter—not KM implicitly—writes normalized derived RDF/subgraph artifacts with canonical digests, reasoning outcome, context identity, full lineage, and transitive artifact-level trust. Incomplete/inconsistent usable output is retained only as evidence and never becomes an ordinary graph source. These payloads and their Kamaru-managed PostgreSQL indexes are distinct from base snapshot indexes.

Ontology query/traversal may explicitly select only an active, ready, `complete` derived graph under the same tenant/account/session and all source policies. The selected graph artifact's authorized metadata exposes its reasoning context, completeness, and trust; page and traversal result schemas remain unchanged. Queries against the base snapshot never include derived statements implicitly. Inconsistent outputs are evidence artifacts and cannot be silently used as an ordinary complete graph.

KM certificates, supported proof objects, and normalized outputs are stored as service-produced evidence artifacts with bounded safe schemas. Authorized operators can resolve and export retained evidence bytes through the artifact evidence-export service with digest verification; ordinary DSL `load` returns only the bounded evidence descriptor. The initial release exposes structured evidence for later LLM investigation, not human-readable proof generation.

### 6. Make reasoner acceptance evidence-based

The test harness pins KM and test-only Konclude versions/checksums. It includes applicable W3C RDF/RDFS/OWL conformance cases, class/property inheritance, inverse/transitive/symmetric relationship tests, custom-rule fixtures, blank nodes/literals, inconsistency, unsupported input, and KM certificate validation where applicable.

Differential tests normalize blank nodes, RDF term identity, duplicate statements, ordering, completeness, and inconsistency before comparing KM/Konclude on the subset both claim to support. A disagreement creates a minimized regression ontology and requires investigation; neither engine is automatically correct. Expected-answer and scale tests from the separate synthetic enterprise are release gates, not production runtime calls.

Production KM enablement requires all required-scope conformance and integration checks to pass. If KM cannot meet them, the release remains blocked under the ratified KM tradeoff. This does not reopen production-reasoner selection or permit a silent substitute; only the demonstrated-defect maintained-fork contingency in section 9 applies.

## Risks / Trade-offs

- **Actual KM OWL/rule coverage may be narrower than required** → Detect unsupported behavior explicitly and gate production adoption on tests without reopening the frozen selection.
- **External process sandboxing is platform-sensitive** → Test file/network/process escape paths in the supported container environment.
- **Materialization can be large** → Bound input/output, store artifacts outside model context, and classify incomplete output accurately.
- **Differential comparisons can disagree cosmetically** → Normalize RDF semantics and investigate every substantive difference.
- **Untrusted overlays affect conclusions** → Preserve exact lineage/trust and never promote derived artifacts implicitly.

## Migration Plan

Add immutable rule definitions and reasoning-context/artifact contracts, then the adapter and conformance harness. Production deployment enables KM only after acceptance evidence is recorded. No alternate engine fallback or JVM migration is included.

### 7. Own normalized derived-graph materialization in this change

The finite version `1` materialization profile covers only KM outputs mapped to named-class subclass/taxonomy statements, named-individual types, same/different individuals, selected named-individual object/data-property values, and selected named property hierarchies. It does not represent arbitrary OWL closure or anonymous existential witnesses as ordinary rows. The adapter validates KM output, retains raw output/checker/certificates separately as evidence, and converts supported output to deterministic normalized RDF; KM is not asserted to emit N-Quads deltas. Materialization-profile and adapter/interchange versions are part of the semantic context and cache key.

The physical derived-graph representation is the frozen architecture's first deferred implementation choice. The equal candidates are an immutable base-snapshot reference plus normalized inferred delta and provenance, or full merged storage. Neither is preselected. For either choice, the logical graph canonicalizes/deduplicates the union by RDF term identity, applies the ontology reader's deterministic term ordering and keyset cursors, and performs recursive traversal over that one deduplicated relation. No assumption is made that a delta is small.

This change owns derived graph/index build, readiness, retention, dependency invalidation, and garbage collection. A graph becomes ready only after complete normalized content and indexes are validated. Only active, ready, complete graphs are ordinary query sources. Active dependencies pin required payloads; historical audit IDs/digests do not. Compare both candidates at representative closure sizes for correctness, deduplication/order/cursor/traversal equivalence, latency, memory, and storage before selecting the implementation representation.

### 8. Separate semantic cache keys from invocation evidence and reuse conservatively

Reasoning remains asynchronous without an interactive-latency guarantee, and the 1-million/5-million-triple targets are post-freeze evidence gates. Fresh KM reasoning is the default. The immutable semantic cache key covers tenant, exact snapshot content, exact overlay content/versions, exact rule content, enabled semantics, resource-relevant settings, reasoner/binary/checker identity, adapter/interchange/materialization versions, and normalized configuration. Execution/account/request IDs and timestamps belong to a separate per-invocation audit manifest and never alter the semantic key.

Only an exact, locally retained, validated `complete` semantic context can be reused. Current authorization and lifecycle are rechecked, and reuse creates a new authorized session-local result/graph artifact referencing any reusable internal payload and original computation evidence; another session's artifact ID is never returned. Base-only classification cannot answer a context with overlays or rules. Benchmark exact reuse and retained/incremental KM sessions separately from fresh reasoning, prove equivalence, and do not claim interactive latency. Retained/incremental KM state is an optional adapter optimization governed by these settled gates, not another deferred architectural choice or a correctness dependency.

### 9. Run acceptance spikes before dependent implementation and avoid preemptive forks

Before KM-dependent implementation, pin an exact release/source commit, binary and checker versions and build/distribution materials. Exercise real DL-safe/O-guarded rules, literals/datatypes, recursive finite fixpoint, complete compilation/no omitted atoms, certificate scope, input/output round trips, concurrent isolated invocations, sandbox escapes, timeout/cancellation, required W3C scope, and 1M/5M representative data. Validate normalized derived mapping and fresh-versus-retained/incremental equivalence. Record third-party licenses/notices and corresponding-source/build materials for legal review.

Konclude is C++/Qt test-only differential tooling and does not accept custom rules. Use expected-answer tests and a bounded independent oracle for narrow rule fixtures; a test-only OxidOWL spike is optional and never acceptance evidence by itself. KM remains the only production choice, conditional on these gates blocking release when they fail. A maintained Kamaru fork is contingency only after a reproducible required defect is tractable and cannot be accepted upstream on the required timeline; it carries regression, certificate compatibility, security, release-maintenance, and licensing obligations. No JVM or second production reasoner is introduced.

## Open Questions

KM's exact pinned interchange/certificate behavior and supported profile must be documented against the selected release during implementation. Any resulting scope gap is a release blocker, not an invitation to weaken the stated semantics silently.
