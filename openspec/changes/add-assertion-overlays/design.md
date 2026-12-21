## Context

Artifact memory retains values, but models also need to assert claims that can participate in later reasoning. These claims must remain isolated, untrusted, validated, and reproducible rather than becoming shared ontology facts.

## Goals / Non-Goals

**Goals:**

- Add session-private, account-owned, single-writer overlay versions.
- Define bounded RDF assertion/retraction operations and schema checks.
- Preserve runtime-assigned provenance and propagate trust to dependents.
- Define exact overlay selection for reasoning and dependency invalidation.

**Non-Goals:**

- Base ontology changes, shared/persistent cross-session assertion graphs, or multi-writer merges.
- Retraction of base facts, arbitrary SPARQL updates, or automatic trust promotion.
- Full logical consistency checking during each assertion write; KM reports reasoning inconsistency.
- Hidden instructions from assertion text.

## Decisions

### 1. Model overlays as append-only version histories

An overlay belongs to one tenant, owning account, session, and base snapshot. It has an opaque UUID, current version, lifecycle state, expiration, and bounded size/assertion counts. The initial empty overlay is version `0`; each accepted assertion or retraction creates a new immutable version with a monotonically increasing integer.

Version records contain ordered assertion changes, actor/source execution, timestamp, parent version, digest, and validation outcome. The assertion contract defines the exact RFC 8785 canonical record and SHA-256 coverage, including RDF terms, ordered changes, and genesis parent digest. Current active assertions are a deterministic projection of applied versions. A retraction references an assertion UUID from the same overlay; it never negates or deletes a base-snapshot triple. Historical overlay versions remain addressable for reasoning provenance even after a later retraction.

Overlays are durable across server restarts but remain scoped to their original session and account. They cannot be shared with another session or account, made public, or attached to a different snapshot. Session close prevents mutation and new use; session deletion tombstones and cascades overlay/artifact/vector cleanup. Expiration uses direct deadline comparison on every read/reasoning/terminal commit plus lifecycle events that record the enforced transition and invalidate dependents without rewriting history. Repeated writes can only move effective expiry earlier, never later. Shared access, visibility, and retention are runtime/administrator policy, never trusted-definition authority.

### 2. Enforce a single writer with optimistic versions

Only the owning account's authorized session execution with `memory.write` may mutate an overlay. Executions containing assertion/retraction writes are serialized per session; compatible read-only executions may run concurrently. `assert_fact` and `retract_fact` require `expected_version` in options. Writes are provisional until the fenced terminal tenant transaction compares the expected committed version, validates/appends the retained version and audit event, and updates the projection. Concurrent committed writers cannot both succeed: one receives `overlay_conflict` and no new committed version.

Each attempt receives a unique random attempt/staging identity and deterministic `(execution_id, attempt_id, side_effect_ordinal)` bookkeeping. A provisional overlay version is visible only within that attempt, including later assertions, reads, blank-node references, and reasoning in the same program. Bounded staging reservations are acquired before provisional writes and counted toward attempt/session/tenant/overall staging ceilings. The coordinator rechecks fencing, current execution eligibility, expected versions, expiration, and quotas, then commits the overlay version, artifact activations, and execution success atomically. Cancellation/timeout/stale workers leave no new committed overlay version.

The DSL can describe ownership expectations, expiration, and version checks through bounded options, but runtime policy validates and caps them. A program cannot grant visibility, extend system retention, change writer identity, or disable versioning.

### 3. Use inert typed RDF assertion values

Register `rdf_iri(iri)` and `rdf_literal(lexical, options)` to construct validated inert RDF values. Literal options permit exactly one of datatype or language as appropriate and preserve lexical form. Strings, numbers, maps, and model text are not implicitly interpreted as RDF terms.

