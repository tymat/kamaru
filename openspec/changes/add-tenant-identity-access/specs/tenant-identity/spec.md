## ADDED Requirements

### Requirement: Tenant-scoped accounts
Accounts SHALL have random opaque UUIDs from creation, belong to exactly one tenant, have a normalized tenant-unique email and enabled status, and SHALL NOT be transferable between tenants. Mutable email/display-name mappings SHALL remain outside immutable audit events.

#### Scenario: Same email exists in two tenants
- **WHEN** two tenants independently create accounts using the same normalized email
- **THEN** each tenant has a distinct account and neither can authenticate into the other tenant

#### Scenario: Disabled account is used
- **WHEN** a request presents credentials for a disabled account
- **THEN** authentication fails without revealing whether the account or credential was invalid

### Requirement: Versioned custom roles and templates
Authorized administrators SHALL be able to create user-defined tenant roles with explicit registered capabilities, and the system SHALL provide copyable baseline templates for administration, ontology publication, execution, audit inspection, and operations observation.

#### Scenario: Custom role is created from a template
- **WHEN** an administrator creates a role from the orchestrator-execution template and removes a capability
- **THEN** the new role contains only the selected valid capabilities and does not alter the template

#### Scenario: Role contains an unknown capability
- **WHEN** a role definition includes an unregistered capability or implicit wildcard
- **THEN** validation rejects it with a structured error

#### Scenario: Role version is assigned
- **WHEN** an account or token is assigned a role
- **THEN** the assignment records an immutable role version, subsequent role edits create a new version without changing that assignment, and disabling the assigned version makes it ineligible

### Requirement: Scoped revocable API tokens
API tokens SHALL belong to one tenant and account, carry an explicit role or narrower capability and ontology scope, support expiration and revocation, and SHALL be stored only as versioned keyed HMAC-SHA-256 verifiers with deployment-managed rotating keys.

#### Scenario: Token is created
- **WHEN** an authorized administrator creates a token narrower than the account role
- **THEN** the plaintext secret is returned once and persisted records contain only its public reference, versioned HMAC verifier/key identifier, scope, and lifecycle metadata

#### Scenario: Token expires or is revoked
- **WHEN** an expired, revoked, or dependent-disabled token is presented
- **THEN** authentication fails with the same external invalid-credential response as an unknown token

#### Scenario: Token scope exceeds account authority
- **WHEN** token creation requests capabilities or ontology scope not granted to its account role
- **THEN** creation fails without issuing a usable secret

#### Scenario: Actor attempts to delegate beyond its own authority
- **WHEN** role assignment or token creation includes capabilities or ontology scope outside the actor's current delegable boundary, or targets another account without `accounts.manage`
- **THEN** creation/assignment is rejected without issuing a usable secret or changing the assignment

### Requirement: Non-disclosing token authentication
Token authentication SHALL validate format, current account and tenant status, exact assigned role-version eligibility, token status, expiration, and revocation and SHALL NOT disclose which validation failed.

#### Scenario: Malformed token is presented
- **WHEN** the token parser receives a malformed or unsupported credential
- **THEN** it returns the standard invalid-credential outcome without a database lookup based on unbounded input

#### Scenario: Valid token is presented
- **WHEN** a current valid token is authenticated
- **THEN** Kamaru returns a principal bound to its tenant, account, role version, token reference, and effective scope without exposing the secret hash

### Requirement: Separate administrative capabilities
Account, role, token, ontology administration, definition publication, audit, execution, and memory capabilities SHALL be distinct and SHALL NOT imply one another.

#### Scenario: Token administrator lacks ontology access
- **WHEN** a principal has `tokens.manage` but no `ontologies.read` grant for an ontology
- **THEN** it can perform authorized token administration but cannot read that ontology

#### Scenario: Definition publisher lacks execution authority
- **WHEN** a principal has only `definitions.publish` and an ontology administrative grant
- **THEN** it cannot submit execution programs solely by virtue of publication authority

#### Scenario: Role administrator lacks policy administration
- **WHEN** a principal has `roles.manage` but lacks `policies.manage`
- **THEN** it can administer custom roles but cannot publish or change whole-ontology policy versions

### Requirement: Controlled initial provisioning
Initial tenant-administrator provisioning SHALL use an explicit containerized setup operation and SHALL NOT be available as unauthenticated self-registration.

#### Scenario: Clean deployment is provisioned
- **WHEN** an operator runs the documented setup command with valid bootstrap inputs
- **THEN** it creates the initial tenant and an enabled administrator without exposing a public registration endpoint

### Requirement: Account-erasure requests preserve audit integrity
An invocable identity-service account-erasure operation SHALL require `accounts.manage`, expected current account version, and action-bound confirmation. It SHALL disable the account, revoke API/web credentials, safely cancel work, invoke ordinary owned-session cleanup, and remove or restrict mutable email/display-name mappings according to policy without rewriting or pseudonymizing identifiers inside existing audit events.

#### Scenario: Account profile is erased
- **WHEN** an eligible account-erasure request completes
- **THEN** dependent credentials/work/sessions follow their ordinary revocation/cancellation/cleanup contracts, mutable identity mappings are removed or restricted outside audit, and historical event identifiers, bytes, digests, and chain links remain unchanged
