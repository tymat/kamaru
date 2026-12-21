# DL-Safe Rules and KM Reasoning Contract, Version 1

**Status:** Normative supporting contract for `dl-safe-rule-definitions` and `km-reasoning`; pre-implementation

This contract fixes the rule source grammar, publication envelope, `reason` options/result, and reasoning manifest. It does not assert an untested KM capability; pinned adapter fixtures and acceptance tests remain release gates.

## 1. Rule source grammar

Rules reuse DSL strings, comments, whitespace, absolute IRI validation, and RDF constructor rules. Rule source is not an execution program and has no `let` or `return`.

```ebnf
rule_source     = "rule", string, "when", body, "then", head, "end", EOF ;
body            = body_atom, { "and", body_atom } ;
body_atom       = fact_atom | named_guard ;
named_guard     = "named", "(", variable, ")" ;
head            = fact_atom, { "and", fact_atom } ;
fact_atom       = "fact", "(", term, ",", predicate, ",", term, ")" ;
term            = variable | rdf_iri_term | rdf_literal_term ;
variable        = "?", identifier ;
predicate       = string ;
rdf_iri_term    = "rdf_iri", "(", string, ")" ;
rdf_literal_term
                = "rdf_literal", "(", string,
                  [ ",", "{", literal_option, "}" ], ")" ;
literal_option  = datatype_option | language_option ;
datatype_option = string_datatype_key, ":", string ;
language_option = string_language_key, ":", string ;
```

`string_datatype_key` is the literal string `"datatype"` and `string_language_key` is `"language"`. `predicate` must contain an absolute IRI, never a variable or constructor. `rdf_iri`/`rdf_literal` are recognized grammar forms, not arbitrary rule function calls.

Example:

```text
rule "organization-membership"
when
  named(?member) and
  named(?org) and
  named(?parent) and
  fact(?member, "https://example/memberOf", ?org) and
  fact(?org, "https://example/partOf", ?parent)
then
  fact(?member, "https://example/memberOf", ?parent)
end
```

A constant IRI term is written `rdf_iri("https://example/Account")`, not an ambiguous bare string. The rule name string must exactly equal the envelope `name`.

## 2. Safety and publication envelope

Every variable must have an explicit `named(?variable)` O-guard in the body, occur in a positive body `fact`, and range only over named individuals; every head variable must occur in a body `fact`. Only subject/object variables are supported, and no variable may denote a literal. `named` is a recognized guard, not an RDF assertion or arbitrary function. Ground facts may contain constant IRIs/literals, including data-property literals with the pinned exact lexical/datatype/language forms; built-ins and arithmetic remain excluded. The validator rejects predicate variables, negation, disjunction, existentials, source-provided blank nodes, aggregation, arithmetic, built-ins, dynamic IRIs, imports, host calls, and all other constructs. KM compilation must accept every atom without omission or approximation. Publication validates the isolated rule, including any self-recursion. Accepted recursive rule sets use KM-native same-invocation finite fixpoint; no Kamaru-native fixpoint loop exists. Explicit-plus-KM-derived body matching is accepted only for the exact constructs proved by the pinned profile.

The publication envelope is:

```text
{
  "ontology_id": uuid,
  "name": normalized_name,
  "version": positive_integer,
  "description": bounded_string,
  "source": rule_source_string,
  "rule_version": 1,
  "ast_version": 1
}
```

Name normalization matches access-pattern names. The stored publication record has a server-assigned opaque `id` UUID used by lineage and dashboard routes; it is not client supplied. Tenant, publisher, timestamps, source/AST digests, adapter/compiler identity, and audit reference are also server assigned. `(tenant_id, ontology_id, name, version)` is unique and immutable. Publication requires `definitions.publish` and matching ontology policy; execution authority is insufficient.

## 3. `reason` invocation

`reason(options)` requires `reasoning.execute` and all required source-ontology policies. Its options are exactly:

| Option | Type | Required behavior |
| --- | --- | --- |
| `overlays` | List of `OverlayRef` or `{"overlay":OverlayRef,"version":positive_integer}` | Required; version 1 permits `[]` or one current-session default overlay reference/version; use `[]` for no model assertions |
| `rules` | List of `{"name":string,"version":positive_integer}` | Required; use `[]` for no custom rules |
| `semantics` | List of semantic names | Required and nonempty; duplicates rejected |
| `limits` | String-keyed map | Optional lower resource limits |

Semantic names are:

- `class_inheritance`
- `property_inheritance`
- `relationship_characteristics`
- `owl2_dl`
- `custom_rules`

`custom_rules` is required when `rules` is nonempty and forbidden when empty. Other semantics may be combined according to the pinned KM profile. Relationship characteristics include the explicitly declared inverse, transitive, and symmetric behavior supported by the enabled profile. Unsupported requested combinations return `unsupported_reasoning_semantics`; no semantic is silently disabled.

`limits` supports only positive integer `wall_time_ms`, `km_cpu_ms`, `km_memory_bytes`, `max_output_triples`, and `max_output_bytes`. Each can only lower the corresponding effective execution/system ceiling. The zero/one overlay selection and rule order are preserved in the manifest; rule definitions and overlay versions must belong to the current ontology/session/snapshot scope.

