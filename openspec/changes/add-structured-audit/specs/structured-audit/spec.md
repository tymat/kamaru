## ADDED Requirements

### Requirement: Versioned structured audit envelope
Every audit event SHALL use the design's exact version `1` top-level envelope or a later explicit version, including tenant, tenant-local sequence, type, UTC timestamps, random opaque delegated actor identifiers, outcome, nullable references/error, safe details, and exact integrity members. Mutable email/display-name mappings SHALL remain outside events. Version `1` JSON numbers SHALL be safe integers only, with larger/fractional values encoded by specified strings.

#### Scenario: Execution event is recorded
- **WHEN** an execution completes with a shaped result and artifact reference
- **THEN** its event identifies tenant, account, role, token or web-session reference, execution, result references, timing, and outcome without raw intermediate data

#### Scenario: System completes delegated work
- **WHEN** a background process records an event for a user's execution
- **THEN** the event retains the initiating user and delegation reference rather than an independent model identity

### Requirement: Reproducible execution and reasoning context
Audit producers SHALL record applicable program digests, policy versions, matched rules, snapshots, overlays, custom rules, inference semantics, reasoner configuration, lineage, limits, external calls, resource usage, and errors.

#### Scenario: Authorization is denied
- **WHEN** a whole-ontology policy denies an operation
- **THEN** an `authorization.denied` event records capability, ontology reference, stable reason, policy version, and matched rules without executing the operation

#### Scenario: Reasoning is incomplete
- **WHEN** a reasoner returns incomplete results
- **THEN** the audit outcome and details explicitly identify incompleteness and retain the exact immutable reasoning-context references

### Requirement: Secret and sensitive-data exclusion
Audit recording SHALL exclude plaintext credentials, secret hashes, provider authorization data, raw stacktraces, host environment values, arbitrary host terms, and unbounded ontology or model payloads.

#### Scenario: External provider call fails
- **WHEN** an embedding provider returns an authentication error
- **THEN** the audit event contains a safe stable error and provider/model reference but no credential, authorization header, or raw secret-bearing response

#### Scenario: Large source is audited
- **WHEN** a DSL program is accepted or rejected
- **THEN** its audit record uses the source digest and bounded safe error metadata rather than unbounded source or stacktraces

### Requirement: Append-only tamper-evident evidence
Audit events SHALL be insert-only for ordinary runtime roles. Event digest SHALL cover RFC 8785 JCS bytes of the event with the entire integrity member removed; chain digest SHALL be SHA-256 over raw 32-byte previous/event digest concatenation, with 32 zero genesis bytes. Sequence and previous-chain allocation SHALL update one per-tenant chain head in one short transaction without cached sequence ranges.

#### Scenario: Audit event is modified directly
- **WHEN** the ordinary application runtime role attempts to update or delete an audit row
- **THEN** PostgreSQL denies the operation

#### Scenario: Chain verifies unchanged evidence
- **WHEN** verification reads an explicitly contiguous retained tenant sequence range with its genesis or verified-checkpoint predecessor
- **THEN** it confirms sequence continuity, canonical event digests, and chain links

#### Scenario: Stored evidence is altered out of band
- **WHEN** an event body or previous-chain relationship changes without recomputing all affected evidence
- **THEN** verification reports the first detectable mismatch and does not certify the sequence

### Requirement: Fail-closed audit recording
Authorization and execution operations requiring audit SHALL NOT commit as successfully processed when their required audit event cannot be recorded.

#### Scenario: Audit append fails during privileged commit
- **WHEN** the required audit insert fails in the transaction for a privileged state change
- **THEN** the state change rolls back and no unaudited successful response is returned

### Requirement: Separately authorized inspection
Audit inspection SHALL require `audit.read`, apply tenant isolation, support bounded filters and keyset pagination, and SHALL NOT be implied by ontology or execution permissions.

#### Scenario: Executor lacks audit permission
- **WHEN** a principal can create executions but lacks `audit.read`
- **THEN** it receives its own execution outcome through the execution contract but cannot inspect audit history

#### Scenario: Cross-tenant event is requested
- **WHEN** a principal filters by another tenant's event UUID
- **THEN** the reader returns no event and does not reveal its existence

### Requirement: Controlled JSON evidence export
Audit export SHALL require `audit.export`, produce bounded or streamed newline-delimited canonical versioned JSON in sequence order, and include a manifest distinguishing selection filters/count from a contiguous verification range/count, predecessor/checkpoint, terminal chain, exact archive-byte digest/size, and verification result. Filtered NDJSON alone SHALL NOT be presented as chain proof.

#### Scenario: Authorized export completes
- **WHEN** an auditor exports a bounded time range
- **THEN** each selected line is a complete canonical event envelope, verification covers the manifest's contiguous range independently of filters, and exact archive bytes/digest and integrity results agree

#### Scenario: Reader without export capability attempts download
- **WHEN** a principal has `audit.read` but lacks `audit.export`
- **THEN** inspection remains available but export is denied and audited

### Requirement: Original evidence remains independent of interpretation
Kamaru SHALL NOT modify original audit evidence to store, endorse, or correct an LLM interpretation; any later interpretation SHALL be a separate derived artifact with its own provenance.

#### Scenario: An audit-derived artifact is referenced
- **WHEN** a later authorized artifact refers to an audit event for investigation
- **THEN** the original event remains byte-for-byte equivalent under canonicalization and the artifact carries separate lineage and trust metadata

### Requirement: Bounded execution read summaries
Read-heavy ontology, memory, and semantic operations SHALL be summarized per execution using bounded operation counts, authorized references, deterministic digest commitments, outcomes, and resource totals rather than an unbounded event stream.

#### Scenario: Program performs many reads
- **WHEN** an execution performs repeated authorized graph or memory reads
- **THEN** audit retains the specified bounded per-operation summary and required denials/mutations without one event per returned row

### Requirement: Explicit verified archive and retention
Online evidence retention SHALL require an authorized exact-byte verified archive and retained checkpoint containing exact range/count/predecessor/terminal-chain identity. Checkpoint integrity SHALL be HMAC-SHA-256 over its JCS bytes excluding the protection member, with a deployment-managed key ID; evidence SHALL NOT be automatically deleted to admit new work.

#### Scenario: Capacity pressure occurs
- **WHEN** audit storage approaches configured capacity
- **THEN** metrics/alerts and capacity procedures require operator action, while required privileged writes remain fail closed

#### Scenario: Archived range leaves online storage
- **WHEN** an approved retention procedure removes an archived online range
- **THEN** the retained checkpoint identifies the archive/range/digest and verification states that removed evidence availability/completeness is not proved

#### Scenario: Filtered export omits events inside a verified range
- **WHEN** selection filters omit some events between the manifest's contiguous verification endpoints
- **THEN** verification still consumes every original event in that range, the manifest distinguishes selected and verified counts, and the filtered NDJSON alone is not certified as a chain

#### Scenario: Checkpoint or archive bytes change
- **WHEN** retained checkpoint coverage, key identifier, MAC, archive bytes, size, or digest no longer matches
- **THEN** verification fails and no retention or integrity success is inferred

### Requirement: Non-rewriting account erasure
Account-erasure requests SHALL remove or restrict mutable identity mappings outside audit and SHALL preserve historical audit event bytes, identifiers, digests, and chain links.

#### Scenario: Erasure request affects a historical actor
- **WHEN** an eligible account's mutable profile mapping is erased
- **THEN** existing audit events remain unchanged and no regulatory-compliance claim is inferred
