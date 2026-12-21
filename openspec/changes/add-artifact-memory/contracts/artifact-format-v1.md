# Durable Artifact Format and Retrieval Contract, Version 1

**Status:** Normative supporting contract for `durable-artifacts` and `artifact-retrieval-lifecycle`; pre-implementation

This contract fixes canonical payloads, typed references, public metadata, and memory-call result shapes. Core scalar encoding follows the [Core DSL Contract](../../bootstrap-core-runtime/contracts/dsl-core-v1.md); graph values follow the [Ontology DSL Contract](../../add-ontology-access/contracts/ontology-dsl-v1.md).

## 1. Canonical JSON and reserved tags

JSON artifact envelopes use RFC 8785 JSON Canonicalization Scheme (JCS), UTF-8, and no insignificant whitespace. Object keys are deduplicated and canonically ordered. Non-finite numbers, floats, arbitrary-precision JSON numbers, invalid Unicode, unknown tags, and executable host terms are rejected. Protocol integers such as `v`, counts, and versions must be safe nonnegative JSON integers; signed DSL values use `int64` tagged decimal strings.

Every server-recognized typed object has `$kamaru` and `v`. Registered version 1 tags are:

| Tag | Required payload beyond `$kamaru` and `v` | Owning contract |
| --- | --- | --- |
| `artifact_payload` | `kind` and `value`; accepted only as a server-produced payload envelope, never source | Artifact memory |
| `int64` | `value` decimal string | Core DSL |
| `entity` / `node` | `id` opaque UUID | Ontology access |
| `graph` | `id` opaque UUID | Ontology access |
| `rdf_iri` | `value` absolute IRI string | Ontology access/assertions |
| `rdf_literal` | `value` lexical string plus optional `datatype` XOR `language` | Ontology access/assertions |
| `artifact` | `id` opaque UUID | Artifact memory |
| `overlay` | `id` opaque UUID | Assertion overlays |
| `assertion` | `id` opaque UUID | Assertion overlays |
| `reasoning_context` | `id` opaque UUID, `digest` SHA-256 string | KM reasoning |

Unknown tags or fields not allowed by a tag's schema are rejected. User/source maps cannot contain `$kamaru`; therefore they cannot forge a server-typed value. An artifact reference is exactly:

```json
{"$kamaru":"artifact","v":1,"id":"018f4b52-2f31-7c5a-a810-9b39f0f1a001"}
```

## 2. Payload media and envelopes

Computed values, result sets, reasoning descriptors, and evidence references use media type `application/vnd.kamaru.artifact+json` and this canonical envelope:

```json
{
  "$kamaru": "artifact_payload",
  "v": 1,
  "kind": "computed_value",
  "value": {"answer": {"$kamaru": "int64", "v": 1, "value": "42"}}
}
```

The envelope's `kind` must equal artifact metadata `kind`; `artifact_payload` is an envelope marker, not a construct accepted from DSL source. Its digest is SHA-256 over the exact canonical envelope bytes.

Derived graph/subgraph payloads use `application/n-quads` and the snapshot canonicalization/digest rules. They are not JSON-deserialized or converted into model-visible raw triple strings. A `subgraph` artifact records its RDF canonicalization version and graph-source identity in metadata. `graph(artifact_reference)` resolves it to a typed graph source; `load` on a graph artifact returns its metadata descriptor, not an unbounded RDF string.

A `reasoning_result` JSON envelope contains a descriptor value with outcome, reasoning-context reference, optional derived `subgraph` artifact reference, completeness, counts, trust, and safe diagnostics. The derived graph and result descriptor have separate IDs/digests and lineage links. Failed/cancelled/timed-out reasoning has no active result or graph artifact.