Reasoning-context construction validates the exact selected rule set, including cross-rule recursion, explicit-plus-derived body matching, and interaction with selected semantics. An unsupported combination fails before KM invocation with `rule_compilation_failed`; isolated publication cannot pre-accept every future rule combination and no rule is dropped, reordered, or approximated.

A reasoning-context reference is:

```json
{
  "$kamaru": "reasoning_context",
  "v": 1,
  "id": "018f4b52-2f31-7c5a-a810-9b39f0f1a020",
  "digest": "lowercase-sha256-hex"
}
```

## 4. Reasoning result

For `complete`, `incomplete`, and `inconsistent`, `reason` returns a descriptor and the enclosing execution may succeed while preserving the domain outcome:

```text
{
  "outcome": "complete" | "incomplete" | "inconsistent",
  "context": reasoning_context_reference,
  "artifact": reasoning_result_artifact_reference_or_null,
  "graph_artifact": subgraph_artifact_reference_or_null,
  "complete": boolean,
  "trust": "base" | "model_asserted" | "derived" | "mixed",
  "counts": {
    "input_triples": nonnegative_integer,
    "overlay_assertions": nonnegative_integer,
    "output_triples": nonnegative_integer
  },
  "diagnostics": [safe_structured_diagnostic, ...]
}
```

`complete:true` occurs only when `outcome` is `complete`. An incomplete/inconsistent descriptor can reference evidence/output artifacts but cannot be described as a complete graph. `graph_artifact` is non-null and accepted by `graph(...)` only for an active, ready, `complete` derived graph. For incomplete or inconsistent outcomes it is null; any evidence/output artifact reference is not a graph source and cannot be passed to `graph(...)`. `artifact` identifies the reasoning descriptor/evidence artifact and its lineage.

`failed`, `cancelled`, and `timed_out` do not return successful descriptor values. They produce the corresponding execution failure/cancellation/timeout with safe reason/context details and no active result or graph artifact. KM/adapter resource rejection is not converted into a smaller request silently.

## 5. Immutable manifest schema

The canonical JSON manifest has these required fields:

```text
{
  "$kamaru": "reasoning_manifest",
  "v": 1,
  "id": uuid,
  "tenant_id": uuid,
  "account_id": uuid,
  "execution_id": uuid,
  "ontology_id": uuid,
  "snapshot": {"id": uuid, "digest": sha256, "payload": storage_reference},
  "overlays": [{"id": uuid, "version": integer, "digest": sha256}, ...],
  "rules": [{"id": uuid, "name": string, "version": integer,
             "source_digest": sha256, "ast_digest": sha256}, ...],
  "semantics": [semantic_name, ...],
  "reasoner": {"name": "KM", "version": pinned_version,
               "binary_digest": sha256, "profile": profile_name},
  "adapter": {"name": adapter_name, "version": integer,
              "interchange_version": integer},
  "materialization": {"profile": "kamaru-derived-rdf", "version": 1},
  "checker": {"name": checker_name, "version": pinned_version, "digest": sha256},
  "program_digest": sha256,
  "configuration_digest": sha256,
  "limits": effective_limit_object,
  "created_at": utc_timestamp
}
```

Manifest canonicalization follows RFC 8785 JCS. The immutable semantic cache key excludes invocation/account/request IDs and timestamps and includes exact semantic inputs plus checker, materialization, interchange, resource-relevant settings, and configuration. The per-invocation audit manifest records those identifiers separately. `configuration_digest` covers normalized non-secret KM/adapter settings. `payload` is an internal opaque storage reference, never a caller-selected host path. Manifest digest covers the entire canonical manifest and is the `reasoning_context.digest`. The adapter writes private invocation inputs from these exact identities and verifies the returned context before publishing artifacts.

## 6. Stable reasoning errors

Stable codes include `reasoning_authorization_denied`, `invalid_reasoning_options`, `unsupported_reasoning_semantics`, `rule_not_found`, `rule_version_conflict`, `rule_unsafe`, `rule_compilation_failed`, `reasoning_context_invalid`, `reasoner_unavailable`, `reasoner_output_invalid`, `reasoner_output_limit`, `reasoner_failed`, `execution_cancelled`, and `execution_timed_out`. `complete`, `incomplete`, and `inconsistent` are descriptor outcomes, not public error codes. Public diagnostics contain no host paths, environment data, raw process output, or secrets.

## 7. Derived graph normalization, readiness, and reuse

The Kamaru adapter converts only the pinned finite KM output profile into normalized RDF for named-class taxonomy, named-individual types, same/different individuals, selected object/data-property values, and selected property hierarchies. Raw KM output and checker evidence are separate evidence artifacts. Anonymous existential witnesses and arbitrary OWL closure are not ordinary graph rows.

A ready graph is one canonical deduplicated logical relation whose physical representation is selected by equivalence and performance evidence from two equal candidates: an immutable base reference plus normalized delta, or full merged storage. Neither candidate is preselected. RDF term deduplication, deterministic term order, keyset cursors, and recursive traversal are identical for either representation. Only active, ready, `complete` graphs are accepted by `graph()`; incomplete/inconsistent outputs remain evidence. This contract owns derived-index retention, invalidation, and bounded garbage collection.

Fresh reasoning is the default. Only exact locally retained complete semantic contexts can be reused after current authorization checks; each reuse creates a new session-local result/graph artifact and never returns another session's reference. Retained/incremental KM results require fresh-reasoning equivalence tests and separate benchmarks.
