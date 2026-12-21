## ADDED Requirements

### Requirement: Mandatory tenant ownership
Every tenant-owned record SHALL have a non-null tenant identifier referencing the tenants table, and every tenant-owned foreign key SHALL preserve the referenced record's tenant.

#### Scenario: Valid tenant-owned record is inserted
- **WHEN** a store inserts a record with its context's valid tenant identifier and same-tenant references
- **THEN** the database accepts the record with all required tenant keys

#### Scenario: Cross-tenant relationship is attempted
- **WHEN** a record references a parent belonging to another tenant
- **THEN** a database constraint rejects it even if the parent UUID is valid

### Requirement: Transaction-local tenant context
Tenant data access SHALL execute in a transaction that validates a canonical tenant UUID in Elixir and sets it as a parameterized transaction-local PostgreSQL setting before application-data statements. RLS SHALL use a regex-guarded/safe parser or equivalent that casts only valid input and otherwise returns NULL.

#### Scenario: Pooled connection is reused
- **WHEN** one pooled connection serves a transaction for one tenant and then a transaction for another
- **THEN** each transaction sees only its own tenant's data and no earlier tenant setting persists

#### Scenario: Tenant setting is missing or malformed
- **WHEN** an RLS-protected statement executes with a missing, NULL, empty, malformed, or otherwise invalid current tenant setting
- **THEN** the policy denies tenant-row access rather than granting unrestricted access

### Requirement: Forced row-level security
Tenant-owned tables SHALL enable and force RLS, and ordinary runtime roles SHALL NOT have table ownership or privileges that bypass it.

#### Scenario: Runtime role reads another tenant's identifier
- **WHEN** an application query names a known record UUID belonging to another tenant
- **THEN** RLS returns no tenant-owned row

#### Scenario: Runtime role attempts cross-tenant write
- **WHEN** an application statement attempts to insert or modify a row with a tenant other than its current context
- **THEN** RLS or a tenant constraint rejects the write

### Requirement: No general isolation bypass
The public tenant-transaction API SHALL NOT expose a caller-selectable option to disable RLS, switch tenants mid-transaction, or execute under a migration role.

#### Scenario: Caller requests an unscoped query
- **WHEN** a caller attempts to use an unscoped or RLS-disabled repository path for tenant data
- **THEN** no such general application path is available and the tenant-aware store rejects the request

### Requirement: Uniform single and multi-tenant enforcement
Single-tenant and multi-tenant deployments SHALL use the same tenant context and RLS enforcement path.

#### Scenario: Deployment has one tenant
- **WHEN** a tenant-owned record is accessed in a single-tenant deployment without its required context
- **THEN** access is still denied rather than optimized into an unscoped query

### Requirement: Tenant-scoped internal work
Asynchronous and system-originated work SHALL carry an explicit verified tenant context and SHALL NOT infer tenant ownership from mutable process state or untrusted parameters.

#### Scenario: Background work resumes
- **WHEN** a queued internal operation resumes with a persisted tenant execution context
- **THEN** its store calls use that exact tenant and cannot read another tenant by changing a job argument

### Requirement: Scheduler and tenant-domain persistence separation
Trusted queue, lease, and fencing records SHALL use a separate narrowly granted non-RLS scheduler schema/role while retaining validated tenant ownership and composite tenant references; tenant-domain tables SHALL retain forced RLS.

#### Scenario: Tenant runtime attempts scheduler access
- **WHEN** an ordinary tenant runtime role attempts to read or mutate scheduler-infrastructure tables
- **THEN** PostgreSQL denies the operation

#### Scenario: Scheduler accesses tenant-domain data
- **WHEN** a leased scheduler job needs tenant-domain data
- **THEN** it opens the normal transaction-local tenant context and remains subject to forced RLS

### Requirement: Narrow atomic-operation role and callable boundaries
Acceptance, cancellation, lease/recovery, fenced terminal commit, and audit append SHALL use the architecture's enumerated logical roles and narrowly parameterized callables. Ordinary tenant runtime roles SHALL have no general scheduler, chain-head, or audit-writer table privilege.

#### Scenario: Acceptance commits queue and audit state
- **WHEN** an execution acceptance requires domain, scheduler, and audit writes
- **THEN** tenant-validated narrow callables participate in one transaction and failure of any required write rolls back the entire acceptance

#### Scenario: Privileged callable receives forged authority
- **WHEN** a caller supplies another tenant, fencing generation, role, or audit actor as a proposed authority field
- **THEN** the callable derives/validates authoritative context and rejects the mismatch rather than granting a general bypass

#### Scenario: Runtime role writes audit or scheduler tables directly
- **WHEN** an ordinary tenant runtime attempts to bypass the enumerated callables
- **THEN** PostgreSQL denies the write; this is tested using the actual runtime role