An `evidence_reference` JSON envelope has `kind: "evidence_reference"` and a `value` with exactly `evidence_kind` (`km_raw_output`, `km_checker_output`, `km_certificate`, or `safe_diagnostic`), `target_id` UUID, `digest`, `media_type`, nonnegative `size_bytes`, and a bounded inert `description`. The target is a service-created evidence blob in the same tenant/session artifact store. Only the reasoning/audit owning services can create managed evidence targets; ordinary `store` cannot select this kind or a target locator. `load` returns the bounded descriptor. A separate authorized `export_evidence(artifact_reference)` service operation—not a DSL call—streams the exact retained target with digest/size verification, an attachment response, and a server-allowlisted media type. It requires current `memory.read`, owning-account/session scope or the defined operations exception, every source policy, and non-expired/nondeleted lifecycle; no path, URL, or caller-selected storage locator is accepted.

Payload size and nesting are bounded before allocation. Decoding verifies media, size, digest, schema, kind, every nested tag, and all source references before returning a value.

## 3. Artifact metadata schema

Public authorized artifact metadata has these fields; server-internal records may add non-public storage/queue fields:

```text
{
  "id": uuid,
  "kind": "computed_value" | "result_set" | "subgraph" |
          "reasoning_result" | "evidence_reference",
  "schema_version": positive_integer,
  "media_type": bounded_string,
  "digest": lowercase_sha256_hex,
  "size_bytes": nonnegative_integer,
  "tenant_id": uuid,
  "account_id": uuid,
  "session_id": uuid,
  "source_execution_id": uuid_or_null,
  "snapshot_ids": [uuid, ...],
  "ontology_ids": [uuid, ...],
  "reasoning_context": reasoning_context_reference_or_null,
  "trust": "base" | "model_asserted" | "derived" | "mixed",
  "lifecycle": {
    "state": "provisional" | "active" | "stale" | "expired" | "deleted",
    "version": positive_integer,
    "reason": stable_code_or_null
  },
  "created_at": utc_timestamp,
  "expires_at": utc_timestamp_or_null,
  "lineage": [lineage_entry, ...]
}
```

A lineage entry is exactly:

```text
{
  "type": "artifact" | "snapshot" | "overlay" | "access_pattern" |
          "rule" | "reasoning_context" | "audit_event",
  "id": uuid,
  "version": nonnegative_integer_or_null,
  "digest": lowercase_sha256_hex_or_null
}
```

The runtime assigns all metadata. Access-pattern and rule lineage entries use the server-assigned immutable definition/rule UUID; name/version remain selection identifiers rather than substitutes for that UUID. Caller descriptions, if accepted by `store`, are stored separately as bounded inert `supplied_metadata`, never as runtime provenance. `ontology_ids` is the complete set of source ontologies whose current whole-ontology grants are required for retrieval.

Lifecycle state is a projection, not a payload mutation. Every load, find, text/semantic search, reasoning selection, and fenced terminal commit evaluates `now >= expires_at` directly; a lagging asynchronous projection never keeps an expired artifact eligible. Projection updates/events record the already-enforced transition. `stale`, `expired`, and `deleted` metadata remains inspectable only through authorized operational services. Ordinary `load`, `find`, `text_search`, and semantic discovery include active, unexpired artifacts only. Deleted artifacts retain required metadata/digest/tombstone but have no retrievable payload. Active artifact/session/reasoning references pin payloads; historical audit IDs/digests alone do not. Orphan sweeping removes unreferenced staging and payload files, and reproducibility after payload retention requires the corresponding explicitly retained archive.

## 4. Memory operation signatures

| Call | Exact result/behavior |
| --- | --- |
| `store(value, options)` | `ArtifactRef`; stages a canonical value artifact under a unique attempt UUID and random staging ID with deterministic `(execution, attempt, side_effect_ordinal)` bookkeeping |
| `load(artifact_reference)` | Decoded active value, or bounded metadata descriptor for a graph/evidence artifact |
| `find(filters, options)` | `Page` of authorized `ArtifactMetadata` maps, not payloads |
| `text_search(text, options)` | `Page` of authorized `TextSearchResult` maps |

`store` options are exactly:

| Option | Type | Rule |
| --- | --- | --- |
| `kind` | `"computed_value"` or `"result_set"` | Must match payload schema; graph, reasoning, and managed-evidence kinds are produced only by their owning services |
| `expires_at` | UTC RFC 3339 string | Must be later than creation and no later than the effective maximum retention |
| `description` | Bounded UTF-8 string | Inert supplied metadata; never trusted provenance or executable text |