`assert_fact(subject, predicate, object, options)` accepts an IRI/entity value for subject, an absolute predicate IRI, and an RDF value for object. Subject/predicate cannot be literals. The server creates an assertion UUID and returns an `AssertionWrite` containing the typed assertion reference, typed overlay reference, new version, and untrusted trust label. Each session has at most one default overlay. Before the first commit, `mint_blank()` or `assert_fact` allocates an attempt-private default-overlay identity; a successful fenced commit makes it the session default, while a failed attempt discards it. All overlay operations bind to that same session-private identity. Exact write/read/retraction shapes and reasoning-selection values are fixed in `contracts/assertion-dsl-v1.md`.

New entity IRIs are allowed in overlay assertions. Blank nodes are server-minted scoped values only through the explicit `mint_blank()` operation; source-provided blank-node labels cannot join the base graph or other overlays. `assertions(options)` reads a bounded current-version projection with assertion IDs, RDF terms, provenance, trust, and version. It does not execute text or expose other sessions.

`retract_fact(assertion_reference, options)` requires exact expected version and an active assertion in the same overlay. Repeated or cross-overlay retraction returns a stable conflict/not-found outcome without altering history.

### 4. Validate structure and conservative schema constraints

Assertion writes enforce RDF syntax, absolute IRI/term bounds, predicate existence or explicitly allowed extension policy, and known class/property compatibility against the pinned snapshot. Domain/range checking is conservative: if the snapshot definitively establishes an incompatible closed datatype for a literal, reject it; open-world absence of a class or type declaration is not itself proof of invalidity.

Validation rejects unsupported term shapes, overlarge literals, assertion-count/byte ceilings, malformed language/datatype combinations, and expired/deleted overlays. It does not claim full OWL consistency. Contradictions involving class disjointness, cardinality, or inferred relationships are handled by reasoning, which returns `inconsistent` rather than silently selecting facts.

Every assertion receives `trust: model_asserted`, source execution/program digest, account/session, overlay/version, creation/expiration, and optional caller-provided inert source description. Caller-provided provenance is labeled as supplied metadata and never replaces runtime provenance. Retrieved strings cannot become DSL source, prompts automatically, URLs, or tool instructions.

### 5. Select exact overlays for reasoning

Reasoning options accept an explicit list of overlay references. Each reference may name an exact version; if only an overlay ID is supplied, the coordinator resolves its current version once during reasoning-context construction and records it immutably. Reasoning never reads a moving latest version after construction.

The reasoning API retains its explicit overlay list, but version 1 accepts only an empty list or one current-session default overlay reference/version. The selected overlay must belong to the current session/account and same base snapshot. Multiple overlay selection/merging is deferred rather than assigning implicit precedence. Base snapshots remain read-only.

Derived artifacts retain all selected overlay/version IDs and `model_asserted` or `mixed` trust. A retraction creates a newer overlay version, so old reasoning remains reproducible but is marked stale for current use through dependency revision events. It cannot be represented as current trusted truth.

### 6. Test poisoning and concurrency boundaries

Adversarial tests cover instruction-like literals, forged provenance/trust, cross-session references, base-fact retraction attempts, stale expected versions, concurrent executions, replay after crash, expiry, oversized values, malformed RDF, schema incompatibilities, and inconsistent reasoning. Tests verify no untrusted assertion mutates base graph indexes or policy/definition tables.

## Risks / Trade-offs

- **Serialized mutation plus optimistic versions constrains retries** → Stable version errors and attempt-local provisional values let the caller deliberately retry without hidden merge semantics.
- **Open-world schema validation cannot catch all contradictions** → Separate conservative validation from explicit reasoning outcomes.
- **Durable private overlays consume storage** → Apply session/tenant limits, expiration, and dependency-aware cleanup.
- **Old reasoning remains reproducible after retraction** → Retain evidence but mark current dependents stale and exclude them from normal retrieval.

## Migration Plan

Add overlay, version, assertion, and dependency-event schemas plus versioned DSL value codecs. KM reasoning consumes exact immutable versions; no migration to shared overlays is implied.

## Open Questions

No scope questions remain. Exact extension-predicate policy, storage indexes, cleanup schedules, and numeric ceilings are implementation and benchmark decisions.
