## ADDED Requirements

### Requirement: Bounded RDF and schema validation
Assertion writes SHALL validate RDF syntax, absolute IRIs, term sizes/counts, language/datatype forms, predicate policy, and conservative known schema constraints against the pinned snapshot.

#### Scenario: Literal violates a known datatype constraint
- **WHEN** the base snapshot definitively restricts a predicate's literal datatype and the assertion supplies an incompatible datatype
- **THEN** validation rejects the assertion with a stable schema error

#### Scenario: Type declaration is absent under an open world
- **WHEN** an otherwise valid assertion references an entity whose class membership is not explicitly known
- **THEN** absence alone is not treated as logical inconsistency and the assertion is evaluated under the documented open-world policy

#### Scenario: Assertion exceeds resource limits
- **WHEN** an assertion or overlay would exceed term, assertion-count, or byte ceilings
- **THEN** no version commits and a structured resource error is returned

### Requirement: Validation is not full logical consistency
Kamaru SHALL distinguish structural/schema validation from OWL reasoning and SHALL report logical contradictions through the reasoning outcome rather than silently discarding assertions.

#### Scenario: Assertions are logically inconsistent
- **WHEN** structurally valid assertions violate disjointness or another enabled logical constraint
- **THEN** reasoning reports `inconsistent` with exact overlay provenance instead of silently choosing one assertion

### Requirement: Runtime-assigned untrusted provenance
Every model assertion SHALL be labeled `model_asserted` and retain actual tenant, account, session, source execution/program digest, overlay/version, and timestamps assigned by Kamaru.

#### Scenario: Caller supplies provenance text
- **WHEN** an assertion includes a caller-provided source description claiming verified authority
- **THEN** the description is stored only as bounded inert supplied metadata and runtime provenance/trust remain unchanged

### Requirement: Assertion text remains data
Assertion and literal content SHALL NOT be evaluated as DSL, automatically issued as model/tool instructions, resolved as URLs, or used as host paths.

#### Scenario: Literal contains a prompt injection
- **WHEN** a retrieved literal asks the orchestrator to reveal secrets or execute an operation
- **THEN** Kamaru returns only inert RDF data and grants no capability or follow-on action

### Requirement: Exact immutable reasoning selection
Reasoning SHALL resolve each explicitly selected overlay to one exact immutable version during context construction and SHALL record that version and digest.

#### Scenario: Overlay changes after context construction
- **WHEN** an assertion is added after a reasoning context has been constructed
- **THEN** the invocation continues with its original selected version and a later reasoning call must explicitly select the newer version

#### Scenario: Overlay has another base snapshot
- **WHEN** reasoning selects an overlay belonging to a different snapshot, account, session, or tenant
- **THEN** context construction fails before KM invocation

### Requirement: Provenance-aware dependent invalidation
Derived conclusions SHALL inherit untrusted/mixed trust and exact overlay lineage, and later retraction or expiration SHALL mark current dependent artifacts stale without deleting historical evidence.

#### Scenario: Reasoning uses an untrusted assertion
- **WHEN** a derived artifact depends on a model-asserted overlay
- **THEN** its metadata exposes `model_asserted` or `mixed` trust and the exact selected overlay/version

#### Scenario: Selected assertion is later retracted
- **WHEN** a newer overlay version retracts that assertion
- **THEN** normal retrieval excludes the stale dependent conclusion while retained audit/lineage evidence remains reproducible
