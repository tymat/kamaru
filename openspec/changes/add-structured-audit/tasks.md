## 1. Audit schema and canonical evidence

- [ ] 1.1 Implement versioned audit event envelopes, registered event taxonomy, tenant-local sequencing, safe outcomes/errors, and typed detail validation.
- [ ] 1.2 Implement RFC 8785 JCS version `1`, event/chain SHA-256 digests, one short per-tenant chain-head transaction, no cached ranges, and algorithm/version metadata.
- [ ] 1.3 Add tenant-scoped audit tables, insert-only writer grants, read/export roles, and database denial of runtime updates/deletes.
- [ ] 1.4 Add chain verification for continuity, canonical bytes, event digests, and links with precise mismatch reporting.

## 2. Recorder and producer contracts

- [ ] 2.1 Implement the tenant-safe append-only audit writer, verified actor derivation, and fail-closed transactional integration for privileged changes.
- [ ] 2.2 Implement structured policy, execution, ontology, reasoning, lineage, external-call, and resource detail builders shared by later producers.
- [ ] 2.3 Enforce secret, raw-payload, stacktrace, host-environment, arbitrary-term, and size exclusions with redaction/adversarial tests.
- [ ] 2.4 Record initial authorization and administrative decisions with matched rules and policy versions, including failures and denials.

## 3. Inspection and export contracts

- [ ] 3.1 Implement `audit.read` inspection with tenant-scoped filters, bounded keyset pagination, and non-disclosing cross-tenant behavior.
- [ ] 3.2 Implement `audit.export` NDJSON streaming/export, bounded ranges, manifest generation, integrity results, and export audit events.
- [ ] 3.3 Add authorization, tenant-isolation, pagination, large-export, export-denial, and independent-derived-artifact reference tests.

## 4. Verification and handoff

- [ ] 4.1 Document producer, event-schema evolution, reader/export, integrity-boundary, and fail-closed contracts for dependent changes.
- [ ] 4.2 Run unit and PostgreSQL integration checks in Docker, including malformed events, secret leakage, chain tampering, concurrent sequence allocation, and failed appends.
- [ ] 4.3 Audit every scenario against evidence and strictly validate the change without adding LLM interpretation or regulatory-compliance claims.

## 5. Retention, capacity, and identity lifecycle

- [ ] 5.1 Implement bounded per-execution read summaries with exact digest/reference/count coverage instead of per-row event streams.
- [ ] 5.2 Implement authorized archive/export, retained checkpoints, explicit retention procedures, and verifier wording limited to retained evidence; never auto-delete evidence to admit work.
- [ ] 5.3 Add chain-head contention/capacity benchmarks, disk/append-failure metrics and alerts, operator capacity/runbook procedures, and archive verification tests.
- [ ] 5.4 Test account-erasure requests removing mutable email/name mappings without rewriting any audit event or chain digest.
