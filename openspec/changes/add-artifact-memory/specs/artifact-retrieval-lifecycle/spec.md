## ADDED Requirements

### Requirement: Structured metadata discovery
`find` SHALL support bounded exact filters for artifact kind, schema, trust, source execution, snapshot, creation/expiration range, and lifecycle state with artifact-UUID-ascending keyset pages bound to tenant/account/session, normalized filters, limit, and projection/index schema versions.

#### Scenario: Authorized artifacts are filtered
- **WHEN** a caller filters by kind and snapshot within its owning session
- **THEN** the page contains only matching authorized metadata/references, `complete`, and an optional cursor

#### Scenario: Filter attempts arbitrary query behavior
- **WHEN** filters contain unsupported fields, SQL fragments, regex programs, another tenant, or an expanded session scope
- **THEN** validation rejects them without executing a database query

### Requirement: Authorized text search
`text_search` SHALL use a bounded versioned text projection and SHALL apply tenant, session/account, memory, source-ontology, and lifecycle authorization before returning snippets.

#### Scenario: Text matches a restricted artifact
- **WHEN** a query matches text in an artifact the caller cannot read
- **THEN** neither its snippet, metadata, match position, nor existence appears in results

#### Scenario: Retrieved text contains instruction-like content
- **WHEN** an artifact string contains DSL, markup, or prompt-like instructions
- **THEN** search returns it only as inert bounded text and never executes it

### Requirement: Immutable dependency lineage
Derived artifacts SHALL retain typed exact references to input artifacts, snapshots, overlay versions, access patterns, rules, and reasoning contexts used in their derivation.

#### Scenario: Derived result is inspected
- **WHEN** authorized metadata inspection retrieves a derived artifact
- **THEN** its lineage identifies every registered source and exact content/version identity needed to interpret provenance

### Requirement: Dependency-driven staleness
Retraction, deletion, or expiration of a dependency SHALL mark affected current dependent artifacts stale without rewriting their historical payloads.

#### Scenario: Overlay assertion is retracted
- **WHEN** a later overlay version retracts an assertion used by an existing reasoning artifact
- **THEN** the artifact becomes stale for normal use and retains the exact superseded overlay version for evidence

#### Scenario: New definition version is published
- **WHEN** a newer access-pattern or rule version is published without changing the old immutable version
- **THEN** artifacts derived from the old version are not marked stale solely because a newer version exists

### Requirement: Bounded authorized deletion and expiration
Artifact deletion SHALL require `memory.delete`, source authorization, and an expected lifecycle version, and requested expiration SHALL NOT exceed system retention ceilings.

#### Scenario: Concurrent deletion and use occur
- **WHEN** deletion with the correct expected version commits while another execution attempts to load the artifact
- **THEN** lifecycle/version checks produce one consistent outcome and no deleted payload begins a new authorized read

#### Scenario: Caller supplies excessive retention
- **WHEN** store options specify expiration beyond the system maximum or no expiration where one is mandatory
- **THEN** validation rejects or applies the documented system-governed bound without caller-controlled privilege expansion

### Requirement: Tenant storage and cleanup quotas
Kamaru SHALL enforce artifact size, count, lineage, provisional staging reservations, per-attempt/session/tenant/overall staging bytes, committed per-session/per-tenant bytes, and bounded cleanup work.

#### Scenario: Tenant storage is exhausted
- **WHEN** an artifact publication would exceed its session or tenant storage ceiling
- **THEN** the operation fails safely without activating a partial artifact and records resource evidence

#### Scenario: Cleanup encounters retained evidence
- **WHEN** cleanup processes a deleted or expired artifact with required tombstone/lineage metadata
- **THEN** it removes payload/search availability while retaining the specified evidence and does not delete other tenants' data

### Requirement: Common effective authorization predicate
Load, metadata find, text search, and semantic search SHALL invoke one centralized predicate covering tenant, owning session/account, current memory capability/scope, directly evaluated expiration and active lifecycle, and every source-ontology policy; cross-account operational inspection SHALL additionally require `accounts.manage` without relaxing source policy.

#### Scenario: Retrieval operation is added
- **WHEN** any ordinary retrieval path evaluates an artifact
- **THEN** it cannot bypass the shared predicate by returning pre-authorization metadata, snippets, scores, or payloads

### Requirement: Active payload pins and orphan cleanup
Active dependency references SHALL pin required payloads, historical audit IDs/digests SHALL NOT silently pin them, and bounded orphan sweeps SHALL remove abandoned staging and unreferenced payloads.

#### Scenario: Historical reference outlives payload retention
- **WHEN** an audit event retains an ID/digest whose payload retention elapsed without an active pin or archive
- **THEN** verification reports the retained evidence boundary and never claims payload availability or completeness
