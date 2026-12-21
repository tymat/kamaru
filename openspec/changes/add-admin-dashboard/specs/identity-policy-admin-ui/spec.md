## ADDED Requirements

### Requirement: Capability-scoped account administration
Account screens SHALL require `accounts.manage` and SHALL support tenant-scoped creation, non-escalating role assignment, enable/disable, one-time temporary credentials, dependent-session/token impact review, and the confirmed expected-version identity-service erasure operation. Account/role/token creation SHALL use bounded mutation IDs and exact normalized-request replay.

#### Scenario: Administrator creates an account
- **WHEN** a valid form supplies normalized email, display name, and an enabled role version
- **THEN** the service creates the account and returns a one-time temporary credential requiring password change

#### Scenario: Assigned role version becomes ineligible
- **WHEN** an account's assigned role or exact role version is disabled after assignment
- **THEN** subsequent requests and execution-eligibility checks deny that authority until an eligible version is deliberately assigned; historical evidence remains unchanged

#### Scenario: Administrator disables an account
- **WHEN** a confirmed disable action succeeds
- **THEN** current authentication behavior denies new access and dependent revocation/cancellation is audited without deleting historical identities

### Requirement: Custom role and template administration
Role screens SHALL require `roles.manage`, offer copyable baseline templates, restrict selections to registered capabilities within the actor's current delegable set, and publish immutable role versions.

#### Scenario: Custom role is cloned
- **WHEN** an administrator copies a baseline template and changes selected capabilities
- **THEN** a new custom role/version is created without modifying the baseline or existing assignments

#### Scenario: Direct role event is unauthorized
- **WHEN** a browser submits a role mutation without current `roles.manage` or with unknown capabilities
- **THEN** the service rejects it and no role version changes

### Requirement: Scoped token administration with one-time secrets
Token screens SHALL require `tokens.manage`, restrict capability/ontology scopes to both the selected account's role and actor's delegable boundary, additionally require `accounts.manage` for cross-account creation, support expiration/revocation, and reveal plaintext only once.

#### Scenario: Token is created and revisited
- **WHEN** an administrator creates a valid scoped token and later revisits its list/detail page
- **THEN** only public reference, scope, lifecycle, and safe last-use metadata remain visible; plaintext cannot be recovered, and an exact mutation retry returns `credential_reveal_unavailable` rather than the secret

#### Scenario: Credential reveal is lost
- **WHEN** account/token creation committed but its one-time plaintext reveal was not confirmed
- **THEN** the stranded credential is revoked, token recovery creates a new token under a new mutation ID, and account recovery replaces only that account's credential without creating another account

#### Scenario: Account erasure is confirmed
- **WHEN** an administrator supplies the current account version and action-bound confirmation
- **THEN** the identity service disables/revokes/cancels/cleans up through ordinary operations, restricts mutable mappings, and leaves original audit bytes and chain links unchanged

#### Scenario: Excessive scope is submitted
- **WHEN** hidden or forged form fields request authority beyond the account role or actor's delegable boundary, or target another account without `accounts.manage`
- **THEN** the identity service rejects creation and no usable token is issued

### Requirement: Unordered whole-ontology policy forms
Policy screens SHALL expose only stable ontology, capability, scope constraints, explicit allow/deny, and immutable versions, with no priority, first-match, or fine-grained resource controls.

#### Scenario: Deny and allow are both displayed
- **WHEN** a policy version contains matching allow and deny rules
- **THEN** the summary explains and previews denial independent of storage/display order

#### Scenario: Fine-grained rule is attempted
- **WHEN** a form or forged event supplies an entity, relationship, triple, property, or priority restriction
- **THEN** validation rejects it without publishing a policy version

### Requirement: Audited version-safe administration
Administrative mutations SHALL use tenant derivation, CSRF/origin checks, bounded inputs, expected versions where applicable, confirmation for sensitive changes, and structured audit references.

#### Scenario: Two administrators edit shared state
- **WHEN** one administrator submits an action using a superseded expected version
- **THEN** Kamaru returns a conflict and requires review rather than silently overwriting the newer state
