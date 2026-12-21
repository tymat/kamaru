## 1. Execution and memory operations

- [ ] 1.1 Add execution/session list/detail LiveViews with bounded filters/pages, safe status/error/resource/result/reference display, lifecycle/TTL/idle-expiry metadata, and terminal-aware polling.
- [ ] 1.2 Add authorized cancellation controls that follow actual service state and handle success/cancel races honestly.
- [ ] 1.3 Add confirmed expected-lifecycle-version session close/delete controls, cascading cleanup/tombstone inspection, configured TTL/idle-expiry integration, and immutable audit evidence.
- [ ] 1.4 Add artifact metadata/provenance/trust/lineage/lifecycle views without graph visualization, arbitrary payload execution, or deleted-payload access.
- [ ] 1.5 Add confirmed expected-version artifact deletion, conflict refresh, tombstones, dependency impact display, and audit evidence.

## 2. Audit operations

- [ ] 2.1 Add authorized audit filters/pages and escaped versioned JSON event inspection with policy/reasoning/lineage/external/resource details.
- [ ] 2.2 Add bounded integrity-verification display, read-only archive/checkpoint/retention/capacity status, `audit.export` NDJSON/manifest download controls, and no edit/automatic-eviction/LLM-interpretation action.
- [ ] 2.3 Add cross-tenant, direct-event, permission-separation, malformed-content, chain-mismatch, and export tests.

## 3. Embedding operations

- [ ] 3.1 Add local/OpenRouter/generic configuration forms, exact identity review/probe activation, safe progress/error states, explicitly labelled local benchmark-candidate prefills, and separate external corpus/query egress confirmations.
- [ ] 3.2 Enforce read-only active identity, no migration/reindex controls, write-only same-model credential rotation, and safe mismatch/failure handling.
- [ ] 3.3 Add configuration-lock, forged-event, secret non-disclosure, missing-egress-confirmation, indexing-lag, provider-failure/retirement without fallback, and rotation tests.

## 4. Verification and handoff

- [ ] 4.1 Add browser tests for cancellation races, session close/delete/cascade/tombstone behavior, deletion conflicts, audit status, permission-aware links, CSRF, XSS, keyboard/focus/accessibility, and bounded polling.
- [ ] 4.2 Run all checks in Docker, audit every scenario, and strictly validate this change without adding streaming, graph exploration, migration, or LLM interpretation.
