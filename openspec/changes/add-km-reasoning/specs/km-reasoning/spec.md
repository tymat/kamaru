## ADDED Requirements

### Requirement: Single immutable reasoning invocation
Each `reason` execution SHALL construct one versioned immutable bundle containing exact snapshot, zero or one current-session default overlay version, exact rules, enabled semantics, KM/checker identity/configuration, materialization/interchange versions, principal, and effective limits and SHALL invoke one reasoner composition without recursive cross-engine feedback.

#### Scenario: Complete context is constructed
- **WHEN** an authorized reasoning request selects overlays, custom rules, and OWL semantics
- **THEN** the manifest records exact identities/digests and the KM invocation consumes that one bundle

#### Scenario: Input changes after construction
- **WHEN** a newer overlay, rule, or default snapshot appears during reasoning
- **THEN** the running invocation retains its original manifest and result lineage

### Requirement: Supported inference scope
Kamaru SHALL request and validate class inheritance, property inheritance, supported relationship characteristics including inverse/transitive/symmetric behavior, custom rules, and OWL 2 DL semantics required by the selected reasoning configuration.

#### Scenario: Subclass inference is requested
- **WHEN** an entity is an instance of a subclass and class inheritance is enabled
- **THEN** a complete result includes the supported superclass inference with exact reasoning provenance

#### Scenario: Inverse and transitive properties are enabled
- **WHEN** the snapshot declares supported inverse/transitive characteristics and matching explicit relationships
- **THEN** complete reasoning output includes the expected supported inferred relationships without modifying the base snapshot

#### Scenario: Required construct is unsupported
- **WHEN** KM cannot represent or completely reason over a construct in the required enabled scope
- **THEN** Kamaru reports unsupported/incomplete evidence and does not silently drop the construct or substitute another engine

### Requirement: Isolated bounded native KM execution
KM SHALL run as a pinned unprivileged native subprocess/worker with no ambient secrets, other-tenant file access, external network route, shell interpolation, or unbounded CPU, memory, process, file, output, or wall-time use.

#### Scenario: Reasoner attempts unauthorized file access
- **WHEN** a KM input or exploited process attempts to read outside its assigned invocation directories
- **THEN** the sandbox denies it and Kamaru returns a safe failure with no host data disclosure

#### Scenario: Cancellation is requested
- **WHEN** the owning execution is cancelled while KM is running
- **THEN** Kamaru terminates and reaps the KM process group, cancels associated work, removes temporary access, and records `cancelled`

### Requirement: Strict adapter input and output validation
The KM adapter SHALL validate pinned version, bounded canonical input, exact context identity, output size/schema, RDF terms, counts, and available certificates before publishing results.

#### Scenario: Output exceeds its limit
- **WHEN** KM produces more bytes or statements than the effective ceiling
- **THEN** the invocation stops, the execution fails with `reasoner_output_limit`, and no partial active derived artifact or successful incomplete descriptor is published

#### Scenario: Output context does not match
- **WHEN** output refers to another context, has a malformed term, or fails certificate/schema validation
- **THEN** Kamaru rejects it as failed and never returns it as a successful result

### Requirement: Explicit reasoning outcomes
Each `reason` call SHALL report one domain outcome from `complete`, `incomplete`, and `inconsistent` when the enclosing execution succeeds; `failed`, `cancelled`, and `timed_out` SHALL map to execution failure, `execution_cancelled`, and `execution_timed_out` respectively. Incomplete or inconsistent results SHALL NOT be represented as complete or expose a graph source.

#### Scenario: Input ontology is inconsistent
- **WHEN** KM establishes inconsistency under enabled semantics
- **THEN** the result outcome is `inconsistent` and the context and diagnostic evidence are retained

#### Scenario: Reasoner exceeds wall time
- **WHEN** the effective deadline expires before a validated result commits
- **THEN** the execution outcome is `timed_out`, process cleanup occurs, and no active derived result is returned

#### Scenario: Reasoner saturates a supported completeness limit
- **WHEN** KM returns declared, validated, usable but non-exhaustive output within hard byte/triple retention ceilings
- **THEN** the result is `incomplete` with the limit reason, its evidence remains inspectable, and no graph source is exposed

