# Ontology and Access-Pattern DSL Contract, Version 1

**Status:** Normative supporting contract for `ontology-dsl-operations` and `published-access-patterns`; pre-implementation

This extends the [Core DSL Contract](../../bootstrap-core-runtime/contracts/dsl-core-v1.md). All calls consume steps and effective row/byte/time budgets. Unknown options, wrong types, and invalid arity fail before graph access.

## 1. Typed graph values

Entity references are server-issued and snapshot/graph-source bound:

```json
{"$kamaru":"entity","v":1,"id":"018f4b52-2f31-7c5a-a810-9b39f0f1a001"}
```

The server-side record also contains tenant, graph-source, snapshot, and canonical IRI identity. The opaque UUID is not an IRI encoding and grants no access. RDF values returned by property access are:

```json
{"$kamaru":"rdf_iri","v":1,"value":"https://example/entity/1"}
```

```json
{"$kamaru":"rdf_literal","v":1,"value":"001","datatype":"https://www.w3.org/2001/XMLSchema#integer"}
```

A language literal uses `language` instead of `datatype`:

```json
{"$kamaru":"rdf_literal","v":1,"value":"hello","language":"en"}
```

The literal representation has no both-datatype-and-language form. Plain RDF literals use neither field. Numeric-looking lexical forms remain strings. Blank nodes return server-issued graph-node references with `$kamaru:"node"` and the same fields/scope rules as entity references; their IDs cannot join across snapshots.

A derived graph source is selected explicitly:

```text
let derived = graph(reasoning_artifact);
let people = instances("https://example/Person", {"graph": derived, "limit": 20});
return people;
```

`graph` returns `{"$kamaru":"graph","v":1,"id":"opaque-uuid"}` after checking that the artifact is an active authorized `subgraph` or an active, ready, `complete` reasoning graph. Incomplete/inconsistent outputs remain evidence and cannot be selected as ordinary graph sources. The server binds the graph reference to its exact artifact, snapshot, reasoning context, trust, and completeness. A `GraphRef` cannot be made from a map literal or another session's artifact.

## 2. Graph operations

`options` is always a string-keyed map. Omitting `graph` selects the session's base snapshot. `graph` accepts a typed graph reference. No option accepts a tenant, account, snapshot override, raw query, filesystem path, or provider/model override.

| Call | Exact result |
| --- | --- |
| `entity(iri)` | `EntityRef` in the base snapshot; shorthand for the two-argument form with empty options |
| `entity(iri, options)` | `EntityRef` for an absolute IRI present in the selected graph |
| `graph(artifact_reference)` | Authorized `GraphRef` for an active derived graph artifact |
| `instances(class_iri, options)` | `Page` of `EntityRef \| NodeRef` having explicit `rdf:type` to the exact class in the selected graph |
| `values(subject, predicate_iri, options)` | `Page` of `RdfIri \| RdfLiteral \| NodeRef` on outgoing edges; IRI objects are `RdfIri`, not `EntityRef` |
| `related(subject, predicate_iri, direction, options)` | `Page` of `EntityRef \| NodeRef`; direction is exactly `"out"` or `"in"` |
| `traverse(start, predicate_iris, options)` | `TraversalResult` over selected directed edges |

`subject` and `start` must be typed entity/node references belonging to the selected graph. `class_iri`, `predicate_iri`, and every member of `predicate_iris` must be valid absolute IRI strings. An empty predicate list is rejected for traversal.

### 2.1 Page operations

`instances`, `values`, and `related` accept:

| Option | Type | Meaning |
| --- | --- | --- |
| `limit` | Positive integer | Requested maximum rows; cannot exceed the effective system ceiling |
| `cursor` | Opaque cursor string | Continue the same normalized operation/arguments/graph |
| `graph` | `GraphRef` | Explicit derived source; base snapshot when absent |

The exact page map is:

```text
{
  "items": [value, ...],
  "complete": true_or_false,
  "next_cursor": opaque_cursor_or_null
}
```

`complete` is true only when the normalized result has been exhausted within the current query. `next_cursor` is null when complete and non-null when more rows can be requested. A resource failure or cancellation is an error, not a successfully truncated page.

Ordering uses the graph reader's deterministic term order: subject, predicate, object for subject-led queries; predicate, object, subject for predicate-led queries; object, predicate, subject for object-led queries. RDF term order is IRI before blank node before literal, then canonical datatype/language/lexical encoding. Cursor payloads are authenticated, opaque, and bound to tenant, session, graph/artifact, snapshot, operation, normalized arguments, and index schema.

### 2.2 Traversal

`traverse` accepts:

| Option | Type | Required/default behavior |
| --- | --- | --- |
| `max_depth` | Nonnegative integer | Required; zero returns the start path only |
| `max_paths` | Positive integer | Required; cannot exceed system ceiling |
| `max_visited` | Positive integer | Required; cannot exceed system ceiling |
| `direction` | `"out"` or `"in"` | Required |
| `graph` | `GraphRef` | Optional derived source |

A path is a map, not an ambiguous flat list:

