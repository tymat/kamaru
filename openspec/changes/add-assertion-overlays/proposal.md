## Why

Models need to carry new claims into later reasoning without silently modifying trusted ontology data. Session-private assertion overlays provide that capability with explicit trust, provenance, validation, and versioned concurrency controls.

## What Changes

- Add session-private, single-writer, versioned model-assertion overlays.
- Validate RDF assertion terms and schema compatibility against the pinned base snapshot.
- Add atomic assertion/retraction with optimistic version checks and explicit overlay snapshots.
- Assign runtime-controlled untrusted provenance and prevent executable interpretation of retrieved text.
- Expose exact overlay selection and dependency invalidation contracts for reasoning and artifacts.

## Capabilities

### New Capabilities

- `session-assertion-overlays`: Private versioned assertion/retraction state, trust metadata, and optimistic single-writer updates.
- `assertion-validation`: Bounded RDF/schema validation and explicit, provenance-aware reasoning selection.

### Modified Capabilities

None. Shared overlays and base-ontology mutation remain outside the initial release.

## Impact

Adds overlay/assertion schemas, DSL overlay operations, validation, dependency propagation, migrations, and adversarial tests. Depends on `add-artifact-memory`, `add-ontology-snapshots`, `add-execution-api`, and `add-tenant-identity-access`; reasoning consumes exact overlay versions but is implemented separately.
