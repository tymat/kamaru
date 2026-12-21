## Why

Natural-language memory discovery is a first-release differentiator, but it must work offline and never mix embedding spaces or bypass artifact authorization. This change adds tenant-specific provider configuration and semantically indexed artifact retrieval.

## What Changes

- Add local offline, OpenRouter, and generic HTTP embedding-provider adapters.
- Add set-once per-tenant provider/model configuration and credential rotation through a dashboard-consumable service.
- Pin every vector index to exact embedding configuration, dimensions, normalization, metric, and schema version.
- Index authorized artifact text and provide bounded natural-language candidate discovery with provenance.
- Enforce tenant isolation, cancellation, quotas, secret protection, and no silent provider/model fallback.

## Capabilities

### New Capabilities

- `embedding-provider-configuration`: Set-once tenant embedding identity, local/offline and external adapters, and credential rotation.
- `semantic-artifact-retrieval`: Configuration-pinned vector indexing and authorized natural-language artifact discovery.

### Modified Capabilities

None. Model/provider migration and reindexing remain deferred.

## Impact

Adds embedding adapters, a pinned local inference container, configuration and vector schemas, indexing workers, DSL/search operations, migrations, and integration tests. Depends on `add-artifact-memory`, `add-postgresql-foundation`, `add-tenant-identity-access`, `add-execution-api`, and `add-structured-audit`.
