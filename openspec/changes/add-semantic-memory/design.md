## Context

Artifact memory already provides exact, metadata, and text discovery. Semantic retrieval adds natural-language candidate discovery while preserving offline FOSS operation, tenant isolation, exact embedding identity, and artifact authorization.

## Goals / Non-Goals

**Goals:**

- Benchmark and select a pinned local offline model and adapter; BGE-small is a candidate, not a settled default.
- Support per-tenant local, OpenRouter, and generic provider configurations.
- Pin indexes to one embedding identity and prevent mixed vector spaces.
- Index and search authorized artifact text with lifecycle and cancellation support.

**Non-Goals:**

- Provider/model changes after activation, automatic migration, or reindexing into a new model.
- Silent fallback between providers/models or hidden SaaS dependencies.
- Semantic similarity as truth, authorization, or a substitute for exact provenance.
- Arbitrary URL fetching, unbounded provider calls, or plaintext credential display.

## Decisions

### 1. Benchmark and pin a small offline local model

Evaluate `BAAI/bge-small-en-v1.5` with 384 dimensions as a benchmark candidate, not a predetermined production default. Record the evidence that selects the final local model; the chosen identity uses maximum supported input handling fixed by its pinned configuration, L2 normalization, and cosine distance. Pin the exact model revision, ONNX/inference artifacts, tokenizer, local runtime image, and SHA-256 checksums. The local provider loads only preloaded local artifacts with remote code and network downloads disabled. Record applicable model/runtime licenses and notices during implementation before bundling.

The local embedding service runs in a separate unprivileged container with a private internal interface, no outbound network requirement, read-only model artifacts, and bounded CPU/memory/batch/request sizes. It works without OpenRouter or any external provider. Model input exceeding the supported token limit uses deterministic bounded chunk records or returns a stable rejection; silent truncation is forbidden.

### 2. Define an immutable embedding-configuration identity

Each tenant can activate one configuration containing provider kind (`local`, `openrouter`, or `generic_http`), exact provider/model identifier, model revision when available, dimensions, normalization (`l2` for the initial adapters), distance (`cosine`), query/document preprocessing algorithms and versions, exact tokenizer/model vocabulary and normalization configuration, per-kind text-projection/chunking versions, vector storage type, and index schema version. A canonical digest of these fields is the embedding identity.

Configuration states are `pending`, `active`, and `failed`; corpus index state is separately `ready`, `pending`, or `degraded`. Initial validation performs a bounded known-input embedding probe, checks expected finite dimensions and normalization behavior, and records model/provider metadata before activation. Before first successful activation, failed configuration attempts may be corrected. Once active, the complete identity—including provider, exact model/revision, tokenizer, preprocessing, text/chunk projections, dimension, normalization, metric, vector type, and index schema—is immutable. Reconfiguration attempts return `embedding_configuration_locked`; migration/reindexing is not part of this change.

Credentials are separate mutable secrets. Rotation can replace a credential only after the same exact model identity and dimensions pass validation; it does not change the embedding identity or require reindexing. Store ciphertext using deployment-managed encryption keys and a versioned envelope, never plaintext in database/audit/log/UI responses. Credential rotation emits safe audit evidence.

### 3. Use narrow provider adapters

`Kamaru.Embeddings.Provider` accepts bounded batch text, input kind (`document` or `query`), model identity, timeout, and cancellation; it returns vectors, dimensions, provider request reference, and usage metadata. Adapters validate the returned exact model identity, finite numeric vectors, exact dimensions, response size, content type, and error bodies on every response before use. OpenRouter's documented embeddings response supplies model identity, not a returned provider-identity field; provider identity is enforced by the request's approved `provider.only` allowlist with fallbacks disabled and recorded request/routing evidence, never inferred from a nonexistent response member.

- `local` calls only the pinned internal service and performs no runtime model downloads.
- `openrouter` uses the documented embeddings endpoint, configured exact model, bounded TLS HTTP requests, server-held credentials, fallback routing disabled, and routing restricted to the approved provider policy.
- `generic_http` supports an explicitly documented OpenAI-compatible embeddings request/response contract with a configured endpoint and model.

External endpoints require HTTPS in normal deployment, redirects disabled, an administrator-controlled egress allow policy, and separate explicit activation-time confirmation that selected artifact text projections/chunks and semantic query text will leave the deployment. External activation with an existing indexable corpus additionally requires current `embedding.configure`, `memory.read`, and every current source-ontology authorization before activation or corpus indexing; the known-input probe itself sends no corpus. An actually empty corpus needs no corpus access for that known-input probe, but both egress confirmations and network policy still apply. Activation is explicit tenant-policy consent for later eligible indexing, not a payload-reading capability: callers still need memory/source authority, and revoked/expired/deleted sources become ineligible. Version 1 has no per-artifact exclusion option. Development-local endpoints require an explicit unsafe-development setting. Adapters do not accept artifact text as a URL, authorization header, model override, or executable provider configuration. No adapter silently retries with another provider/model; bounded same-request retry follows configured idempotency/backoff policy and is audited.

### 4. Isolate vector indexes by tenant and embedding identity

