## Why

Kamaru's server-side execution needs durable cross-turn memory so models can reuse result sets, subgraphs, proofs, and computed values without retaining intermediate data in context. This change adds that memory with explicit serialization, authorization, lineage, and lifecycle semantics.

## What Changes

- Add versioned serializable artifact values and opaque tenant/session-bound references.
- Persist bounded artifact payloads and metadata across turns and server restarts.
- Add DSL operations for storing, loading, metadata filtering, exact retrieval, and text search.
- Record provenance, trust, source snapshots, dependencies, expiration, and deletion tombstones.
- Propagate retraction/expiration/deletion staleness and make memory commits atomic with successful executions.

## Capabilities

### New Capabilities

- `durable-artifacts`: Versioned immutable artifact payloads, opaque references, provenance, and durable authorized retrieval.
- `artifact-retrieval-lifecycle`: Metadata/text discovery, dependency staleness, expiration, deletion, and storage quotas.

### Modified Capabilities

None. Semantic vector retrieval is introduced separately by `add-semantic-memory`.

## Impact

Adds artifact codecs, local payload storage, metadata/lineage schemas, DSL memory operations, cleanup workers, migrations, and tests. Depends on `add-execution-api`, `add-ontology-snapshots`, `add-tenant-identity-access`, and `add-structured-audit`. Does not add shared assertion overlays, embedding providers, or arbitrary BEAM-term serialization.
