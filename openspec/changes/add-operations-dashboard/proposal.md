## Why

Users need to inspect and control asynchronous work, session artifacts, audit evidence, and tenant embedding configuration from the initial dashboard. This change adds operational visibility while preserving safe errors, evidence integrity, and authorization boundaries.

## What Changes

- Add execution/session status, safe error inspection, polling, and authorized cancellation screens.
- Add session/artifact metadata, provenance/lifecycle inspection, and explicit artifact deletion.
- Add structured audit filtering, event inspection, integrity status, and authorized NDJSON download.
- Add set-once embedding provider/model configuration, indexing status, and credential rotation forms.
- Exclude visual graph exploration, LLM-assisted audit interpretation, and embedding migration/reindexing.

## Capabilities

### New Capabilities

- `execution-memory-operations-ui`: Browser inspection/cancellation of executions and lifecycle management of session artifacts.
- `audit-embedding-operations-ui`: Authorized structured-audit operations and set-once embedding configuration.

### Modified Capabilities

None. This change consumes existing runtime services and adds no parallel API or authorization model.

## Impact

Adds operational LiveViews, download handling, common components, and browser/integration tests. Depends on `add-dashboard-foundation`, `add-execution-api`, `add-artifact-memory`, `add-structured-audit`, and `add-semantic-memory`.
