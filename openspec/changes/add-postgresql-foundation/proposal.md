## Why

Kamaru needs a shared persistence and tenant-isolation foundation before identity, ontology, memory, execution, and audit contributors can work independently. This change establishes those primitives without implementing any higher-level feature.

## What Changes

- Add Ecto and PostgreSQL integration, supervised repositories, migration conventions, and containerized database checks.
- Add tenant identifiers and mandatory tenant-aware database contexts for all application data.
- Enforce PostgreSQL row-level security as defense in depth alongside application scoping.
- Verify pgvector availability for a later semantic-memory change without creating semantic indexes.
- Define migration, transaction, connection, cancellation, and test-isolation contracts used by subsequent changes.

## Capabilities

### New Capabilities

- `postgresql-persistence`: Versioned Ecto/PostgreSQL persistence infrastructure, migrations, and transaction behavior.
- `tenant-data-isolation`: Mandatory tenant context and database-enforced row isolation for tenant-owned records.

### Modified Capabilities

None. All requirements are introduced by active changes.

## Impact

Adds Ecto dependencies, repository and migration modules, database configuration, tenant-context APIs, RLS helpers, and integration tests. Depends on the Docker and OTP scaffold from `bootstrap-core-runtime`; introduces no accounts, RDF behavior, HTTP routes, or dashboard behavior.
