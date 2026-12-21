## Context

The DSL parser, AST, and pure evaluator are fixed by the bootstrap change. Ontology operations extend the operation registry, not the host language. The graph reader supplies snapshot-pinned explicit RDF access, and authorization supplies ontology-level capability decisions.

## Goals / Non-Goals

**Goals:**

- Add useful, bounded ontology query and traversal with concise model-facing operations.
- Preserve RDF term fidelity at the DSL/JSON boundary without raw triple programming.
- Add pure collection shaping and integer aggregation.
- Publish immutable access-pattern versions separately from execution programs.

**Non-Goals:**

- SPARQL endpoints, raw triple mutation, general-purpose functions, or arbitrary host callbacks.
- Inference or OWL reasoning within the base graph reader.
- Fine-grained entity/property ACLs or pattern-defined privilege expansion.
- Nested access-pattern calls, dynamic pattern names, or unbounded graph walks.

## Decisions

### 1. Add versioned registered operation contracts

Extend the data-only AST with no executable host terms. Each whitelisted call has an exact name, arity, accepted runtime types, required capability, deterministic result shape, and resource-accounting contract. Unknown names and arities fail static validation. Calls resolve against the execution context's immutable snapshot, delegated principal, graph source, limits, cancellation context, and audit recorder; no ambient global snapshot is consulted.

Initial ontology calls are:

| Call | Result and semantics |
| --- | --- |
| `entity(iri)` / `entity(iri, options)` | Snapshot-bound reference for a valid absolute IRI present in the base or explicitly selected graph |
| `graph(artifact_reference)` | Authorized typed reference to an active derived graph artifact and its exact reasoning context |
| `instances(class_iri, options)` | Ordered entity/node references with explicit `rdf:type` matching the exact class |
| `values(subject, predicate_iri, options)` | Ordered RDF values for outgoing predicate edges |
| `related(subject, predicate_iri, direction, options)` | Ordered incoming or outgoing entity/node references for one predicate |
| `traverse(start, predicate_iris, options)` | Ordered paths through selected directed edges with bounded breadth/depth |

`options` is a string-keyed map; unsupported keys are rejected. `instances`, `values`, and `related` accept `limit` and optional opaque `cursor`. `related.direction` is exactly `"out"` or `"in"`. `traverse` options are `max_depth`, `max_paths`, `max_visited`, and `direction`; all are governed by lower system ceilings. Graph calls also accept an optional typed `graph` reference produced by `graph(artifact_reference)`. A path is a map with parallel `nodes` and `predicates` lists, with `length(nodes) == length(predicates) + 1`. Repeated nodes are allowed across paths, but traversal deduplicates `(node, depth, predicate-set)` frontier work and enforces global visited/path budgets.

These calls initially read the session base snapshot unless a derived graph is explicitly selected through `graph`. Reasoning results are never silently merged into the base source. Exact operation signatures, options, page/traversal shapes, typed values, and pattern parameter schemas are fixed in `contracts/ontology-dsl-v1.md`.

### 2. Use typed, snapshot-bound references and RDF values

Entity references are distinct DSL runtime values, not user-forgeable maps. They contain an opaque UUID, snapshot identity, and canonical IRI digest; the server resolves them only within the authorized execution's graph source. Their JSON representation is a tagged object:

```json
{"$kamaru": "entity", "v": 1, "id": "opaque-uuid"}
```

RDF literal values returned by `values` use tagged objects with `v`, lexical `value`, optional `datatype`, and optional `language`; IRI objects return `RdfIri`, and blank nodes return `NodeRef`. `related`, `instances`, and traversal node lists use `EntityRef | NodeRef`. The API never turns an arbitrary numeric RDF literal into a DSL integer. Literal data is inert and cannot become source, instruction, file path, or URL fetch request.

References have meaningful structural identity only within their snapshot and tenant. Comparison of references from different graph sources returns a stable domain error rather than accidentally comparing or joining them. A reference cannot be manufactured through source literals or map syntax; only validated operations and later artifact decoding create them.

### 3. Add pure data-shaping helpers

Register these pure operations for execution and definition programs:

- `filter(list, key, value)` returns elements that are string-keyed maps whose field equals the supplied scalar/reference value.
- `project(list, keys)` returns a list of maps containing exactly `keys`; missing fields produce a stable error.
- `pluck(list, key)` returns the field values from maps and rejects missing fields.
- `unique(list)` removes structurally duplicate values while preserving first occurrence order.
- `take(list, count)` returns at most the first nonnegative integer `count` items, governed by row limits.
- `sum(list)`, `min(list)`, and `max(list)` operate on nonempty lists of signed 64-bit integers (`sum` also accepts an empty list and returns zero). Arithmetic remains checked.

