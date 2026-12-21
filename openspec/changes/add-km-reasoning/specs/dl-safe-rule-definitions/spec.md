## ADDED Requirements

### Requirement: Separate immutable rule publication
Custom reasoning rules SHALL be tenant/ontology scoped, normalized-name/positive-version identified, source-digest identified, immutable after publication, and publishable only with `definitions.publish` and matching ontology policy.

#### Scenario: Administrator publishes a valid rule
- **WHEN** an authorized ontology publisher submits a rule satisfying the supported grammar and safety checks
- **THEN** Kamaru stores its validated AST, server-assigned definition UUID, exact source digest/version, and publication audit evidence

#### Scenario: Execution principal attempts publication
- **WHEN** an orchestrator with `reasoning.execute` but without `definitions.publish` submits a shared rule
- **THEN** publication is denied and no rule version becomes available

#### Scenario: Existing rule is revised
- **WHEN** an administrator changes a published rule
- **THEN** publication requires a new version and the earlier source/AST remains immutable

### Requirement: Exact named-individual rule grammar
Rules SHALL use the exact pinned conjunction grammar for `fact` body/head atoms and `named(?variable)` O-guards, constant absolute predicate IRIs, named-individual variables only in subject/object positions, and only pinned ground literal/data-property forms.

#### Scenario: Valid relationship rule is validated
- **WHEN** a rule infers a constant-predicate fact from positive body atoms with an explicit O-guard for every variable and all head variables bound in body facts
- **THEN** its AST preserves term/order/source-location information and passes the conservative safety check

#### Scenario: Unsupported logical construct is used
- **WHEN** a rule contains negation, disjunction, predicate variables, existentials, blank-node creation, aggregation, arithmetic, built-ins, or dynamic IRIs
- **THEN** publication validation rejects it with a stable error and source location

### Requirement: Provable DL-safety restriction
Every variable SHALL have a named-individual O-guard and occur in a positive body fact, every head variable SHALL occur in the body, no variable SHALL denote a literal, and the validator SHALL reject any rule it cannot prove safe under the pinned accepted criterion.

#### Scenario: Head variable is unbound
- **WHEN** a head contains a variable absent from the body
- **THEN** validation rejects the rule before publication

#### Scenario: Variable occurs only in a non-binding position
- **WHEN** a variable lacks its named-individual O-guard or positive body-fact binding even though ordinary Datalog variable safety might otherwise appear satisfied
- **THEN** validation rejects it rather than claiming DL safety

### Requirement: Deterministic bounded rule compilation
Rule compilation SHALL produce a deterministic versioned KM-supported representation or reject unsupported constructs without silently dropping them.

#### Scenario: Rule contains an unsupported KM construct
- **WHEN** a validated DSL rule cannot be represented by the pinned KM adapter within required reasoning scope
- **THEN** isolated-rule compilation/publication fails explicitly and no approximate rule is substituted

### Requirement: Exact rule selection and provenance
Reasoning SHALL include only explicitly selected exact rule name/version pairs, and derived artifacts/audit SHALL retain their source and AST digests.

#### Scenario: New rule version is published
- **WHEN** a reasoning context selects the prior rule version after a newer version exists
- **THEN** the invocation uses exactly the selected prior version and records its digest

### Requirement: Rule authority cannot expand execution authority
Rule publication or selection SHALL NOT grant query, memory, policy, snapshot, or administrative capabilities beyond the caller's delegated authority.

#### Scenario: Caller lacks reasoning permission
- **WHEN** a caller has ontology read access but lacks `reasoning.execute`
- **THEN** it cannot invoke a published rule even if that rule was published by an administrator

### Requirement: KM-native finite recursion and body matching
Accepted recursive rule sets SHALL use KM-native same-invocation finite fixpoint and explicit-plus-KM-derived body matching only where proved by the pinned profile; Kamaru SHALL NOT implement a separate fixpoint loop or silently omit unsupported atoms.

#### Scenario: Accepted recursive rule reaches fixpoint
- **WHEN** an accepted recursive set derives new body matches during the same KM invocation
- **THEN** KM computes the finite fixpoint and Kamaru records exact rule/context evidence without invoking another reasoning pass

#### Scenario: Recursive or matching form is not accepted
- **WHEN** the pinned KM profile cannot completely support the exact selected set's cross-rule recursion or explicit-plus-derived matching
- **THEN** reasoning-context construction fails with `rule_compilation_failed` before KM invocation; immutable isolated-rule publications remain unchanged and no atom is dropped, reordered, or approximated
