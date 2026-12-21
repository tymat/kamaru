## Why

Query, traversal, reasoning, memory, and audit all require reproducible ontology inputs. Kamaru must therefore own immutable RDF snapshot ingestion, indexing, identity, and selection before those features are implemented.

## What Changes

- Accept bounded RDF imports, parse them in isolated work, and store canonical immutable payloads on local filesystem storage.
- Derive stable content identities and create a new snapshot version for every import.
- Build PostgreSQL graph indexes and expose a narrow internal graph-read contract for ontology operations.
- Add snapshot status, per-tenant default selection, explicit selection, and session-pinning contracts.
- Support RDF-compatible export of exact snapshots and bounded lifecycle cleanup of unused artifacts.

## Capabilities

### New Capabilities

- `ontology-snapshots`: Immutable, content-identified RDF snapshot import, storage, export, and selection.
- `graph-indexing`: PostgreSQL graph indexes and bounded, snapshot-pinned graph reads.

### Modified Capabilities

None. Session creation is implemented by the later execution API using these selection contracts.

## Impact

Adds RDF dependencies, filesystem storage adapters, snapshot and graph schemas, ingestion workers, internal read APIs, migrations, and conformance tests. Depends on `bootstrap-core-runtime` and `add-postgresql-foundation`; does not add ontology authorization, execution endpoints, or reasoning.