### Requirement: Explicit derived graph artifacts
Reasoning outputs SHALL be stored as separate versioned derived artifacts with exact context, lineage, trust, completeness, and source authorization, and SHALL NOT be merged implicitly into base graph indexes.

#### Scenario: Query selects a derived result
- **WHEN** an authorized program explicitly selects an active, ready, complete normalized reasoning graph as its graph source
- **THEN** ontology operations use that derived graph, and its reasoning context/trust/completeness remain available through the selected graph artifact's authorized metadata

#### Scenario: Base graph is queried after reasoning
- **WHEN** a program queries its original base snapshot without selecting the derived artifact
- **THEN** no inferred statement appears in base query results

### Requirement: Reasoning evidence and production acceptance
KM SHALL be the only production reasoner. Kamaru SHALL audit reasoner/configuration/context/resource/outcome evidence and SHALL gate production KM enablement on applicable W3C, certificate, rule-specific expected-answer/oracle, Konclude differential for mutually supported OWL cases, isolation, lifecycle, and synthetic-enterprise tests. Acceptance failures SHALL block release without reopening that selection or enabling a JVM, production Konclude, or another engine. A maintained KM fork SHALL remain contingent on a demonstrated required defect. Konclude alone SHALL NOT be used as custom-rule acceptance evidence.

#### Scenario: KM and Konclude disagree
- **WHEN** normalized differential results differ on a mutually supported case
- **THEN** the discrepancy blocks acceptance for that case, produces a minimized regression fixture, and is investigated without assuming either engine is correct

#### Scenario: Konclude is used in tests
- **WHEN** the differential suite runs in its container
- **THEN** Konclude remains a test-only native tool and no production code path or JVM dependency is introduced

### Requirement: Complete owned derived-graph read path
`add-km-reasoning` SHALL own normalized derived RDF conversion, finite materialization profile, graph/index readiness, deterministic deduplication/order/cursors/unified traversal, retention, dependency invalidation, and garbage collection. Base-plus-normalized-delta and full merged storage SHALL remain equal candidates under the frozen architecture's first deferred choice until equivalence and performance evidence selects one; neither is preselected.

#### Scenario: Incomplete graph is selected
- **WHEN** an incomplete or inconsistent reasoning output is offered to `graph()`
- **THEN** selection fails while separately authorized evidence inspection and digest-verified evidence export remain available for retained evidence

#### Scenario: Base and delta contain the same statement
- **WHEN** a complete base-plus-delta graph contains duplicate canonical RDF statements
- **THEN** query pages, cursors, and traversal observe one deterministic logical statement regardless of physical representation

#### Scenario: Derived representation is benchmarked
- **WHEN** representative closure sizes are measured
- **THEN** base-plus-delta and full merged representations are compared for equivalence, latency, memory, and storage before a default is selected

### Requirement: Exact complete-context reuse only
Reasoning SHALL remain asynchronous and SHALL have no interactive-latency guarantee. The 1-million-triple baseline and 5-million-triple stress target SHALL be evaluated as post-freeze evidence gates. Fresh reasoning SHALL be the default, and optional reuse SHALL require an exact locally retained complete semantic context and current authorization, returning a new session-local artifact rather than another session's reference.

#### Scenario: Base-only cached result meets an overlay request
- **WHEN** a new semantic context adds an overlay or rule to a cached base-only classification
- **THEN** the base-only result is not reused as an answer

#### Scenario: Retained incremental adapter is evaluated
- **WHEN** retained/incremental KM operation is benchmarked
- **THEN** equivalence against fresh reasoning and separate resource measurements are recorded without claiming interactive latency

### Requirement: Early independent KM acceptance spike
KM-dependent implementation SHALL wait for a pinned-release spike covering exact accepted rules/O-guards, literals/datatypes, recursion/fixpoint, certificates, round trips, concurrency, sandboxing, distribution compliance, required W3C scope, and representative 1M/5M behavior.

#### Scenario: OxidOWL is evaluated
- **WHEN** the optional OxidOWL test-only spike runs
- **THEN** its output is investigative only and does not replace KM acceptance, expected answers, certificates, or custom-rule validation

#### Scenario: KM acceptance fails
- **WHEN** a required KM defect is reproduced
- **THEN** release remains blocked without reopening the production-reasoner selection; a maintained fork is evaluated only for that demonstrated defect, and no preemptive replacement, JVM, or production Konclude substitution occurs
