## 1. Offline provider and configuration identity

- [ ] 1.1 Benchmark BGE-small/384 as a candidate and select/pin the final local model from recorded evidence; add its unprivileged offline container, exact model/tokenizer/inference artifacts, checksums, license notices, and disabled downloads.
- [ ] 1.2 Implement embedding identity/configuration schemas, pending/active/failed states, known-input probes, and set-once activation with locked provider/model/preprocessing semantics.
- [ ] 1.3 Implement encrypted versioned credential storage and same-identity credential rotation without model migration or secret disclosure.
- [ ] 1.4 Implement validated local, OpenRouter, and generic OpenAI-compatible adapters with bounded cancellable requests and controlled egress/no redirects.

## 2. Vector indexing and lifecycle

- [ ] 2.1 Add identity/dimension-pinned rows and exact authorized same-session cosine scans; benchmark optional ANN and vector/halfvec limits without silent quantization or weakened authorization/recall.
- [ ] 2.2 Implement deterministic bounded per-kind text/chunk projections, best-chunk artifact ranking/deduplication, complete frozen embedding identities, and explicit oversize rejection.
- [ ] 2.3 Implement bounded asynchronous backfill/new-artifact indexing, pending/failed status, cancellation, retry, and stale-fence protection.
- [ ] 2.4 Connect artifact stale/expired/deleted lifecycle events to immediate search exclusion and bounded vector cleanup.

## 3. Semantic search and audit

- [ ] 3.1 Implement materialized bounded expiring semantic candidate sets with original ranks/scores, excluded later inserts, per-page reauthorization, generic stale-cursor behavior, and honest candidate-ceiling completeness.
- [ ] 3.2 Enforce current active artifact, session/account, memory, and all source-ontology authorization before every result disclosure.
- [ ] 3.3 Enforce text/token/batch/candidate/provider/vector quotas and distinct unconfigured/pending/unavailable/timeout/cancelled/mismatch outcomes without fallback.
- [ ] 3.4 Record safe provider, usage, retry, index, lifecycle, and error evidence without credentials or unbounded sensitive text.

## 4. Verification and handoff

- [ ] 4.1 Add offline local-model conformance, wrong-dimension/non-finite response, configuration-lock, rotation, redirect/egress, cancellation, and no-fallback tests.
- [ ] 4.2 Add two-tenant/two-model isolation, deleted/restricted artifact, index-lag, prompt-like text, and cross-tenant RLS tests plus recorded generic/OpenRouter contract fixtures.
- [ ] 4.3 Benchmark local semantic indexing/search and report hardware, model revision, dataset, configuration, and measured limits; mark optional live-provider tests honestly.
- [ ] 4.4 Document the dashboard configuration contract, run all checks in Docker, audit every scenario, and strictly validate the change without adding migration/reindexing.

## 5. Provider and search acceptance evidence

- [ ] 5.1 Test explicit external corpus/query egress confirmation, OpenRouter fallback-disabled routing, and exact returned model/dimension validation on every response.
- [ ] 5.2 Benchmark exact authorized scans, materialized cursor stability, member-specific non-disclosure, the sole aggregate stale/not-stale signal, ready/pending/degraded states, dead-letter handling, and provider retirement without affecting non-semantic retrieval.
- [ ] 5.3 Test supported/unsupported 384-, 2,000+-, 3,072-, and other dimension configurations where providers permit, with no hidden truncation or model fallback.
