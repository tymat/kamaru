## ADDED Requirements

### Requirement: Versioned authenticated administration API
Kamaru SHALL expose the deployment-facing administration subset beneath `/api/v1/admin` using ordinary bearer API-token authentication, delegated principals, versioned JSON envelopes, and the normative administration OpenAPI contract, while preserving existing orchestrator session/execution routes.

#### Scenario: CLI obtains target metadata
- **WHEN** an authenticated caller requests administration metadata
- **THEN** Kamaru returns its tenant identity, supported API/DSL/AST/rule versions, and safe administrative limits without secrets or cross-tenant data

#### Scenario: Caller claims another tenant
- **WHEN** a request supplies a tenant/account/role field or identifier outside its verified delegated principal
- **THEN** the server ignores or rejects the claimed authority and applies only the authenticated token's tenant and scope

### Requirement: Existing capability and policy enforcement
Every administration endpoint SHALL recheck its exact existing capability and applicable whole-ontology policy on every request, and SHALL NOT introduce CLI-only privileges or implicit capability inheritance.

#### Scenario: Import-only principal reads an existing snapshot
- **WHEN** a principal with `ontologies.import` but without `ontologies.read` or its matching ontology policy requests an existing ontology or snapshot status
- **THEN** the request is denied or non-disclosed according to the contract; creation/initial-import authority and an import acceptance response create no read exception

#### Scenario: Executor attempts definition publication
- **WHEN** a token has execution authority but lacks `definitions.publish` or its matching ontology allow
- **THEN** the administration API denies publication and records safe denial evidence without creating a definition

#### Scenario: Role administrator attempts policy replacement
- **WHEN** a principal has `roles.manage` but lacks `policies.manage`
- **THEN** role operations remain available according to scope while policy validation/publication is denied

#### Scenario: Cross-tenant resource is referenced
- **WHEN** a request references another tenant's ontology, snapshot, role, token, upload, or definition
- **THEN** the API returns the contract's non-disclosing unavailable/denial outcome and no resource is changed

### Requirement: Idempotent administration mutations
Every administration mutation SHALL require a bounded `Idempotency-Key`, durably bind it to tenant/account/token/operation/resource identity and exact request/payload fingerprint, and return the original result for an identical retry.

#### Scenario: Identical publication is retried
- **WHEN** the same authorized request and key completes or is retried concurrently after an ambiguous response
- **THEN** at most one immutable version is created and each identical retry returns that original resource/result

#### Scenario: Key is reused for different content
- **WHEN** an existing key is presented with a changed body, source digest, upload digest, operation, or resource identity
- **THEN** Kamaru returns 409 `idempotency_conflict` and performs no new mutation

### Requirement: Server-validated immutable definition publication
The API SHALL provide exact lookup and non-mutating validation for access patterns and reasoning rules and SHALL publish only new immutable versions whose normalized metadata and exact source pass the owning DSL/DL-safety/KM validation. Every successful validation SHALL return a server-issued expiring ticket whose digest binds the exact normalized request/source bytes, validator versions, tenant/ontology, and server ticket identity; publication SHALL verify that exact binding and `expires_at`, recheck current authority, and require new validation after any content change or expiry.

#### Scenario: Invalid DSL is validated
- **WHEN** an access pattern contains an unknown operation or invalid parameter schema
- **THEN** validation returns `valid: false`, stable safe `dsl_parse_error` or `dsl_validation_error` diagnostics as applicable, and no usable validation digest or published version

#### Scenario: Valid rule is published
- **WHEN** a new rule envelope passes conservative DL safety and complete pinned-KM compilation and is submitted with its matching validation digest
- **THEN** the API returns its immutable identity, source/AST digests, publisher, and audit reference

#### Scenario: Validation ticket expires or content changes
- **WHEN** publication presents an expired ticket or its normalized request/source no longer exactly matches the validated ticket
- **THEN** publication fails with `invalid_validation_digest`, no version is created, and fresh server validation is required

#### Scenario: Existing identity has different source
- **WHEN** publication reuses an ontology/name/version or rule identity with different content under a new idempotency key
- **THEN** the API returns a conflict and retains the earlier source and AST unchanged

