# Semantic Artifact Search Contract, Version 1

**Status:** Normative supporting contract for `semantic-artifact-retrieval`; pre-implementation

This extends artifact memory's exact/metadata/text retrieval. Semantic search discovers candidates only; it does not load payloads, establish truth, or bypass lifecycle/source authorization.

## 1. Query operation

```text
let matches = semantic_search("accounts needing follow-up", {
  "limit": 10,
  "filters": {"kind": "result_set"}
});
return matches;
```

`semantic_search(text, options)` requires a nonempty bounded UTF-8 natural-language string and a map containing only:

| Option | Type | Meaning |
| --- | --- | --- |
| `limit` | Positive integer | Requested maximum candidates; cannot exceed system ceiling |
| `filters` | Map | Same active-artifact metadata filters as `find` |
| `min_score` | Fixed-decimal string | Optional inclusive cosine-similarity cutoff from `-1.000000` through `1.000000` |
| `cursor` | Opaque string | Continue the same authenticated query/configuration/filter/index snapshot |

No option accepts a tenant, account, session, provider, model, revision, endpoint, credential, dimension, distance, or embedding-identity override. The server always uses the tenant's current active identity and `query` preprocessing.

## 2. Result shape and score encoding

The exact result is:

```text
{
  "items": [semantic_result, ...],
  "complete": boolean,
  "next_cursor": string_or_null,
  "embedding_identity": lowercase_sha256_hex,
  "projection_version": positive_integer,
  "index_status": "ready" | "pending" | "degraded"
}
```

Each `semantic_result` is:

```text
{
  "artifact": artifact_reference,
  "metadata": authorized_artifact_metadata,
  "snippet": bounded_plain_text,
  "score": fixed_decimal_string,
  "rank": positive_integer,
  "embedding_identity": lowercase_sha256_hex,
  "projection_version": positive_integer
}
```

Scores are encoded as strings with exactly six digits after the decimal point, for example `"0.812345"`, because the initial DSL has no floating-point type. The string is inert and supports no arithmetic. It is produced by rounding the computed cosine similarity to six decimal places using round-to-nearest, ties-to-even; negative zero serializes as `"0.000000"`. Ranking uses unrounded cosine similarity descending, then artifact UUID ascending; display rounding never changes rank. Each artifact's best chunk is selected by unrounded similarity descending, chunk index ascending, then lowercase text-digest hex ascending. Other chunks are deduplicated before artifact ranks are assigned. `rank` is one-based within the materialized candidate set and remains stable across cursor pages.

`min_score` uses the same six-decimal representation. Its parsed mathematical decimal value is compared inclusively (`unrounded_similarity >= cutoff`) before score rounding; equality with the exact parsed cutoff passes. The cutoff is not rounded again, is not an instruction to threshold another model, and is not a claim of calibrated relevance. No universal default cutoff is supplied.

`complete:true` means the candidate search exhausted its authorized candidate set without the candidate ceiling preventing enumeration. `complete:false` means the configured candidate ceiling prevented full enumeration; when retained candidates are exhausted, return no next cursor and require narrower filters or `min_score` rather than claiming completeness. Pending artifact backfill is reported through `index_status:"pending"` and must not be presented as an index-complete corpus. `degraded` identifies available but incomplete index operation; metadata/text/exact retrieval remain separate and available. A resource limit/error is not a successful `complete:false` page.

## 3. Cursor identity and pagination

At first page, Kamaru materializes a bounded, expiring cursor record containing candidate artifact/chunk IDs, original scores, original ranks, deterministic ordering keys, normalized query/options, and exact embedding/projection/index identity. Later insertions are excluded; original ranks/scores are retained and no live result rows are mixed in.

Cursors are authenticated opaque values bound to tenant, account, owning session, normalized query/vector digest, complete embedding identity/schema, metadata filters/minimum score/limit, text/chunk projection versions, and the materialized candidate-set ID/version. Changing these values or expiry returns `semantic_cursor_stale`.

Every page rechecks the common artifact authorization predicate and current lifecycle, including direct expiration comparison. If any not-yet-returned candidate became ineligible, Kamaru returns generic `semantic_cursor_stale` without identifying the member, reason, removed count, rank gap, snippet, score, or metadata. The response deliberately exposes one accepted aggregate bit—at least one pending candidate is stale/ineligible—rather than claiming absolute non-disclosure. Unrelated writes do not invalidate the candidate set. A previously returned candidate's later removal does not expose information on continuation. No `removed_since_page_start` field exists.

## 4. Authorization and lifecycle sequence

For every candidate page, Kamaru:

1. Derives tenant/session/account from the verified execution context and validates active embedding identity/query limits.
2. Selects active same-session artifacts and applies the shared `memory.read`, session/account, and every source-ontology authorization predicate before distance ranking.
3. Computes exact cosine distances only over those authorized candidates with the matching embedding identity; optional ANN requires separately benchmarked identical authorization/recall.
4. Chunks through deterministic versioned bounded records, selects each artifact's best chunk, and materializes the bounded expiring candidate set with original scores/ranks.
5. On continuation, reauthorizes each materialized candidate and fails generically if a not-yet-returned candidate is ineligible.
6. Constructs bounded plain-text snippets only from currently authorized active artifacts.

A vector remaining after lifecycle deletion therefore cannot leak a restricted candidate's metadata, score, rank, snippet, or member-level existence. Only the explicitly documented aggregate stale/not-stale cursor signal remains possible. Semantic scores never influence policy or trust labels.

## 5. Stable semantic errors

Stable codes include `embedding_not_configured`, `embedding_configuration_locked`, `embedding_identity_mismatch`, `embedding_dimension_mismatch`, `embedding_provider_unavailable`, `embedding_provider_rejected`, `embedding_provider_timeout`, `embedding_response_invalid`, `embedding_input_too_large`, `semantic_index_pending`, `semantic_index_failed`, `semantic_cursor_stale`, `invalid_semantic_options`, and `semantic_search_cancelled`.

Provider errors do not trigger local/OpenRouter/generic substitution. Audit records use safe provider/configuration IDs, query digest, request/usage/timing/outcome, and candidate counts, not credentials or unbounded query/artifact text.

## 6. Deterministic chunk and index states

The frozen text projection is divided into deterministic bounded chunk records containing tenant/artifact, content/projection digests and versions, chunk index, exact source boundaries, bounded text, and validated dimensions. Tokenization, size, overlap/boundary, and maximum chunk count are fixed by the embedding identity. Input exceeding an explicit projection/chunk ceiling fails rather than being silently truncated. Best-chunk ordering is unrounded similarity descending, chunk index ascending, then text digest ascending; deduplication produces at most one candidate per artifact.

`ready` means no eligible indexing work or unresolved index failure remains; `pending` means eligible backfill/new-artifact work remains; `degraded` means indexing is available but incomplete because of bounded failure/dead-letter work. Provider unavailability or retirement disables semantic operations only. Exact, metadata, and text retrieval remain available in every semantic state.
