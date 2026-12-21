## ADDED Requirements

### Requirement: Snapshot-scoped explicit graph indexes
PostgreSQL graph indexes SHALL represent only explicit RDF graph terms and triples for one ready snapshot, with tenant and snapshot included in ownership and reference keys.

#### Scenario: Same blank-node label occurs in two snapshots
- **WHEN** two snapshots contain blank nodes with the same source label
- **THEN** their internal node identities remain snapshot-scoped and cannot join accidentally

#### Scenario: Graph is queried before inference
- **WHEN** a base snapshot contains a subclass declaration but no explicit inferred type triple
- **THEN** graph indexing returns only explicit statements and does not materialize inferred statements

### Requirement: Deterministic RDF term representation
Graph indexing SHALL preserve IRI, blank-node, and literal distinctions, including exact literal lexical value, datatype, and language tag, using versioned deterministic term encodings.

#### Scenario: Literals differ only in datatype
- **WHEN** two literals have the same lexical form but different datatypes
- **THEN** their term identities remain distinct and graph reads preserve both datatypes

#### Scenario: Literal looks like a number
- **WHEN** an RDF literal has a numeric datatype
- **THEN** indexing preserves its RDF lexical representation and does not coerce it to an unbounded host number

### Requirement: Bounded internal graph read contract
The graph reader SHALL support term lookup, bounded triple-pattern matching, incoming and outgoing neighbors, and class/parent lookups for an exact ready snapshot under explicit row, depth, and time limits.

#### Scenario: Neighbor read exceeds row limit
- **WHEN** a bounded neighbor operation would return more rows than its effective limit
- **THEN** it returns a structured truncation/limit outcome rather than an unbounded complete result

#### Scenario: Snapshot is not ready
- **WHEN** a graph read names a processing, failed, or nonexistent snapshot
- **THEN** the reader rejects it without exposing partial index data

### Requirement: Stable cursor pagination
Multi-page graph reads SHALL use deterministic term ordering and opaque keyset cursors bound to tenant, snapshot, normalized pattern, and index schema version.

#### Scenario: Valid next page is requested
- **WHEN** a caller supplies an unexpired cursor with the same tenant, snapshot, pattern, and limits
- **THEN** the next page continues in stable order without duplicate or skipped rows

#### Scenario: Cursor is reused with another query
- **WHEN** a cursor is supplied for a different snapshot, tenant, or normalized pattern
- **THEN** the reader rejects it with a structured invalid-cursor error

### Requirement: Index completeness before publication
A snapshot SHALL become ready only after all explicit triples and terms are indexed transactionally or through a verifiable equivalent process.

#### Scenario: Index build is interrupted
- **WHEN** indexing fails or is cancelled partway through
- **THEN** the snapshot cannot become ready and no partial index is presented as complete

#### Scenario: Ready snapshot is checked
- **WHEN** a ready snapshot's metadata and graph index are compared
- **THEN** its recorded triple count equals the number of indexed explicit triples

### Requirement: Benchmarked graph access paths
The implementation SHALL provide measured indexes for subject-led, predicate-led, and object-led lookups and SHALL verify query plans at the agreed baseline and stress scales.

#### Scenario: Baseline graph is loaded
- **WHEN** the documented 1-million-triple benchmark snapshot is indexed
- **THEN** recorded query plans use the intended access paths and measurements include hardware, configuration, and schema versions