### Requirement: Streamed RDF preflight and asynchronous import
The API SHALL stream bounded Turtle, N-Triples, or RDF/XML uploads into tenant-bound staged storage, verify original-byte SHA-256 through `Content-Digest`, and create asynchronous snapshots only through the explicit import endpoint.

#### Scenario: Upload bytes differ from their digest
- **WHEN** streamed content does not match its declared digest or exceeds a governed byte ceiling
- **THEN** staging fails safely without a usable upload or ready snapshot and no raw local path is exposed

#### Scenario: Import starts from a staged upload
- **WHEN** an authorized caller consumes a valid unexpired upload with an import idempotency key
- **THEN** the API returns 202 and the existing snapshot identity/status for actual parsing, canonicalization, indexing, and ready/failed transitions

#### Scenario: Preflight is mistaken for RDF validation
- **WHEN** a snapshot resource passes only path, media, digest, and size checks
- **THEN** its result says `preflight_only` and does not claim that RDF parsing/canonicalization succeeded or that a snapshot is ready

#### Scenario: Consumed upload is reused
- **WHEN** a different import key attempts to consume an upload already associated with a snapshot
- **THEN** the API returns a conflict and does not create another import from that staged object

### Requirement: Version-safe role and whole-ontology policy administration
The API SHALL support validation, exact lookup, and immutable version publication for custom roles and complete desired whole-ontology policy rule sets using only registered capabilities and supported role/token constraints. Role publication SHALL enforce the identity contract's non-escalating delegable-capability boundary.

#### Scenario: Role contains a wildcard
- **WHEN** a role contains `*`, an unknown capability, or an implicit capability alias
- **THEN** validation rejects it and no role version is published

#### Scenario: Policy rule order changes
- **WHEN** the same desired policy rules are planned or compared in a different array order
- **THEN** canonical comparison treats them as equal and authorization semantics remain deny-over-allow/default-deny

#### Scenario: Unsupported policy granularity is supplied
- **WHEN** a policy contains priority, first-match, entity, relationship, triple, or property restrictions
- **THEN** validation rejects the complete rule set and no policy version changes

#### Scenario: Policy becomes stale before publication
- **WHEN** the current policy version differs from the plan's expected version
- **THEN** publication returns 409 and does not merge, overwrite, or silently preserve rules

### Requirement: Optimistic default-snapshot selection
The API SHALL delegate default changes to the central snapshot service, select only an exact ready snapshot with `ontologies.default.manage`, matching ontology policy, and the current expected ontology version, and SHALL affect only subsequently created sessions.

#### Scenario: Default changes after deployment
- **WHEN** a valid default request commits after all required deployment actions succeed
- **THEN** the response identifies the exact ontology/default/snapshot versions and existing sessions remain pinned

#### Scenario: Read-only principal attempts default selection
- **WHEN** a principal has `ontologies.read` and matching policy but lacks `ontologies.default.manage`
- **THEN** the central service denies the change and retains the current default

#### Scenario: Snapshot is not ready or expected version is stale
- **WHEN** default selection references a processing/failed snapshot or superseded ontology version
- **THEN** no default changes and the API returns the appropriate validation/conflict response

### Requirement: Safe errors and audited resource identity
Administration responses and errors SHALL use stable safe codes/messages/details with request and available audit references, and mutations SHALL record exact actor, resource/version/digest, idempotency fingerprint, and outcome without source/RDF/secrets/local paths. DSL parse/validation failures SHALL use `dsl_parse_error`/`dsl_validation_error`; general role/policy validation SHALL retain `validation_failed`.

#### Scenario: Audit append fails during publication
- **WHEN** the required audit record cannot be appended for a publication or mutable administration change
- **THEN** the associated domain commit fails closed and the API does not report an unaudited committed version

#### Scenario: Caller lacks audit-read authority
- **WHEN** an authorized administrative mutation returns an audit reference to a caller without `audit.read`
- **THEN** the reference does not grant audit inspection and no event payload is included merely for CLI convenience
