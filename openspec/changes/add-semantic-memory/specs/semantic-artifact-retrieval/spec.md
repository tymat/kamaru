## ADDED Requirements

### Requirement: Configuration-pinned vector rows
Every artifact vector SHALL record tenant, artifact/content digest, text-projection version, embedding identity, dimensions, index schema, and lifecycle state, with same-tenant references and RLS enforcement.

#### Scenario: Vector is written for an artifact
- **WHEN** indexing embeds an eligible active artifact
- **THEN** the row binds its exact content/text-projection digest and current tenant embedding identity with the validated dimension

#### Scenario: Vector dimension differs
- **WHEN** an embedding row or query vector has a dimension or identity different from the target index
- **THEN** Kamaru rejects it rather than casting, comparing, or mixing vector spaces

### Requirement: Authorized exact initial retrieval
Initial semantic search SHALL perform an exact cosine-distance scan over already-authorized active same-session candidates with the current tenant and exact embedding identity before ranking. ANN is optional only after benchmarks demonstrate identical authorization and required recall.

#### Scenario: Two tenants use different models
- **WHEN** both tenants have active artifact embeddings with different model identities
- **THEN** each search reads only its own tenant/configuration index and returns no cross-model or cross-tenant candidates

#### Scenario: Cross-tenant identifier is guessed
- **WHEN** a caller includes another tenant's artifact UUID in semantic filters
- **THEN** tenant/artifact authorization excludes it without leaking a similarity score or snippet

### Requirement: Deterministic bounded semantic discovery
`semantic_search` SHALL embed natural-language text using the active query configuration and return bounded ranked artifact references, authorized metadata/snippets, score, embedding identity, projection version, and deterministic tie-breaking.

#### Scenario: Matching artifact is discovered
- **WHEN** a natural-language query has a semantically similar active authorized artifact
- **THEN** results rank it by cosine similarity with artifact UUID tie-breaking and provide a reference rather than the full payload

#### Scenario: Similarity is interpreted
- **WHEN** semantic results are returned to an orchestrator
- **THEN** their metadata presents scores as retrieval signals, not truth, proof, authorization, or calibrated probability

### Requirement: Authorization after candidate discovery
Semantic candidate lookup and snippet/result construction SHALL join current active artifact state and enforce session/account, memory, and every source-ontology permission before disclosure.

#### Scenario: Matching artifact is restricted
- **WHEN** a vector belongs to an artifact the caller cannot currently read
- **THEN** its reference, snippet, metadata, score, and existence are omitted even if its vector remains pending cleanup

### Requirement: Lifecycle-aware asynchronous indexing
Kamaru SHALL index existing/new active artifacts asynchronously and SHALL make stale, expired, or deleted artifacts ineligible immediately through lifecycle checks; immutable artifacts do not have changed-content states.

#### Scenario: New artifact awaits indexing
- **WHEN** an artifact commits before its embedding work completes
- **THEN** exact/metadata/text retrieval remains available and semantic status reports pending work rather than false index completeness

#### Scenario: Artifact is deleted before cleanup
- **WHEN** a deleted artifact's vector has not yet been removed
- **THEN** semantic search cannot return it and bounded cleanup subsequently removes the stale vector

### Requirement: Bounded provider and search resources
Kamaru SHALL enforce text/token, batch, candidate, page, provider rate/concurrency, vector-storage, and time limits with cancellation and safe resource errors.

#### Scenario: Query exceeds token capacity
- **WHEN** query or document text exceeds the configured model/token limit
- **THEN** Kamaru rejects it or applies its explicit bounded chunking policy and never silently truncates it

#### Scenario: Search is cancelled
- **WHEN** cancellation occurs during embedding or vector querying
- **THEN** active provider/database work is aborted and no partial result is returned

### Requirement: External-call and indexing audit evidence
Kamaru SHALL record provider/model/configuration identity, request references, usage, retries, index/lifecycle status, timings, and safe errors without credentials or unbounded raw query/artifact text.

#### Scenario: Provider call fails authentication
- **WHEN** an external provider rejects a credential
- **THEN** the audit event identifies safe provider/configuration/outcome metadata but contains no credential or authorization header

### Requirement: Explicit unavailable semantic states
Semantic search SHALL report unconfigured, pending/failed indexing, provider-unavailable, timeout, cancelled, and identity-mismatch states distinctly while preserving non-semantic retrieval.

#### Scenario: Tenant has no embedding configuration
- **WHEN** `semantic_search` is invoked before configuration activation
- **THEN** it returns `embedding_not_configured` and exact, metadata, and authorized text search continue to operate

### Requirement: Stable non-disclosing materialized cursors
First-page search SHALL materialize a bounded expiring candidate set with original chunk/artifact ranks/scores, exclude later inserts, reauthorize every page, and return generic `semantic_cursor_stale` if any not-yet-returned candidate becomes ineligible.

#### Scenario: Later artifact is inserted
- **WHEN** a new artifact is indexed after cursor creation
- **THEN** continuation retains original ordering/scores and does not include the new artifact

#### Scenario: Pending candidate loses eligibility
- **WHEN** a not-yet-returned materialized candidate is deleted or loses source/session authorization
- **THEN** the response is generic `semantic_cursor_stale` with no member, reason, removed count, rank-gap, snippet, score, or metadata disclosure; the accepted one-bit aggregate stale/not-stale signal is documented rather than called absolute non-disclosure

#### Scenario: Candidate ceiling prevents enumeration
- **WHEN** the configured candidate ceiling stops full authorized-candidate enumeration
- **THEN** `complete` is false; after retained candidates are exhausted no next cursor is returned and the caller must narrow filters or minimum score

### Requirement: Deterministic best-chunk artifact results
Versioned text/chunk projections SHALL produce deterministic bounded records, reject unsupported ceilings without silent truncation, rank each artifact by its best chunk, and deduplicate all other chunks before ranking.

#### Scenario: Multiple chunks match one artifact
- **WHEN** several chunks of the same artifact are similar to a query
- **THEN** only the best chunk selected by descending unrounded similarity, ascending chunk index, then ascending text digest contributes one artifact result and stable rank

### Requirement: Vector storage limits and index acceptance
Initial exact-search storage SHALL use `vector` within the pinned pgvector release's actual supported dimensions. The 2,000-`vector`/4,000-`halfvec` figures SHALL apply only to optional ANN/product acceptance evaluation, not be described as exact-search storage limits. `halfvec` SHALL be a distinct explicitly configured identity with precision/recall evidence; Kamaru SHALL reject configurations outside its accepted storage/product profile and forbid silent quantization or ANN substitution.

#### Scenario: Requested dimensions exceed storage support
- **WHEN** a provider/model configuration exceeds the selected pinned pgvector storage capability or accepted optional index/product profile
- **THEN** activation fails explicitly without truncating, casting, or mixing dimensions

### Requirement: Exact semantic threshold comparison
`min_score` SHALL compare the exact parsed decimal cutoff inclusively against unrounded similarity before six-place display rounding, with exact-cutoff equality accepted.

#### Scenario: Unrounded score meets the exact cutoff
- **WHEN** a candidate's unrounded similarity is equal to or greater than the parsed `min_score` but its six-place display string differs
- **THEN** filtering uses the unrounded comparison and neither ranking nor eligibility is based on the rounded display string
