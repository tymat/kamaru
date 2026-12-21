## ADDED Requirements

### Requirement: Supervised versioned PostgreSQL persistence
The application SHALL run a supervised Ecto repository backed by the pinned containerized PostgreSQL service and SHALL apply domain changes through versioned migrations.

#### Scenario: Application starts with a healthy database
- **WHEN** the application starts with valid database configuration and pending migrations have been applied
- **THEN** the repository is available under supervision and a trivial health query succeeds

#### Scenario: Application starts without database access
- **WHEN** PostgreSQL is unavailable or its configuration is invalid
- **THEN** startup or the documented health check fails visibly and no host database fallback is used

### Requirement: Reviewed forward migrations
Schema changes SHALL use versioned Ecto migrations, and each migration introducing tenant-owned data SHALL include its foreign keys, indexes, RLS policy, and runtime grants in the same reviewed change.

#### Scenario: Domain migration is applied
- **WHEN** migrations run against an empty PostgreSQL database using the migration role
- **THEN** they create the declared schema, constraints, indexes, policies, and grants in deterministic version order

#### Scenario: Tenant table omits isolation
- **WHEN** the schema test registry finds a tenant-owned table without forced RLS and a tenant policy
- **THEN** the containerized schema verification fails

### Requirement: Explicit domain store boundaries
Application data access SHALL go through tenant-aware domain store modules rather than unscoped queries in DSL evaluators, web controllers, or API handlers.

#### Scenario: Store call has no tenant context
- **WHEN** a domain store function is invoked without a valid tenant context
- **THEN** it rejects the call before executing application-data SQL

#### Scenario: Domain transaction fails
- **WHEN** a callback within a tenant transaction returns the documented error or raises
- **THEN** all database changes in that callback roll back and the structured error is returned

### Requirement: Bounded and cancellable database work
Database calls SHALL use system-configured finite statement and lock timeouts and SHALL support cancellation through PostgreSQL's cancellation mechanism.

#### Scenario: Query exceeds its statement timeout
- **WHEN** PostgreSQL interrupts a query at its configured statement timeout
- **THEN** the store returns a stable timeout error without reporting successful completion

#### Scenario: Running query is cancelled
- **WHEN** its execution context is cancelled while a query is active
- **THEN** Kamaru requests PostgreSQL cancellation and returns a stable cancellation error

### Requirement: Controlled pgvector availability
The containerized PostgreSQL image SHALL provide a pinned compatible pgvector extension, installable only by the controlled migration role.

#### Scenario: Migration enables pgvector
- **WHEN** the pgvector verification migration runs with migration privileges
- **THEN** the database reports the expected vector extension and vector type

#### Scenario: Runtime role attempts extension installation
- **WHEN** the ordinary application runtime role attempts to install a PostgreSQL extension
- **THEN** PostgreSQL denies the operation

### Requirement: Containerized database verification
Persistence tests SHALL run inside Docker against real PostgreSQL and SHALL include rollback, timeout, cancellation, constraint, and schema-policy verification.

#### Scenario: Contributor runs persistence checks
- **WHEN** the documented database test command runs
- **THEN** it exercises actual PostgreSQL behavior inside containers and returns the true test result without installing host dependencies
