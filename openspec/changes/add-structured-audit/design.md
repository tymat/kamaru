## Context

Kamaru supports auditability by preserving exact execution context and authorization evidence, not by claiming regulatory compliance. Producers need a shared event envelope before asynchronous execution, ontology access, reasoning, and memory are added.

## Goals / Non-Goals

**Goals:**

- Define a versioned append-only audit envelope and stable event taxonomy.
- Preserve policy, snapshot, lineage, external-call, resource, and error evidence without secrets.
- Add tenant-authorized filtering, inspection, export, and integrity verification.
- Keep original evidence separate from any later derived interpretation.

**Non-Goals:**

- Human-readable reasoning explanation generation or an LLM investigation service.
- Public anonymous audit endpoints or cross-tenant audit aggregation.
- Arbitrary event mutation, silent/automatic evidence deletion to admit work, or secret retention. Explicit export/archive/retention procedures are in scope.
- Full regulatory-compliance certification.

## Decisions

### 1. Use one versioned envelope with typed details

Audit events have an opaque UUID, tenant ID, monotonically increasing tenant-local sequence, schema version `1`, event type, UTC occurrence and recording timestamps, actor/delegation object, request/execution/session references, outcome, safe structured error, details object, and integrity fields. IDs are random opaque references, not secrets or mutable identity mappings. Accounts use random UUIDs from creation; email/display-name mappings stay outside audit so account-erasure requests never rewrite event bytes.

The version `1` top-level envelope contains exactly `schema_version`, `id`, `tenant_id`, `sequence`, `type`, `occurred_at`, `recorded_at`, `actor`, `request_id`, `execution_id`, `session_id`, `outcome`, `error`, `details`, and `integrity`. Reference/error members are null when not applicable. `actor` contains exactly nullable `account_id`, `role_version_id`, `token_id`, `web_session_id`, and `delegation_id`; system-originated work retains the initiating account/delegation rather than filling these with an autonomous model identity. `integrity` contains exactly `canonicalization`, `event_digest_algorithm`, `event_digest`, `chain_digest_algorithm`, `previous_chain_digest`, and `chain_digest`. Typed `details` schemas may evolve only under explicit event/schema versions. All digest values are 64 lowercase hexadecimal characters; sequence is a positive safe integer; timestamps are canonical UTC RFC 3339 strings.

Version `1` event types include `authentication.failed`, `authorization.denied`, `authorization.allowed`, `execution.accepted`, `execution.started`, `execution.completed`, `execution.failed`, `execution.cancelled`, `execution.timed_out`, `ontology.imported`, `definitions.published`, `reasoning.completed`, `memory.created`, `memory.retrieved`, `memory.deleted`, `provider.called`, and `admin.changed`. Producers may add registered event types through their changes but cannot change envelope semantics.

The actor object contains tenant, account, role version, token UUID or web-session UUID, and delegated-authority reference as applicable. System-originated events retain the initiating account and execution reference rather than inventing an autonomous orchestrator identity.

### 2. Record reproducible context by reference and digest

Execution details include DSL source SHA-256, parser/AST versions, execution identifier, requested and effective limits, and timing/resource measurements. Policy details include exact policy version, matched rule IDs, capability, ontology, and stable reason. Ontology and reasoning details include snapshot ID and digest, overlay IDs and versions, rule definition versions, inference semantics, reasoner identity/version/configuration digest, reasoning outcome, and completeness.

Lineage arrays contain typed references and content digests for input artifacts, output artifacts, evidence references, and provider indexes. Large result values, full RDF payloads, token secrets, passwords, provider credentials, embedding request credentials, raw model prompts, and arbitrary host terms are never stored in event details. Recorded metadata and text snippets require explicit authorization labels and configured size limits.

Safe errors include stable code, phase where applicable, safe message, and structured non-sensitive details. Raw stacktraces, host environment, command lines containing secrets, and provider authorization headers are excluded.

### 3. Make evidence append-only and tamper-evident

Only the audit writer can insert events. Database grants deny application-role update and delete on audit tables. Event fields are immutable after insertion; corrections are new events referencing the earlier event.

For each tenant, compute `event_digest = SHA-256(RFC8785_JCS(event_with_the_entire_integrity_member_removed))`. Compute `chain_digest = SHA-256(previous_chain_digest_raw_32_bytes || event_digest_raw_32_bytes)`, concatenating decoded digest bytes rather than hexadecimal text. Genesis previous-chain input is 32 zero bytes, encoded as 64 hexadecimal zeros in the event. Allocate the tenant-local sequence and previous digest by updating one per-tenant chain-head row in the same short transaction; no cached sequence ranges or out-of-order previous-digest allocation is permitted.

