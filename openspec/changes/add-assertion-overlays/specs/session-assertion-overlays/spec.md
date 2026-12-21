## ADDED Requirements

### Requirement: Session-private durable overlays
Each assertion overlay SHALL belong to one tenant, owning account, session, and base snapshot and SHALL remain private to that scope across turns and restarts.

#### Scenario: Owning session resumes its overlay
- **WHEN** a later authorized execution in the owning session reads its overlay after a restart
- **THEN** it receives the exact current version and active assertions with original provenance

#### Scenario: Another session references the overlay
- **WHEN** a caller supplies the overlay UUID from another account or session
- **THEN** Kamaru denies access without revealing assertions or allowing reasoning selection

### Requirement: Immutable monotonically versioned changes
Every accepted assertion or retraction SHALL append one immutable overlay version with parent version, ordered change, actor/source execution, timestamp, and digest.

#### Scenario: Assertion is added
- **WHEN** an authorized assertion with the current expected version commits
- **THEN** the overlay advances by one version and the previous version remains addressable for evidence

#### Scenario: Assertion is retracted
- **WHEN** a valid active assertion in the same overlay is retracted with the current expected version
- **THEN** a new version removes it from the current projection without erasing history or modifying base data

### Requirement: Single-writer optimistic concurrency
Overlay mutation SHALL require `memory.write`, the owning delegated session/account, and an exact `expected_version`, with conflicting concurrent updates rejected atomically.

#### Scenario: Two executions write the same version
- **WHEN** two authorized executions concurrently submit different changes with the same expected version
- **THEN** at most one commits that successor version and the other receives `overlay_conflict` without a partial change

#### Scenario: Stale worker retries a mutation
- **WHEN** an obsolete fencing generation attempts to commit an overlay change
- **THEN** its change is rejected and cannot overwrite a newer execution's version

### Requirement: Execution-atomic assertion commits
Overlay versions created by a program SHALL commit atomically with successful execution completion and SHALL NOT become current after failure, timeout, or cancellation.

#### Scenario: Program asserts then fails
- **WHEN** an execution successfully validates an assertion but later returns a DSL error
- **THEN** no new overlay version becomes active for later turns and cleanup records no committed assertion

### Requirement: Inert typed assertion operations
The DSL SHALL use validated `rdf_iri` and `rdf_literal` values for `assert_fact`, and `retract_fact` SHALL reference an active assertion from the same overlay.

#### Scenario: Valid RDF claim is asserted
- **WHEN** subject/predicate/object have valid RDF term types and bounded values
- **THEN** Kamaru returns an assertion reference and new overlay version after commit

#### Scenario: Literal is used as predicate
- **WHEN** an assertion supplies a literal predicate or malformed subject/object
- **THEN** validation rejects it without changing the overlay

#### Scenario: Base fact retraction is attempted
- **WHEN** a program supplies a base-snapshot triple or another overlay's assertion reference to `retract_fact`
- **THEN** the operation rejects it and does not negate or remove the base fact

### Requirement: No privilege or lifecycle expansion
Overlay options SHALL NOT change tenant, owner, session, snapshot, visibility, writer, trust, version checks, or system retention ceilings.

#### Scenario: Model requests a shared trusted overlay
- **WHEN** assertion options request public visibility, another owner, trusted status, disabled version checks, or excessive expiration
- **THEN** Kamaru rejects the request or preserves the stricter runtime-governed policy without sharing or trust promotion

### Requirement: Serialized mutation with compatible reads
Executions containing overlay mutations SHALL be serialized per session while compatible read-only executions MAY run concurrently.

#### Scenario: Read-only executions overlap
- **WHEN** two compatible executions perform no session mutation
- **THEN** the scheduler need not serialize them solely because they share a session

### Requirement: Attempt-private provisional overlay visibility
Provisional overlay versions SHALL be visible to later operations only within their owning attempt and SHALL commit under the same fence as execution success.

#### Scenario: Program writes then reads its overlay
- **WHEN** a program asserts a fact and calls `assertions` or exact `reason` later in the same attempt
- **THEN** those operations observe the provisional version while other executions do not

#### Scenario: Attempt becomes stale
- **WHEN** an attempt loses its fence or fails
- **THEN** none of its provisional versions, blank nodes, or derived outputs becomes visible to later turns

### Requirement: Server-minted overlay blank nodes
`mint_blank()` SHALL return a unique server-minted blank-node reference tagged to the current session, attempt, and attempt-private or committed default-overlay identity, and no source label SHALL select or join blank nodes.

#### Scenario: Program asserts about a new blank node
- **WHEN** a program uses a fresh `mint_blank()` reference in valid assertions
- **THEN** the node remains scoped to that overlay and cannot collide with base, other-overlay, or later-attempt nodes

### Requirement: Session-governed overlay lifecycle
Closing a session SHALL prevent new overlay work, and deleting it SHALL tombstone and cascade overlay cleanup without deleting immutable audit history.

#### Scenario: Deleted session overlay is requested
- **WHEN** an ordinary operation names an overlay from a deleted session
- **THEN** no assertions become available and authorized operational inspection sees only retained lifecycle/provenance evidence