Artifact embedding rows carry tenant, artifact UUID, artifact content digest, text-projection version, embedding identity/configuration UUID, dimensions, vector, index schema version, and lifecycle state. Composite foreign keys preserve tenant. RLS applies to embedding rows and metadata just as it does to artifacts.

Begin with exact cosine distance scans over the already-authorized active same-session candidate set, keyed by tenant and embedding identity. Initial exact-search storage uses `vector` at validated dimensions supported by the pinned pgvector release. The 2,000-`vector`/4,000-`halfvec` figures are optional ANN/product acceptance ceilings, not exact-search storage limits. `halfvec` is a distinct explicitly selected embedding identity requiring precision/recall acceptance, never a fallback or silent quantization. ANN is optional only after benchmarks prove identical authorization and required recall. Reject configurations outside the pinned storage/accepted product profile rather than silently quantizing. Each identity has a dimension constraint and an index/schema name tied to that identity. Every vector query includes tenant and current embedding identity before nearest-neighbor ordering. Rows or query vectors with a different identity/dimension are rejected, never cast or mixed. The implementation records actual DDL and query plans proving this boundary.

On activation, existing eligible artifacts enter bounded indexing work. New active artifacts are indexed asynchronously after commit; stale/expired/deleted artifacts become ineligible immediately in the artifact lifecycle projection and their vectors are removed by bounded cleanup. Search always joins the current authorized active artifact state, so a not-yet-cleaned vector cannot return an unauthorized or deleted artifact.

### 5. Make semantic discovery a separate explicit operation

Register `semantic_search(text, options)`. Options support bounded `limit`, metadata filters compatible with `find`, and optional minimum similarity; they cannot select another tenant/configuration/model. The operation embeds the natural-language query using `query` preprocessing and searches only the caller's session/account-authorized artifact scope.

Results include artifact references, bounded authorized metadata/snippets, cosine similarity score, embedding identity, text-projection version, and rank. Deterministic chunk records retain artifact ID, projection version, chunk index, source boundaries, text digest, and dimensions. For each artifact, select the best chunk by descending unrounded similarity, ascending chunk index, then ascending lowercase text-digest hex; deduplicate all other chunks before result materialization. Artifact ordering is descending unrounded similarity with artifact UUID as deterministic tie-breaker. Scores are inert fixed-six-decimal strings, not DSL floats, probabilities, or truth values; no universal relevance threshold is assumed. Exact query options, score/cursor semantics, result shapes, and errors are fixed in `contracts/semantic-search-v1.md`. Search does not load complete payloads. Call `load` separately to retrieve an authorized active artifact.

Unconfigured, failed, pending-index, degraded-index, provider-unavailable/retired, timeout, cancelled, and dimension-mismatch outcomes have stable safe errors/status metadata. Provider retirement disables semantic operations only. Exact and metadata retrieval remain available when semantic retrieval is not configured. Search query text and artifact snippets are data, never executable instructions; audit defaults to query digest and counts rather than raw sensitive text. A stale continuation intentionally reveals only the one-bit aggregate signal that at least one not-yet-returned materialized candidate is no longer eligible. This accepted timing/lifecycle signal does not identify a member, reason, count, rank gap, snippet, score, or metadata.

### 6. Enforce quotas, cancellation, and external-call evidence

System configuration bounds text tokens/bytes, batch size, candidate count, provider request rate/concurrency, indexing work, latency, and per-tenant vector storage. Cancellation aborts active HTTP requests/local inference where supported, cancels database work, and prevents stale index commits. Provider/model/configuration identity, request references, usage, retries, outcome, and resource timings are recorded without credentials or unbounded raw text.

Tests use a deterministic fake provider for error/authorization cases, the actual pinned local provider for offline conformance, and recorded non-secret OpenRouter/generic HTTP contract fixtures. Live-provider tests are optional and explicitly configured; their absence must not be reported as coverage.

## Risks / Trade-offs

- **A fixed English candidate may not fit every tenant** → Other exact models can be selected before activation; multilingual quality is benchmarked rather than assumed.
- **External model revisions can change upstream behavior** → Record available revisions/provider metadata and reject configured identity mismatches; no transparent fallback.
- **Per-tenant indexes add operational overhead** → Bound initial tenant/configuration counts and measure index costs.
- **Asynchronous indexing can lag artifact creation** → Expose indexing status and never claim semantic completeness when work is pending.
- **Embedding requests disclose text to chosen providers** → Make provider choice explicit and keep a complete offline path.

## Migration Plan

Add one set-once configuration per tenant, vector indexes, and provider adapters after artifact memory exists. Provider/model migration and cross-model reindexing require a future change and cannot be simulated by deleting configuration.

## Open Questions

No architectural questions remain. Selection and pinning of the local model, exact revision, tokenizer/preprocessing, inference artifacts, dimensions, normalization, metric, and checksums constitute the frozen architecture's second and final deferred implementation choice. BGE-small/384 remains only a candidate. Optional ANN/`halfvec`, generic-provider contract fixtures, exact-search acceptance, and numeric quotas follow settled policies and evidence gates; they are not additional deferred architectural choices.
