# Assertion Overlay DSL Contract, Version 1

**Status:** Normative supporting contract for `session-assertion-overlays` and `assertion-validation`; pre-implementation

This extends the Core DSL and ontology RDF-value contracts. Every overlay is implicitly bound to the current tenant, account, session, and base snapshot; no operation accepts replacements for those bindings.

## 1. Overlay identity and creation

Each session has at most one default model-assertion overlay in the initial release. Before the first committed assertion, the session has no committed overlay and an ordinary `assertions` call returns an empty page with `overlay:null` and `version:0`. Within a writing attempt, the first `mint_blank()` or `assert_fact` allocates an attempt-private default-overlay identity used by subsequent operations; the fenced successful commit makes it the session default, while failure discards it. This single-default-overlay rule does not permit sharing across sessions; separate sessions have independent overlays.

An overlay reference is:

```json
{"$kamaru":"overlay","v":1,"id":"018f4b52-2f31-7c5a-a810-9b39f0f1a010"}
```

An assertion reference is:

```json
{"$kamaru":"assertion","v":1,"id":"018f4b52-2f31-7c5a-a810-9b39f0f1a011"}
```

References are typed server values, not forgeable source maps. Historical version identity is the pair `(overlay_id, version)` plus the version digest stored by the service.

The canonical version record is RFC 8785 JCS with schema version, overlay UUID, positive version, parent version, parent digest (32 zero bytes encoded as 64 lowercase hex zeros for version 1), ordered changes, exact RDF-term encodings, source execution/account/session, validation outcome, and creation timestamp. Each change carries its server assertion UUID, assertion/retraction kind, exact subject/predicate/object or retracted assertion identity, and bounded supplied description. The version digest is SHA-256 over those exact canonical bytes. Server storage timestamps or audit IDs not present in this record are excluded rather than implicitly added.

## 2. RDF constructors

| Call | Result and validation |
| --- | --- |
| `rdf_iri(iri)` | Inert `RdfIri` for a valid absolute IRI string; unlike `entity`, the IRI need not already exist in the base graph |
| `rdf_literal(lexical)` | Plain inert `RdfLiteral` preserving the exact bounded lexical string |
| `rdf_literal(lexical, options)` | Typed or language literal; options contain exactly one of `datatype` or `language` |

`datatype` is an absolute datatype IRI string. `language` is a well-formed BCP 47 language tag normalized according to the RDF parser's recorded policy; the original lexical value is unchanged. Empty options, both datatype/language, unknown keys, invalid IRIs/tags, and overlarge terms are rejected. There is no implicit conversion from DSL integer/boolean to an RDF literal.

## 3. Assertion writes

```text
let written = assert_fact(
  rdf_iri("https://example/account/1"),
  "https://example/status",
  rdf_literal("review", {"language": "en"}),
  {"expected_version": 0, "description": "Model-supplied source note"}
);
return written;
```

`assert_fact(subject, predicate, object, options)` requires:

- `subject`: `RdfIri`, base/selected `EntityRef`, or a server-scoped blank-node reference valid for this overlay.
- `predicate`: valid absolute IRI string permitted by the snapshot's predicate/extension policy.
- `object`: `RdfIri`, `RdfLiteral`, valid entity/node reference, or server-minted overlay blank node.
- `options.expected_version`: required nonnegative integer equal to the current overlay version; zero initializes the default overlay.
- Optional `description`: bounded inert caller-supplied source note.
- Optional `expires_at`: UTC RFC 3339 timestamp no later than system retention; the effective overlay expiry is the earliest of the existing and newly supplied expiries, so later writes cannot extend it.

There is no source syntax for caller-chosen blank-node labels. `mint_blank()` returns a unique server-minted node tagged to the current session, attempt, and that attempt's private or the session's committed default-overlay identity; it can be used by later operations in that attempt and cannot be joined to base or other-overlay blank nodes. Trust, ownership, session, snapshot, visibility, source execution, and actual provenance cannot be supplied as options.

The exact successful value is an `AssertionWrite` map:

```text
{
  "assertion": assertion_reference,
  "overlay": overlay_reference,
  "version": positive_integer,
  "trust": "model_asserted"
}
```

The returned value and new provisional version are available to later operations in the same attempt, including `assertions`, subsequent writes, and an exact `reason` selection. They are invisible to every other execution and become visible to later turns only when the enclosing fenced execution commits successfully. Provisional reasoning outputs commit atomically with that same attempt.

## 4. Retraction

`retract_fact(assertion_reference, options)` accepts only an active assertion from the current default overlay. Options are exactly required `expected_version` and optional `description`; expiration remains governed by the existing overlay and cannot be extended by retraction.

The exact successful value is:

```text
{
  "retracted": assertion_reference,
  "overlay": overlay_reference,
  "version": positive_integer
}
```

Retraction appends a new version. It does not delete the historical assertion, negate a base fact, or accept an RDF triple as an implicit assertion ID. A repeated retraction, stale expected version, cross-overlay reference, or unknown assertion returns a stable conflict/not-found outcome.

## 5. Current assertion reads

`assertions(options)` reads the current attempt-local default-overlay projection when called after a write in the same attempt, otherwise the current committed projection. Every read directly rejects `now >= expires_at` even if the asynchronous lifecycle projection has not caught up. Options are exactly `limit` and `cursor`; ordinary execution cannot request another session or an arbitrary historical version. The exact result is:

```text
{
  "overlay": overlay_reference_or_null,
  "version": nonnegative_integer,
  "items": [assertion_item, ...],
  "complete": boolean,
  "next_cursor": string_or_null
}
```

An `assertion_item` contains:

```text
{
  "assertion": assertion_reference,
  "subject": rdf_value,
  "predicate": absolute_iri_string,
  "object": rdf_value,
  "trust": "model_asserted",
  "asserted_in_version": positive_integer,
  "source_execution_id": uuid,
  "description": supplied_string_or_null
}
```

Results are ordered by `asserted_in_version`, then server assertion UUID. Cursors are bound to tenant, account, session, overlay, current version, limit, and schema version. A write after cursor creation returns stable `overlay_cursor_stale` rather than returning a page from mixed versions.

## 6. Exact reasoning references

A reasoning overlay selection uses either the overlay reference alone or an exact map:

```text
{"overlay": written_overlay_reference, "version": 3}
```

The map form requires the named immutable version to exist in the current session. The reference-only form resolves current version once during reasoning-context construction. A provisional version outside its owning attempt, or any cross-session, cross-snapshot, expired/deleted, or nonexistent version, is rejected before KM invocation. Expiration is evaluated directly against the current time during selection and fenced commit, not only through a stored projection. Version 1 accepts zero or one current-session default overlay in the list; multiple-overlay merge semantics are not supported.

The `AssertionWrite.overlay` and `AssertionWrite.version` fields supply these values without an additional overlay-discovery operation. After retraction, newer writes return the newer version. Historical evidence services can still resolve exact prior versions with separate authority.

## 7. Stable assertion errors

Stable codes include `overlay_not_found`, `overlay_conflict`, `overlay_not_active`, `overlay_snapshot_mismatch`, `overlay_scope_denied`, `assertion_not_found`, `assertion_already_retracted`, `invalid_rdf_term`, `invalid_predicate`, `invalid_language_tag`, `invalid_datatype`, `schema_validation_failed`, `assertion_limit`, `overlay_storage_exhausted`, `provisional_overlay_selection`, and `overlay_cursor_stale`. Public behavior does not reveal another session's overlay/assertion existence.
