## Context

Executions currently return only a final value. Durable artifacts let later turns reuse server-side values and derivation evidence without serializing BEAM processes or placing intermediate results in model context. Memory writes must obey execution fencing and cancellation.

## Goals / Non-Goals

**Goals:**

- Define a safe versioned value/payload format and opaque artifact references.
- Persist artifact metadata, lineage, trust, source context, and lifecycle state.
- Add exact, metadata, and text retrieval with common authorization.
- Commit artifact publications atomically with successful execution completion.

**Non-Goals:**

- Arbitrary Elixir-term serialization, mutable payloads, or shared assertion overlays.
- Semantic/vector search, model/provider integration, or autonomous memory sharing.
- Cross-session artifact visibility in the initial release.
- Execution replay or serialization of running processes.

## Decisions

### 1. Use explicit versioned JSON-compatible values

Artifact payload version `1` supports null, booleans, signed 64-bit integers, UTF-8 strings, lists, string-keyed maps, RDF values, entity references, and artifact references. Integers serialize as tagged decimal strings, not JSON numbers, so the full signed range survives non-Elixir JSON clients. All special values use `$kamaru` type tags and a `v` field; unsupported or unknown tags are rejected rather than deserialized dynamically.

Canonical serialization uses RFC 8785 JCS, UTF-8, canonically ordered map keys, no insignificant whitespace, bounded nesting/count/bytes, and checked integer ranges. Payloads have no PIDs, ports, references, functions, structs with executable behavior, or atom creation from input. Decoding validates every nested value and source identity before use. Exact envelopes, tags, metadata, memory-call results, and lifecycle versions are fixed in `contracts/artifact-format-v1.md`.

Artifact references serialize as:

```json
{"$kamaru": "artifact", "v": 1, "id": "opaque-uuid"}
```

An artifact has tenant, owner account, owning session, kind, schema version, canonical payload SHA-256, size, creation time, optional expiration, source execution, ontology/snapshot references, reasoning context where applicable, authorization labels, trust, and input lineage. Kinds initially include `computed_value`, `result_set`, `subgraph`, `reasoning_result`, and `evidence_reference`; later kinds require explicit schema versions.

### 2. Store immutable payloads separately from lifecycle projections

Use the snapshot storage contract or an equivalent narrow local artifact-store adapter for staged canonical payload writes, digest verification, atomic publication, streamed reads, and reference-aware cleanup. PostgreSQL stores metadata and dependency edges. Large artifacts need not be loaded into a BEAM process for inspection or export.

Payload content and identity are immutable. A separate lifecycle projection has `provisional`, `active`, `stale`, `expired`, or `deleted` state and reason/version metadata. State changes do not rewrite original content or provenance. Deleted artifacts retain a bounded tombstone with identifiers, digest, and provenance required by audit; their payload is no longer available for ordinary retrieval.

Default visibility is the owning session and delegated account. A token for the same account must still satisfy current `memory.read`/`memory.write`, token scope, and source ontology policy. Operations staff require their explicit memory capability and source policy; possession of an artifact UUID alone grants nothing.

### 3. Stage memory writes within the execution fence

Register `store(value, options)`, returning an artifact reference, and `load(reference)` for an active artifact. `store` options support a declared artifact kind when inferable, optional expiration, and bounded description metadata; they cannot select another tenant/account/session, alter trust, or raise lifecycle/storage ceilings.

Each execution attempt receives a unique random attempt UUID and each store receives a unique random staging/artifact UUID plus a deterministic side-effect ordinal for attempt-local bookkeeping. Records are keyed by `(execution_id, attempt_id, side_effect_ordinal)` and `(attempt_id, staging_id)`; content hashes verify integrity but never serve as identity. Provisional artifacts can be loaded only within the same attempt, including by later operations in that program. Every provisional write acquires a bounded staging reservation counted toward per-attempt, per-session, per-tenant, and overall staging ceilings before bytes are written; reservations release on fenced commit or cleanup. One terminal transaction checks the current fencing generation, current execution eligibility, quotas, expiration, and expected dependencies, then activates retained artifacts and appends audit evidence with execution success. Failed, cancelled, timed-out, or stale attempts commit nothing. A bounded orphan sweeper removes abandoned attempt records/files.

`load` accepts a typed reference, not an arbitrary UUID string. It validates tenant/session/account/capability/source policy and lifecycle before decoding, including a direct `now >= expires_at` check independent of asynchronous projection updates. Loading is bounded by payload/result bytes and execution time. Returned text remains inert data; no loaded value is parsed as DSL or instruction.

### 4. Derive trust and authorization from actual inputs

The runtime, not the model, assigns source execution, account, session, snapshot, and provenance. Artifact-level trust labels are `base`, `model_asserted`, `derived`, and `mixed`; no row/statement-level trust claim is made. Direct base data remains `base`, base-only derivation is `derived`, model-only ancestry is `model_asserted`, and mixed base/model ancestry is `mixed`. Direct caller/model-originated stores without trusted ancestry are conservatively `model_asserted`. Untrusted ancestry can never be upgraded by `store` options or model claims. Derived lineage contains typed references to artifacts, exact overlay versions, definitions, rules, and reasoning contexts. Definition/rule lineage uses their server-assigned immutable UUIDs, with name/version retained as separate selection metadata.

