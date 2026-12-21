## ADDED Requirements

### Requirement: Bounded safe RDF import
Kamaru SHALL accept Turtle, N-Triples, and RDF/XML ontology input subject to explicit byte, triple, term, memory, and time limits, with external entity expansion and external resource retrieval disabled.

#### Scenario: Valid Turtle is imported
- **WHEN** an authorized ingestion call supplies valid Turtle within configured limits
- **THEN** Kamaru parses it into RDF terms, creates canonical content, and records processing metadata

#### Scenario: RDF contains an external entity
- **WHEN** RDF/XML attempts external entity expansion, network schema retrieval, or another external resolution
- **THEN** import fails without network access or exposing local file contents

#### Scenario: Import exceeds a limit
- **WHEN** input exceeds a configured source, term, triple, memory, or processing-time ceiling
- **THEN** ingestion stops with a structured limit error and no ready snapshot is created

### Requirement: Canonical content identity
Each snapshot SHALL have canonical deterministic N-Quads content and a SHA-256 digest derived using a recorded RDF dataset canonicalization algorithm and implementation version.

#### Scenario: Harmless serialization changes
- **WHEN** equivalent RDF graphs are imported with different formatting or blank-node labels
- **THEN** their canonical content digests are equal

#### Scenario: Graph content changes
- **WHEN** an imported graph differs in a subject, predicate, object, datatype, or language tag
- **THEN** its content digest differs from the original graph's digest

### Requirement: Immutable snapshot versions
Every accepted import SHALL create a new tenant-scoped snapshot record and monotonically increasing ontology version, and a ready snapshot's payload, digest, graph, and version SHALL be immutable.

#### Scenario: Same content is imported twice
- **WHEN** identical canonical content is imported twice into one ontology
- **THEN** two snapshot versions exist with distinct snapshot UUIDs and the same content digest, with optional deduplicated payload storage

#### Scenario: Ready snapshot update is attempted
- **WHEN** a caller attempts to replace or edit a ready snapshot's content or metadata identity
- **THEN** Kamaru rejects the update and requires a new import version

### Requirement: Controlled snapshot lifecycle
Snapshots SHALL transition through uploading and processing to ready or failed, and only ready snapshots SHALL be available for default selection, session pinning, graph reads, or export.

#### Scenario: Parsing fails
- **WHEN** validation or canonicalization fails during processing
- **THEN** the snapshot becomes failed with safe structured diagnostics and is not selectable

#### Scenario: Processing succeeds
- **WHEN** canonical payload persistence and graph indexing complete successfully
- **THEN** the snapshot becomes ready with its exact size, digest, triple count, and parser/canonicalization versions

#### Scenario: Ingestion is cancelled
- **WHEN** cancellation occurs before the ready-state commit
- **THEN** no partial graph or payload becomes a ready snapshot and temporary files are cleaned or remain unreferenced

### Requirement: Immutable local payload storage
Canonical RDF payloads SHALL be stored through a narrow local-storage adapter using staged writes, checksum verification, restrictive permissions, and atomic publication beneath a configured root.

#### Scenario: Payload checksum mismatches
- **WHEN** staged content does not match its expected digest or size
- **THEN** publication fails and the payload is not attached to a ready snapshot

#### Scenario: Caller supplies a traversal path
- **WHEN** a storage request attempts an absolute path or traversal outside the configured root
- **THEN** the adapter rejects it without reading or writing a host path

### Requirement: Central authorized default mutation
Default-snapshot mutation SHALL pass through the snapshot service, which SHALL require `ontologies.default.manage`, matching ontology policy, a ready exact snapshot, and the expected current ontology version at every entry point.

#### Scenario: Read-only principal attempts default mutation
- **WHEN** a caller has `ontologies.read` but lacks `ontologies.default.manage`
- **THEN** dashboard, administration API, and CLI paths deny the mutation and preserve the existing default

### Requirement: Snapshot selection and session pinning
Session creation SHALL resolve either an explicit ready snapshot UUID or the selected ontology default once and SHALL store that resolved snapshot immutably for the session lifetime.

#### Scenario: Default changes after session creation
- **WHEN** an administrator selects a new default after a session was created
- **THEN** existing sessions retain their original snapshot and only subsequently created sessions may resolve the new default

#### Scenario: Explicit snapshot is unavailable
- **WHEN** an explicit snapshot is missing, failed, not ready, or outside the authorized tenant
- **THEN** selection fails without silently substituting a default

### Requirement: Exact canonical export
Authorized snapshot export SHALL stream the exact canonical N-Quads for a ready snapshot with its content digest and byte size.

#### Scenario: Export is verified
- **WHEN** a caller hashes the complete exported canonical bytes
- **THEN** the SHA-256 digest equals the snapshot's recorded content digest

#### Scenario: Failed snapshot is exported
- **WHEN** export is requested for a failed or processing snapshot
- **THEN** Kamaru refuses to expose partial canonical content

### Requirement: Version 1 ready-snapshot retention and orphan cleanup
Kamaru SHALL retain every ready base-snapshot record, payload reference, and graph index for version 1 and SHALL NOT expose automatic ready-snapshot retirement or unsafe manual deletion. Historical audit references alone SHALL NOT pin separately owned derived/memory payloads; their lifecycle and archive requirements remain with their owning services.

#### Scenario: Cleanup considers an active dependency
- **WHEN** storage cleanup finds a snapshot or content blob required by an active session, retained reasoning context, or active artifact dependency
- **THEN** it preserves the required data, and independently preserves every other ready base snapshot under the version 1 no-retirement rule

#### Scenario: Only historical audit references remain
- **WHEN** a ready base snapshot has no active session/artifact dependency and only historical audit IDs/digests remain
- **THEN** its base payload and indexes remain retained in version 1, while no availability claim is made for separately owned derived/memory payloads without their own retention or verified archive

#### Scenario: Crash orphans a published blob
- **WHEN** a payload is published without a committed snapshot reference
- **THEN** a bounded orphan sweeper removes it only after confirming that no active dependency pins it

### Requirement: RDF dependency acceptance before integration
Pinned `RDF.ex` and `RDF-XML.ex` candidates SHALL pass applicable W3C, documented-limitation, adversarial-security, cancellation, and scale acceptance tests before the integration is accepted.

#### Scenario: RDF/XML security fixture is evaluated
- **WHEN** the acceptance harness supplies external entities, malicious XML, or documented unsupported forms
- **THEN** unsafe behavior is blocked and any unsupported input boundary is explicit rather than silently misparsed

#### Scenario: Canonicalization acceptance runs
- **WHEN** the applicable RDFC-1.0 corpus and scale fixtures run against the pinned implementation
- **THEN** failures block integration; no bespoke canonicalizer or fork is assumed in advance
