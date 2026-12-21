## 1. Registered DSL operations and values

- [ ] 1.1 Implement versioned operation registration with exact arity/type/capability/resource contracts using the bootstrap data-only AST and validator.
- [ ] 1.2 Implement typed snapshot-bound entity/node references, RDF-value representations, and versioned serialization with forgery/cross-source rejection.
- [ ] 1.3 Implement `entity`, `instances`, `values`, and `related` using explicit-only base reads or active, ready, `complete` KM-owned derived graph sources, bounded graph-reader pages, and deterministic deduplicated order.
- [ ] 1.4 Add completeness-aware page objects and graph-source/argument-bound cursor validation.

## 2. Traversal and shaping

- [ ] 2.1 Implement bounded deterministic `traverse` with selected predicates/direction, depth/path/visited budgets, deduplicated frontier work, and explicit completeness.
- [ ] 2.2 Implement pure `filter`, `project`, `pluck`, `unique`, `take`, `sum`, `min`, and `max` with strict types and checked integer arithmetic.
- [ ] 2.3 Enforce central result-row/response-byte limits during value construction and final serialization before side-effect activation with stable `result_too_large`; account for steps, iterations, depth, and wall time and support cancellation around database/frontier work.
- [ ] 2.4 Add conformance fixtures for call grammar, reference/value fidelity, order, pagination, truncation, strict errors, limits, and cancellation.

## 3. Published access patterns

- [ ] 3.1 Implement immutable access-pattern definition envelopes, parameter schemas, source digests, publication authorization, and version migrations.
- [ ] 3.2 Extend static validation for the predefined `params` scope, exact literal `pattern(name, version, arguments)` resolution, and restricted definition operations.
- [ ] 3.3 Implement isolated pattern evaluation with validated arguments, caller authority/snapshot, cumulative budgets, and no nested pattern calls.
- [ ] 3.4 Add publication/invocation audit evidence and tests for immutable revisions, invalid arguments, dynamic names, nested calls, privilege expansion, and resource exhaustion.

## 4. Integration and handoff

- [ ] 4.1 Integrate operation capabilities and graph access with delegated authorization, snapshot pinning, execution cancellation, and structured audit.
- [ ] 4.2 Add allow/deny/default-deny, token-scope, cross-tenant, forged-reference, active/ready/complete derived-source selection and incomplete/inconsistent rejection, central result-limit, and restricted-pattern adversarial tests.
- [ ] 4.3 Document the exact operation/value grammar and graph-source extension contract for reasoning and memory contributors.
- [ ] 4.4 Run all checks in Docker, audit every scenario, and strictly validate this change without adding SPARQL, inference, or ontology mutation.
