## Why

The administration dashboard covers interactive administration, but repeatable environment setup and definition deployment also need a supported noninteractive interface. Operators and CI systems must be able to validate, review, deploy, resume, and inspect changes without automating LiveView events, connecting directly to PostgreSQL, or bypassing delegated authorization and audit evidence.

## What Changes

- Add a versioned `/api/v1/admin` HTTP/JSON administration API for the deployment-facing subset of existing identity, snapshot, access-pattern, rule, policy, and default-selection services.
- Add a native Elixir `kamaru` CLI distributed in a pinned container image, with environment/file token input, TLS verification, stable JSON output, documented exit codes, bounded retries, and no required host language runtime.
- Add versioned JSON deployment bundles for ontologies, RDF snapshots, access patterns, reasoning rules, custom roles, whole-ontology policies, and default-snapshot selections.
- Add `deploy validate`, `deploy plan`, `deploy apply`, and `deploy status` workflows with exact file/content digests, server-side validation, tenant-bound plans, deterministic idempotency keys, expected versions, fail-fast ordering, and resumable status.
- Report partial application honestly. Do not claim cross-resource atomicity, automatically delete immutable versions, promote a default after a failed action, or introduce arbitrary Elixir/host-code deployment.
- Exclude account, API-token, password, embedding-credential, execution, memory, and audit administration from version 1 deployment bundles; their existing dashboard or orchestrator interfaces remain authoritative.

## Capabilities

### New Capabilities

- `administration-http-api`: Authenticated, capability-scoped, idempotent machine administration for deployment resources, using existing domain services and structured errors/audit evidence.
- `administration-cli`: Containerized noninteractive command-line authentication, transport, output, retry, status, and secret-handling behavior.
- `deployment-bundles`: Versioned declarative bundles, content-bound deployment plans, ordered application, conflict handling, resume behavior, and partial-deployment reporting.

### Modified Capabilities

None. This change consumes existing identity, authorization, snapshot, access-pattern, rule, audit, and Phoenix HTTP capabilities without changing their domain semantics.

## Impact

Adds an authenticated administrative route scope and machine-readable OpenAPI contract, CLI escript/container packaging, JSON Schemas for bundles/plans/output, deployment orchestration, and API/CLI/security/resume tests. It depends on `add-execution-api`, `add-tenant-identity-access`, `add-ontology-snapshots`, `add-structured-audit`, `add-ontology-access`, and the rule-definition portion of `add-km-reasoning`. It can be implemented independently of the dashboard feature changes and is included in whole-system validation.
