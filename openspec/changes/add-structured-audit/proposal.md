## Why

Authorization, execution, reasoning, memory, and external-provider activity need one tamper-evident, machine-readable evidence contract. Establishing it before those integrations prevents incomplete or incompatible audit trails.

## What Changes

- Add versioned structured audit events with tenant, delegated authority, policy, resource, lineage, and outcome fields.
- Provide an append-only internal recorder and tenant-authorized inspection and JSON-export contracts.
- Record denials, failures, cancellation, resource usage, external calls, and references to exact inputs and outputs.
- Protect secrets and payload contents while retaining reproducible identifiers and digests.
- Define evidence immutability and separation of later derived interpretations from original audit records.

## Capabilities

### New Capabilities

- `structured-audit`: Versioned, tenant-scoped, append-only machine-readable evidence and authorized retrieval.

### Modified Capabilities

None. Later features add domain event producers without changing the core evidence contract.

## Impact

Adds audit schemas, append and query APIs, digest-chain verification, export support, migrations, and integration tests. Depends on `add-postgresql-foundation` and `add-tenant-identity-access`; does not implement reasoning explanations or an LLM interpretation service.
