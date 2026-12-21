## ADDED Requirements

### Requirement: Separate definition-publication authority
Only a principal with `definitions.publish` and matching ontology policy SHALL publish access patterns; model execution authority SHALL NOT imply publication authority.

#### Scenario: Executor attempts publication
- **WHEN** an orchestrator with execution and ontology-read grants submits an access-pattern definition for publication
- **THEN** publication is denied and audited even though its ordinary execution programs remain permitted

### Requirement: Immutable versioned definitions
Each access pattern SHALL have a server-assigned opaque UUID, tenant, ontology, normalized name, positive version, parameter schema, DSL/AST version, source digest, description, and publication provenance, and a published version SHALL be immutable.

#### Scenario: Definition is revised
- **WHEN** an administrator publishes changed source under the same pattern name
- **THEN** Kamaru requires a new version and retains the prior version for reproducibility

#### Scenario: Duplicate version is published
- **WHEN** publication attempts to replace or reuse an existing ontology/name/version identity
- **THEN** Kamaru rejects the conflicting publication without changing the earlier AST

### Requirement: Validated explicit parameters
Access patterns SHALL declare accepted argument names, types, requiredness, and additional-argument behavior, and Kamaru SHALL validate all supplied arguments before execution.

#### Scenario: Valid arguments are supplied
- **WHEN** a call supplies exactly the declared `params` values with valid scalar or structured shapes
- **THEN** the pattern executes with those immutable values in a fresh lexical scope

#### Scenario: Arguments do not match the schema
- **WHEN** required arguments are missing, additional arguments are supplied, or a value has the wrong type
- **THEN** validation rejects the call before ontology access occurs

### Requirement: Statically resolved exact pattern versions
Execution SHALL invoke access patterns through `pattern(name, version, arguments)` with literal normalized name and positive literal version.

#### Scenario: Exact pattern version is invoked
- **WHEN** a program calls an existing authorized pattern version with valid arguments
- **THEN** Kamaru runs that exact validated AST against the caller's pinned snapshot and delegated authority

#### Scenario: Dynamic or missing version is requested
- **WHEN** the name/version is dynamic, unknown, unpublished, or belongs to another ontology
- **THEN** static or pre-execution validation rejects it without silently selecting the latest version

### Requirement: Restricted definition programs
Definition programs SHALL use the ordinary restricted DSL and registered pure/base-graph operations against the caller session's base snapshot and SHALL NOT call another pattern, call `graph` or select a derived source, perform reasoning or memory mutation, define functions, or invoke host capabilities.

#### Scenario: Nested pattern is defined
- **WHEN** a definition contains `pattern` or another unapproved definition-time operation
- **THEN** publication validation rejects it with source location and no executable definition is stored

#### Scenario: Params variable is shadowed
- **WHEN** a definition declares a local or loop variable named `params`
- **THEN** validation rejects it according to the DSL's no-shadowing rule

### Requirement: Non-expanding caller authority and cumulative budgets
Pattern execution SHALL use the caller's tenant, principal, graph source, policy, and cumulative execution limits and SHALL NOT broaden any of them.

#### Scenario: Published program uses an unauthorized operation
- **WHEN** a pattern valid for its publisher is invoked by a caller lacking a required capability
- **THEN** the caller is denied before execution and the pattern grants no inherited publisher authority

#### Scenario: Pattern consumes caller budget
- **WHEN** a pattern performs multiple graph pages or loops
- **THEN** all steps, iterations, rows, bytes, and time count toward the caller's single execution budgets

### Requirement: Versioned definition audit evidence
Publication and invocation SHALL record the exact pattern name, version, ontology, source digest, actor/delegation, and outcome.

#### Scenario: Pattern invocation completes
- **WHEN** a named pattern returns a shaped result
- **THEN** the execution audit lineage identifies the immutable definition version and digest without storing unnecessary full source or raw intermediate rows
