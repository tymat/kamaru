## 1. Artifact values and durable storage

- [ ] 1.1 Implement version `1` canonical artifact/reference/RDF/entity codecs with tagged signed integers, strict validation, limits, and round-trip/fuzz fixtures.
- [ ] 1.2 Implement the local artifact payload adapter with staged writes, digest/size verification, atomic publication, streamed reads, and safe path handling.
- [ ] 1.3 Add artifact metadata, immutable lineage, source-authorization, trust, and versioned lifecycle/tombstone schemas with tenant-safe references.
- [ ] 1.4 Implement runtime-derived provenance and trust propagation for base, model-asserted, derived, and mixed inputs.

## 2. DSL memory operations and atomic publication

- [ ] 2.1 Implement `store` and typed-reference `load` with current session/account, memory, source-policy, lifecycle, and decoding-limit enforcement.
- [ ] 2.2 Give each attempt unique random attempt/staging identities with deterministic `(execution_id, attempt_id, side_effect_ordinal)` bookkeeping, make provisional values same-attempt-only, and use one fenced terminal commit that rechecks eligibility, quotas, dependencies, artifact activation, execution success, and audit evidence.
- [ ] 2.3 Add cleanup and fencing tests for failure, timeout, cancellation, crashes, duplicate retries, stale generations, same-attempt provisional visibility, bounded orphan sweeping, and cross-session references.

## 3. Retrieval and lifecycle

- [ ] 3.1 Implement `find` with validated metadata filters, deterministic keyset pages, and bounded authorized metadata results.
- [ ] 3.2 Implement the shared bounded text projection and `text_search` with post-authorization snippets and inert retrieved content.
- [ ] 3.3 Implement dependency revision processing, staleness propagation, expiration, optimistic deletion, tombstones, and bounded cleanup.
- [ ] 3.4 Enforce artifact/count/lineage/session/tenant storage limits and emit creation/retrieval/deletion/lifecycle audit evidence.

## 4. Verification and handoff

- [ ] 4.1 Add restart/cross-turn, authorization, tenant isolation, stale dependency, deletion race, storage exhaustion, and secret-leak tests.
- [ ] 4.2 Document artifact, attempt/staging identity, fenced commit, artifact-level trust, lifecycle, text-projection, and dependency-event contracts for overlays, reasoning, semantic memory, and dashboard contributors.
- [ ] 4.3 Benchmark artifact serialization/storage/search behavior and record measured limit evidence without inventing production defaults.
- [ ] 4.4 Run all checks in Docker, audit every scenario, and strictly validate this change without adding semantic search or shared assertions.