Authorization labels record all source ontology UUIDs required to read the artifact. A derived artifact with multiple ontology inputs requires current policy permission for every source, regardless of the session's primary ontology. Artifact search and load apply these restrictions before returning metadata snippets or payload.

### 5. Provide bounded exact, metadata, and text discovery

Register `find(filters, options)` for exact structured filters on artifact kind, schema version, trust, source execution, snapshot, creation/expiration range, and lifecycle state. Unsupported fields, arbitrary SQL fragments, regex evaluation, and cross-session scopes are rejected. Results use artifact-UUID-ascending keyset pages with `items`, `complete`, and optional cursor, returning metadata and opaque references rather than full payloads. Cursors bind tenant/account/session, normalized filters, limit, and projection/index schema versions.

Register `text_search(text, options)` over a shared versioned text projection of literal/string values and approved descriptions. The projection is deterministic, bounded, and does not execute markup or code. Search results include only authorized snippets and metadata, with match highlights generated after authorization. `text_search` supports PostgreSQL text matching initially; it does not imply semantic similarity.

`load` is exact-reference retrieval; `find` is metadata discovery. All load/find/text/semantic operations call one centralized effective-authorization predicate covering tenant, owning session/account, current `memory.read`, active lifecycle, token/web-session scope, and every source-ontology policy. Cross-account operational inspection requires `accounts.manage` in addition to the otherwise-required domain capability and every source policy; it never relaxes tenant or source boundaries. Result limits, query length, snippets, page size, and execution time are governed centrally.

### 6. Make dependency invalidation explicit

Edges from a derived artifact to exact input artifacts, snapshots, overlay versions, and rule/definition versions are immutable. Overlay retraction, input deletion/expiration, or dependency lifecycle changes create a dependency-revision event that marks current dependent projections `stale` without modifying their payloads. Immutable base snapshots and published definition versions do not become stale merely because a newer version exists.

Ordinary `find`, text, and semantic search include active artifacts only; `load` otherwise includes active artifacts, except that an attempt-private provisional artifact is loadable only inside that attempt. Authorized operational inspection can see lifecycle metadata and tombstones without receiving deleted/expired payloads. An explicit stale-artifact reuse feature is not introduced initially.

### 7. Enforce lifecycle and storage ceilings

Per-artifact size, provisional staging reservations, per-attempt/session/tenant and overall staging bytes, committed per-session and per-tenant total bytes, artifact counts, lineage edges, expiration, and cleanup work have system-governed ceilings. Requested expiration can only be earlier than maximum retention. `delete(reference, expected_version)` requires `memory.delete`, applies optimistic lifecycle-version checks, removes search/index visibility, and records a tombstone/audit event. Later semantic indexes consume the same lifecycle event stream.

Cleanup is bounded and tenant scoped. Payload deletion preserves required audit metadata but must not leave a loadable reference. Failed cleanup is retryable and cannot roll an active artifact back to a partially written payload.

## Risks / Trade-offs

- **Canonical JSON increases payload overhead** → Predictable safe interoperability is preferable to arbitrary native-term serialization.
- **Session-only visibility limits reuse** → This is intentional initial isolation; broader sharing needs a separate design.
- **Dependency invalidation can fan out** → Bound traversal, queue revisions, and record incomplete cleanup honestly.
- **Immutable payloads plus deletion appear contradictory** → Content never mutates; lifecycle changes revoke availability and retain only required tombstones.
- **Artifact side effects complicate retries** → Use unique attempt/staging identities, one fenced commit, and bounded orphan cleanup; never treat content digests as operation identities.

## Migration Plan

Add artifact metadata, lineage/lifecycle projections, payload storage, and DSL operations with version `1` fixtures. Semantic memory later consumes the shared text projection and lifecycle events without changing artifact identity.

### 8. Define deterministic text projections

Service-produced evidence artifacts use the contract's exact evidence-reference envelope. Authorized evidence export streams retained target bytes with digest/size verification and the same ownership/operations/source authorization as artifact inspection; ordinary DSL loading exposes only the descriptor. Version `1` text projection is artifact-level and kind-specific: computed values/result sets traverse lists in order and maps in JCS key order, including only bounded inert strings and RDF lexical/IRI values with explicit field/path separators; subgraphs use canonical N-Quads lexical content; reasoning results use their descriptor and safe diagnostic strings; evidence references use the approved bounded description and descriptor. Approved caller descriptions are separate labelled fields. Provenance identifiers, credentials, executable source, and raw KM output are not searchable text by default. Projection version, kind, content digest, and complete byte/token limits are frozen. Oversized projections fail explicitly or enter the semantic change's deterministic bounded chunking path; neither text nor semantic retrieval silently truncates content.

## Open Questions

No behavioral questions remain. Storage batching, cleanup schedules, index choices, and numeric quotas require implementation and benchmark evidence.