`store` cannot select `subgraph`, `reasoning_result`, trust, owner, tenant, session, snapshot, ontology, lineage, or an unlimited lifetime. If `kind` is omitted, ordinary values default to `computed_value`; a map/list produced as a query result may be explicitly marked `result_set`.

`find` filters support equality for `kind`, `schema_version`, `trust`, `source_execution_id`, `snapshot_id`, and lifecycle `state`; `created_before`, `created_after`, `expires_before`, and `expires_after` use UTC timestamps. Only `state:"active"` is available to ordinary execution memory. `options` supports `limit` and `cursor` only. Filters cannot change session/account scope or select arbitrary metadata keys. `find` orders by artifact UUID ascending; its authenticated cursor binds tenant/account/session, normalized filters, limit, and projection/index schema versions.

Page shape is exactly:

```text
{"items": [item, ...], "complete": boolean, "next_cursor": string_or_null}
```

`text_search` options support the same `limit`, `cursor`, and metadata `filters` accepted by `find`, with no semantic-provider/model field. Its item shape is:

```text
{
  "artifact": artifact_reference,
  "metadata": artifact_metadata,
  "snippet": bounded_escaped_text,
  "projection_version": positive_integer
}
```

Snippets are plain text even when rendered by the dashboard; they contain no executable markup. Search matches and snippets are computed only after artifact/source authorization. Text-search ordering is best supported PostgreSQL text rank followed by artifact UUID, with the text-projection/index version recorded in cursor identity; this rank does not apply to `find`. Exact equality behavior and stemming/language configuration are versioned with the projection rather than silently changed.

## 5. Lifecycle version and deletion contract

Lifecycle versions begin at `1` on activation and increase once for every committed stale/expire/delete projection change. Dependency revisions use stable reasons `dependency_retracted`, `dependency_expired`, `dependency_deleted`, and `input_stale`. Artifact-level trust is fixed at publication from transitive ancestry; no producer-less `trust_changed` transition exists.

Deletion is a service operation `delete(artifact_reference, expected_version)` rather than an ordinary model DSL call in the initial release. It requires `memory.delete`, owning session/account scope, all source policies, and the current lifecycle version. Cross-account operational deletion additionally requires `accounts.manage`; neither that capability nor route possession alone is sufficient. The service atomically:

1. Changes active/stale/expired state to deleted with a new lifecycle version.
2. Removes metadata/text/semantic discovery eligibility.
3. Writes the bounded tombstone and audit event.
4. Schedules payload/vector cleanup and dependent-staleness processing.

Normal execution cannot resurrect or reuse deleted/stale content. Historical audit evidence retains the reference/digest even after payload cleanup.

## 6. Stable memory errors

Stable codes include `artifact_not_found`, `artifact_not_active`, `artifact_too_large`, `artifact_storage_exhausted`, `artifact_codec_error`, `artifact_digest_mismatch`, `artifact_conflict`, `invalid_lineage`, `invalid_retention`, `invalid_filter`, `invalid_search_options`, and `memory_authorization_denied`. Cross-tenant/out-of-scope calls use non-disclosing not-found/denial behavior at the public boundary while retaining authorized audit evidence.

## 7. Transitive artifact trust and text projection

Trust is artifact-level taint derived transitively from actual lineage, not row-level truth: direct base extraction is `base`; a derivation using only base ancestry is `derived`; model-only ancestry is `model_asserted`; mixed base/model ancestry is `mixed`. A direct caller/model value with no trusted ancestry is conservatively `model_asserted`. Every operation records enough ancestry to apply this rule without trusting a model-provided label.

The versioned deterministic text projection for computed values/result sets traverses lists in input order and maps in JCS key order, includes bounded inert string/RDF lexical/IRI values with unambiguous path separators, and adds an approved description as a separate labelled field. Subgraphs use canonical N-Quads terms; reasoning results use descriptor/safe-diagnostic text; evidence references use approved bounded descriptions/descriptors. Raw executable source, secrets, raw reasoner output, and arbitrary provenance text are excluded. Semantic chunking consumes this exact projection and preserves its version and trust.