```text
{
  "nodes": [start_entity_or_node, next_entity_or_node, ...],
  "predicates": [predicate_iri, ...]
}
```

`length(nodes) == length(predicates) + 1`. Paths are ordered by depth, then deterministic node/predicate term order. Frontier work is deduplicated by `(node_identity, depth, direction, normalized_predicate_set)`. Cycles do not cause unbounded exploration.

The exact result is:

```text
{
  "paths": [path, ...],
  "visited_count": integer,
  "complete": true_or_false,
  "truncation": null_or_"max_paths" | "max_visited"
}
```

`complete:true` means every selected path through the requested `max_depth` was produced without path/visited truncation; deeper out-of-scope paths do not affect completeness and produce `truncation:null`. `complete:false` with `truncation:"max_paths"` or `"max_visited"` reports truncation inside the requested scope. The explicit `max_depth` request already records the depth boundary, so there is no `max_depth` truncation outcome. Exceeding system resource/time/byte ceilings returns a limit error rather than this normal traversal result.

`visited_count` is the number of distinct node identities visited, including the start node. `max_visited` is checked before visiting a new distinct node; repeated frontier entries do not increment the count.

## 3. Pure collection helpers

| Call | Strict behavior |
| --- | --- |
| `filter(list, key, value)` | Every element must be a string-keyed map containing `key`; retain elements whose field is structurally equal to `value`, preserving order |
| `project(list, keys)` | `keys` is a list of unique strings; every list element must be a map containing every key; return exactly those key/value pairs in input order |
| `pluck(list, key)` | Every element must be a map containing `key`; return field values in order |
| `unique(list)` | Retain the first occurrence of each structurally equal valid value; cross-source invalid comparisons are errors |
| `take(list, count)` | `count` is a nonnegative integer; return the first `min(count, length(list))` elements subject to row/byte limits |
| `sum(list)` | Every element must be a signed integer; empty list returns zero; checked overflow |
| `min(list)` / `max(list)` | Nonempty list of signed integers; otherwise a type/domain error |

Map output keys use the requested `keys` order for display, but canonical serialization sorts keys. Helpers never accept callbacks or field-name expressions that evaluate source. Each helper accounts its examined input rows and allocated output rows/bytes, even when it returns early.

## 4. Access-pattern definition envelope and invocation

A definition is transported and stored with these required fields:

```text
{
  "ontology_id": uuid,
  "name": "crm.account-summary",
  "version": positive_integer,
  "description": bounded_string,
  "parameter_schema": parameter_schema_object,
  "source": dsl_source_string,
  "dsl_version": 1,
  "ast_version": 1
}
```

The stored publication record has a server-assigned opaque `id` UUID used by artifact lineage and dashboard routes; it is not client supplied. Tenant, publisher, creation time, source digest, and publication audit identity are also assigned by the server. Names match `[a-z][a-z0-9]*([._-][a-z0-9]+)*` and have a bounded length. The tuple `(tenant_id, ontology_id, name, version)` is unique and immutable.

The parameter schema is a bounded JSON-compatible object:

```text
{
  "additionalProperties": false,
  "required": ["account_id", "include_closed"],
  "properties": {
    "account_id": {"type": "string", "format": "iri"},
    "include_closed": {"type": "boolean"},
    "limit": {"type": "integer", "minimum": 1},
    "labels": {"type": "list", "items": {"type": "string"}},
    "options": {"type": "map", "additionalProperties": false,
      "properties": {"locale": {"type": "string"}}}
  }
}
```

Supported parameter types are `string`, `integer`, `boolean`, `list`, and `map`. `format:"iri"` validates an absolute IRI but still passes a string; `entity` or `rdf_iri` performs the typed conversion. List schemas require `items`; map schemas use `properties` and `additionalProperties` with the same recursive subset. `null`, union types, arbitrary JSON-Schema evaluation, regex patterns, remote references, and executable defaults are unsupported. Missing required/additional arguments and wrong types fail before pattern execution.

Definition source has a predefined `params` map and ordinary final `return`. It may use pure and graph operations, but not `pattern`, `graph`, `reason`, `store`, assertion operations, provider operations, host calls, or model-defined functions. Definition graph operations always use the caller session's base snapshot; derived graph selection is excluded.

Execution calls an exact immutable version:

```text
let result = pattern("crm.account-summary", 1, {
  "account_id": "https://example/account/1",
  "include_closed": false
});
return result;
```

The name and version must be literals for static lookup. Evaluation creates a fresh lexical scope, validates/copies immutable arguments, authorizes every operation against the caller, and shares all parent budgets/cancellation. It cannot inherit the publisher's authority or select another snapshot.

## 5. Stable operation errors

In addition to core errors, this contract uses `invalid_option`, `invalid_cursor`, `graph_source_mismatch`, `entity_not_found`, `row_limit`, `traversal_limit`, `result_too_large`, `pattern_not_found`, `pattern_version_conflict`, `parameter_validation_failed`, `nested_pattern_not_supported`, and `definition_not_publishable`. Public details identify safe argument/option/source locations, not restricted RDF terms or cross-tenant resource existence.