These helpers have no callbacks or dynamic expressions; `foreach` provides mapping and `if` supplies per-item choice. Every operation consumes evaluation steps and accounts input/output rows and allocated result bytes. No sorting helper is introduced because graph operations already specify stable order.

### 4. Make limits part of each operation result

Graph page calls always return the specified page map; `items` contains the bounded result list. A page with no next cursor and all matching rows read has `complete: true`. No truncated list is presented as a complete answer.

`traverse` returns a map with `paths`, `visited_count`, `complete`, and a stable truncation reason when path/visited limits stop exploration. Completeness covers every selected path through the requested `max_depth`; deeper paths are out of scope and do not make the result incomplete. `visited_count` counts distinct visited nodes including the start. Exceeding system resource ceilings produces a limit error. Operations check cancellation before/after database calls and between frontier batches, and do not expose partial values after error or cancellation.

Effective limits include graph rows, depth, visited nodes, output rows, response bytes, evaluation steps, and wall time. `max_result_rows` uses the core contract's recursive materialized-value accounting and `max_response_bytes` is independently enforced before final serialization and any side-effect activation; exceeding either returns `result_too_large`. Static validation rejects literal options above system ceilings when known; runtime checks handle dynamic values.

### 5. Publish immutable, parameterized access patterns

An access-pattern definition envelope contains a server-assigned opaque definition UUID, tenant, ontology UUID, normalized name, positive integer version, human-readable description, JSON-schema-like parameter schema, DSL source, source digest, DSL/AST version, creation identity, and timestamps. The name is unique per ontology and version; a published version is immutable.

The program uses ordinary `let`/final `return` grammar with a predefined `params` string-keyed map, available only for definition validation/publication. Parameters use the contract's `string`, `integer`, `boolean`, `list`, and `map` shapes; absolute IRIs use a string schema with `format:"iri"` followed by the registered `entity`/`rdf_iri` typed conversion, not a separate `entity_iri` parameter type. Schemas reject additional arguments by default. Definition programs may call registered pure and base-graph operations but not `pattern`, `graph`, reasoning, memory mutation, host functions, or dynamic code. Their graph operations always use the caller session's base snapshot; derived graph selection is excluded. `params` cannot be shadowed.

Execution uses `pattern(name, version, arguments)`, where `name` is a literal normalized name and `version` is a positive literal integer, enabling static definition lookup and authorization. A named pattern executes in a fresh lexical scope with validated immutable arguments, its exact published AST, the caller's snapshot and principal, and the same cumulative execution budgets. It cannot call another pattern in the initial release. Its result is an ordinary DSL value subject to result limits.

Publishing requires `definitions.publish`; execution requires `ontologies.read` and any operation capabilities used by the exact pattern. The pattern must belong to the caller session's ontology. A published pattern cannot select another tenant, snapshot, principal, or broader policy. Publishing audits source digest and version; execution audits pattern name/version and digest rather than hiding the operation's provenance.

### 6. Test a common language and authorization boundary

Add parser/validator/executor conformance fixtures for every call, invalid arities/options/types, reference serialization, limit accounting, pages, traversal order, and cancellation. Reuse the bootstrap parser and integer rules. Test all graph operations with allow, deny, default deny, token restrictions, cross-tenant snapshots, forged references, missing patterns, stale versions, and patterns attempting privilege expansion.

## Risks / Trade-offs

- **A fixed DSL cannot cover every graph query** → Published patterns provide composable vetted access without arbitrary SPARQL.
- **Page maps are more verbose than plain lists** → Explicit completeness prevents silent truncation.
- **Typed references add serialization logic** → This prevents reference forgery and accidental cross-snapshot joins.
- **Large traversals can overwhelm PostgreSQL or memory** → Enforce depth, visited, path, byte, row, time, and cancellation limits together.
- **Pattern publication introduces trusted-code risk** → Restrict the same AST and operations, require separate authority, version definitions, and audit digests.

## Migration Plan

Extend the active operation registry and value codec with explicit versions. Existing pure programs remain valid. Later reasoning registers derived graph sources; later memory registers artifact operations without changing base ontology semantics.

## Open Questions

No scope questions remain. Concrete query batching and benchmarked limit values are implementation concerns. Any additional operation requires its own reviewed capability change.