Canonical JSON is UTF-8 RFC 8785 JCS with recursively sorted object keys and no insignificant whitespace. Version `1` permits only JSON safe integers in the closed interval `-(2^53-1)` through `2^53-1`; non-integers, negative zero, NaN, infinities, and numbers outside that interval are invalid. Larger integers and measured fractional values use specified decimal strings, never binary floats. Unknown typed-detail fields are rejected by their registered schema. A verification function streams an explicitly contiguous tenant sequence range, recomputes canonical bytes and raw-byte digest links from the correct genesis/checkpoint predecessor, and reports gaps, noncanonical encoding, safe-number violations, and digest-chain breaks.

The chain provides tamper evidence within the recorded trust boundary, not proof against an attacker controlling the entire database and all historical evidence. External anchoring is deferred.

### 4. Separate recording from principal authority

Domain services emit fully populated event proposals through `Kamaru.Audit.record(context, proposal)`. The writer derives tenant and actor from verified context, never accepts a caller-selected tenant, and records denied operations even when the caller has no audit-read permission. It uses a narrowly scoped append path that preserves RLS tenant context and cannot read or mutate events.

A failed audit append makes the associated authorization or execution commit fail closed; it must not be silently discarded. External side effects are not repeated merely to repair a failed audit write. Producers record attempted versus completed outcomes so a later investigator can distinguish them.

### 5. Authorize evidence retrieval independently

`Kamaru.Audit.Reader` requires `audit.read`; export additionally requires `audit.export`. Every query carries tenant context and principal; filters may include event UUID, execution, session, actor, event type, outcome, ontology/snapshot reference, and inclusive UTC time range. Pagination is deterministic keyset order by tenant sequence with bounded page sizes. Unknown cross-tenant IDs return no data.

Single-event inspection and export return the versioned JSON envelope without secrets. Export is newline-delimited canonical event JSON in ascending sequence order. Its JSON manifest separately identifies tenant, schema, exact selection filters, selected event count, generated timestamp, contiguous verification `from_sequence`/`to_sequence`, verified event count, starting predecessor/checkpoint identity, terminal chain digest, verification result, exact NDJSON archive-byte SHA-256/size, and canonical manifest-byte digest where packaged. Selection filters do not alter the contiguous verification range: gaps outside that range fail verification, while events inside it that do not match selection filters are still verified and omitted only from the selected NDJSON payload. A filtered NDJSON file alone is not a chain proof; verification requires the original envelopes or a separately verified contiguous archive and checkpoint. Large exports are asynchronous or streamed with limits and exact final-byte digest computation; they do not buffer an unbounded tenant history in memory. Export generation itself emits an audit event.

### 6. Preserve derived interpretations separately

The schema permits an artifact reference in event details, but this change does not create LLM interpretations. Any later interpretation must be a durable derived artifact with its own provenance and authorization; no audit record is modified to contain or endorse its conclusion.

## Risks / Trade-offs

- **Audit metadata can itself reveal sensitive activity** → Separate audit permissions, tenant filtering, safe payloads, and bounded exports.
- **Hash chains do not stop total database replacement** → Document their trust boundary and defer external anchoring rather than overclaiming.
- **Failing closed on audit writes reduces availability** → Prefer explicit failures over unaudited privileged activity.
- **Per-tenant sequencing can serialize writes** → Measure contention and retain a simple correct initial algorithm.

## Migration Plan

Introduce audit tables, append-only grants, and canonicalization version `1`. Future event schemas require explicit versions and backward-compatible readers for retained version `1` records.

### 7. Summarize read-heavy activity and retain explicit checkpoints

Audit does not emit one unbounded event per DSL read. Each execution records bounded operation summaries containing operation kind/count, authorized resource references, deterministic input/result digest commitments where required, first/last relevant resource identifiers under a stable ordering, outcome, and resource totals. Exact event schemas define digest coverage; summaries never claim to replace required denial/mutation/terminal evidence.

Authorized operators can export a contiguous sequence range plus a retained protected checkpoint identifying tenant, first/last sequence, predecessor and terminal chain digest, canonicalization/schema versions, event count, archive identity, exact archive-byte SHA-256/size, and canonical checkpoint version. Checkpoint bytes are RFC 8785 JCS over the complete checkpoint record excluding its `protection` member. `protection` contains exactly `algorithm: "HMAC-SHA-256"`, a deployment-managed `key_id`, and the lowercase MAC over those canonical bytes; keys are outside the database compromise boundary and support recorded rotation. HMAC authenticates the retained checkpoint inside the deployment trust boundary but is not an external anchor. Explicit retention removes online event rows only after exact-byte archive and checkpoint verification under an approved retention event/procedure; it never automatically deletes evidence to admit work. Archive storage and access require the same tenant authorization boundary, and capacity alerts require operator action before fail-closed limits are reached.

Verification proves internal consistency and tamper evidence of retained evidence relative to its retained checkpoint, not availability, external completeness, or content of removed events. Account-erasure requests delete/restrict mutable identity mappings outside audit and never pseudonymize historical event IDs or recompute chain bytes.

## Open Questions

No behavioral questions remain. Export/archive retention, checkpoint protection, database capacity, and resource settings are documented and measured during implementation; external anchoring and automatic evidence deletion are not introduced.
