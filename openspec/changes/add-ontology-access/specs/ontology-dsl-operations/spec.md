## ADDED Requirements

### Requirement: Whitelisted snapshot-bound ontology calls
The DSL SHALL expose only registered ontology calls with exact names, arities, types, and graph semantics, resolved against the execution's authorized immutable graph source.

#### Scenario: Entity is resolved
- **WHEN** `entity` receives a valid absolute IRI present in the pinned graph
- **THEN** it returns a typed snapshot-bound entity reference

#### Scenario: Operation is unknown
- **WHEN** source calls an unregistered name, a raw SPARQL operation, or an incorrect arity
- **THEN** static validation rejects it before any graph query or host operation executes

#### Scenario: Snapshot changes administratively
- **WHEN** a program runs after a new default snapshot is selected
- **THEN** its operations continue to use the session's pinned snapshot

#### Scenario: Derived graph is explicitly selected
- **WHEN** a program calls `graph` with an active authorized derived artifact and supplies the resulting typed reference in a graph operation's `graph` option
- **THEN** that operation reads only the exact derived graph, whose authorized artifact metadata preserves its reasoning context, trust, and completeness

### Requirement: Explicit class and property retrieval
`instances`, `values`, and `related` SHALL retrieve explicit class instances, predicate values, and incoming/outgoing neighbors with stable ordering and bounded page results. Instance/neighbor/traversal nodes SHALL represent both named entities and blank nodes; `values` SHALL return `RdfIri` for IRI objects, `RdfLiteral` for literals, and `NodeRef` for blank nodes.

#### Scenario: Direct class instances are requested
- **WHEN** `instances` receives a class IRI
- **THEN** it returns references with explicit `rdf:type` edges to that exact class without silently applying inference

#### Scenario: Incoming related entities are requested
- **WHEN** `related` receives direction `"in"` and a predicate IRI
- **THEN** it returns source nodes with an outgoing edge using that predicate to the supplied subject

#### Scenario: RDF literal is returned
- **WHEN** `values` retrieves a typed or language literal
- **THEN** its result preserves lexical form, datatype, and language in an inert versioned RDF-value representation

### Requirement: Bounded deterministic traversal
`traverse` SHALL explore only supplied predicates and direction, in deterministic order, under effective depth, path, visited-node, row, byte, time, and cancellation limits.

#### Scenario: Traversal reaches a natural boundary
- **WHEN** all reachable selected paths are found within effective limits
- **THEN** the result includes ordered paths and visited count with `complete: true`

#### Scenario: Requested depth excludes deeper paths
- **WHEN** every selected path through the requested `max_depth` is emitted and deeper reachable paths exist
- **THEN** the result has `complete: true` and `truncation: null`, and `visited_count` counts distinct visited nodes including the start

#### Scenario: Traversal reaches a path or visited limit
- **WHEN** exploration stops because its path or visited budget is exhausted
- **THEN** the result explicitly has `complete: false` and a stable truncation reason rather than presenting a complete graph

#### Scenario: Cancellation occurs during traversal
- **WHEN** cancellation is observed between database calls or frontier batches
- **THEN** execution stops without returning partial paths or committing artifacts

### Requirement: Completeness-aware graph pages
Bounded graph calls SHALL return a page object with `items`, `complete`, and an optional opaque `next_cursor` whenever pagination is applicable.

#### Scenario: More matching rows exist
- **WHEN** a graph page reaches its row limit before exhausting matches
- **THEN** it sets `complete: false` and supplies a cursor bound to tenant, graph source, operation, normalized arguments, and index version

#### Scenario: Cursor is forged or reused incorrectly
- **WHEN** a cursor is malformed, altered, expired, or used with a different graph source or arguments
- **THEN** the operation rejects it without returning graph rows

### Requirement: Typed non-forgeable graph references
Entity and graph-node references SHALL be typed runtime values created only by validated operations or authorized decoders and SHALL NOT be constructible by source literals or arbitrary maps.

#### Scenario: Reference crosses graph sources
- **WHEN** an operation attempts to resolve an entity reference against another snapshot or unauthorized derived graph
- **THEN** it returns a stable domain error and performs no cross-source join

#### Scenario: Reference is serialized
- **WHEN** an entity reference appears in a successful API result or versioned artifact
- **THEN** it uses the tagged version `1` representation and resolves later only under the same authorized scope

### Requirement: Pure bounded shaping and aggregation
The DSL SHALL provide registered `filter`, `project`, `pluck`, `unique`, `take`, `sum`, `min`, and `max` operations with strict types, deterministic order, checked integer arithmetic, and resource accounting.

#### Scenario: Rows are filtered and projected
- **WHEN** valid map rows are filtered by equality and projected to declared keys
- **THEN** results preserve input order and contain exactly the selected present fields

#### Scenario: Aggregation receives invalid data
- **WHEN** integer aggregation receives a non-integer element, an invalid empty input, or an overflowing sum
- **THEN** execution returns a stable type/domain/overflow error and no partial aggregate

#### Scenario: Shaping produces excessive output
- **WHEN** a helper would exceed effective row or result-byte limits
- **THEN** execution stops with a resource-limit error instead of allocating the full value

### Requirement: Authorization and audit at every graph operation
Every ontology operation SHALL require the applicable delegated capability and whole-ontology allow, and SHALL record pattern/definition, snapshot, limits, and outcome evidence without exposing unauthorized terms.

#### Scenario: Policy explicitly denies traversal
- **WHEN** a matching explicit deny applies to `ontologies.read`
- **THEN** no traversal query runs and the structured denial is audited

#### Scenario: Named operation has no grant
- **WHEN** an authenticated principal executes a graph operation without an ontology allow
- **THEN** default denial applies even if the ontology UUID and snapshot are valid
