## Why

The initial pure DSL cannot yet demonstrate Kamaru's core ontology value. This change adds controlled query, retrieval, bounded traversal, result shaping, and administrator-published access patterns while preserving snapshot pinning and delegated authorization.

## What Changes

- Extend the DSL validator and executor with whitelisted ontology lookup, class-instance, property-value, and graph-traversal operations.
- Add bounded structured-data helpers for filtering, projection, uniqueness, slicing, and integer aggregation.
- Add snapshot-bound entity references and ontology-shaped values rather than raw SPARQL or triple manipulation.
- Add immutable administrator-published access-pattern versions with explicit parameter schemas.
- Apply whole-ontology policy and system limits to every operation and record graph access evidence.

## Capabilities

### New Capabilities

- `ontology-dsl-operations`: Authorized, bounded, snapshot-pinned ontology query, traversal, and result-shaping DSL operations.
- `published-access-patterns`: Versioned administrator-published DSL access patterns with validated parameters and non-expanding authority.

### Modified Capabilities

None. The bootstrap DSL remains active; this change registers additional operations and value contracts for the initial release.

## Impact

Extends DSL validation/execution, adds graph-operation and definition-publication modules, migrations, conformance fixtures, and authorization/limit tests. Depends on `bootstrap-core-runtime`, `add-tenant-identity-access`, and `add-ontology-snapshots`; consumes the structured-audit producer contract and the execution context contract from `add-execution-api` during their respective integrations. Its graph and definition behavior can therefore be developed in parallel with `add-structured-audit`, with final audit integration after that contract is complete. Does not add reasoning, mutable ontologies, or arbitrary SPARQL.
