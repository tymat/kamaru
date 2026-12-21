## 1. External contract and environment

- [ ] 1.1 Implement validators for the normative contract version `1` manifest and expected-answer schemas covering services, RDF digests/counts, seeds, scale variants, symbolic fixture IDs/IRIs, public-operation UUID/reference mapping capture, and expected answers without privileged fixture paths.
- [ ] 1.2 Record the external project's pinned image/source reference and verify contract/data compatibility without copying its implementation into Kamaru.
- [ ] 1.3 Add the isolated Compose `e2e` profile, one-shot runner, timeouts/teardown, synthetic secrets, redacted JSON/JUnit/environment result outputs, offline local embeddings, and host-side CI restart/down/up orchestration without application Docker-socket access.
- [ ] 1.4 Add small public contract fixtures and clear missing/incompatible-artifact failures without unpinned downloads or private data.

## 2. Complete user and operator journeys

- [ ] 2.1 Implement tenant/account/role/token/policy, snapshot/default, access-pattern/rule, session, idempotent execution, query, and traversal journeys with actual API/browser interactions.
- [ ] 2.2 Implement private assertion, KM reasoning, active/ready/complete derived graph selection, derived lineage, retraction/staleness, historical evidence, equal-candidate base-plus-delta versus full merged equivalence/performance selection, and fresh/reuse/incremental reasoning comparisons.
- [ ] 2.3 Implement same-session cross-turn/restart exact/metadata/text/semantic retrieval, materialized cursor insertion/deletion/revocation/expiry cases with member-specific non-disclosure and only the accepted aggregate stale/not-stale signal, deterministic chunks/dead letters, dimensions/egress/substitution/provider-retirement cases, and operational execution/session/artifact/audit/embedding dashboard journeys.
- [ ] 2.4 Verify audit NDJSON/manifest and archive/checkpoint/retention/capacity status, exact context/policy/rule identities, base immutability, cancellation, session close/delete/cascades/tombstones, non-rewriting account erasure, and provider configuration lock throughout.
- [ ] 2.5 Deploy the synthetic ontology, access patterns, reasoning rules, role/policy, and default through the noninteractive JSON CLI; verify idempotent reapply, stale-plan conflict, mid-deployment partial recovery, and no default promotion after failure.

## 3. Adversarial and failure verification

- [ ] 3.1 Add authorization/token/cross-tenant/forgery/model-elevation, poisoning/information-disclosure, and restricted snippet/search/audit tests.
- [ ] 3.2 Add quota/fairness, DSL/traversal/response/storage/provider/KM resource, malformed-output, incomplete/inconsistent, and cross-stack cancellation tests.
- [ ] 3.3 Add worker/application and real host-side container restart, stale fencing, duplicate submission, no-partial-commit, process-group/temp-file cleanup, current-authority heartbeat cancellation, coordinated PostgreSQL/blob backup/restore, health/metrics/logs, KM-upgrade rule revalidation, and tenant-isolation verification.

## 4. Scale benchmarks and release evidence

- [ ] 4.1 Implement canonical 1-million-triple baseline and 5-million-triple stress dataset verification and reproducible benchmark profiles.
- [ ] 4.2 Measure import/indexing, cold/warm query/traversal, concurrent execution/fairness, memory/semantic indexing/search, KM resources, cancellation, and storage with raw samples.
- [ ] 4.3 Record hardware, images, configurations, dataset/model/reasoner identities, repetitions, warm-up, concurrency, limits, latency distributions, errors, and incomplete stress behavior.
- [ ] 4.4 Generate the release evidence manifest with actual pass/fail/not-run gates and block KM/release claims for any required failed or unrun evidence.
- [ ] 4.5 Run all required checks in Docker when implementation is complete, audit every scenario, and strictly validate this change without claiming benchmarks or compliance before measurement.
