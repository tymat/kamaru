## ADDED Requirements

### Requirement: Versioned declarative deployment bundles
Deployment bundles SHALL conform to the normative JSON Schema and semantic rules for exactly seven version 1 kinds: ontology, snapshot, access pattern, reasoning rule, role, whole-ontology policy, and default-snapshot selection.

#### Scenario: Bundle contains all supported resource kinds
- **WHEN** a manifest references valid uniquely keyed resources and exact source files
- **THEN** local validation resolves their dependency graph without requiring target-environment UUIDs for bundle-local references

#### Scenario: Bundle contains duplicate deployment targets
- **WHEN** resources repeat an ontology name or immutable ontology/name/version or role/name/version identity, or declare multiple desired policies/defaults for one ontology
- **THEN** local validation rejects the ambiguous bundle even though resource keys are unique

#### Scenario: Bundle contains unsupported code or fields
- **WHEN** a manifest contains arbitrary Elixir/shell/container configuration, an unknown kind/field/version, or unregistered capability
- **THEN** validation rejects it rather than deploying or ignoring the unsupported behavior

#### Scenario: Bundle contains secret lifecycle configuration
- **WHEN** a manifest attempts to create accounts/tokens, set passwords/provider credentials, or configure embedding providers
- **THEN** version 1 validation rejects the unsupported resource and directs no secret into a plan or audit record

### Requirement: Content-addressed portable source files
Every source-bearing resource SHALL identify a regular file by portable manifest-relative path and lowercase original-byte SHA-256, with snapshot media type where applicable, and the CLI SHALL verify exact bytes before server validation or application.

#### Scenario: Source changes after planning
- **WHEN** an access-pattern, reasoning-rule, or RDF file no longer matches the bundle/plan digest or byte count
- **THEN** apply stops before that action and requires a newly validated plan instead of sending changed content under the old approval

#### Scenario: Path escapes the bundle
- **WHEN** a source path is absolute, contains traversal or backslash/NUL forms, is not a regular file, or resolves through a symlink outside the manifest root
- **THEN** local validation rejects it without reading an arbitrary host file

#### Scenario: Snapshot preflight passes malformed RDF
- **WHEN** original bytes match the declared digest but subsequent RDF parsing fails during import
- **THEN** the earlier preflight remains honestly labelled `preflight_only`, the snapshot becomes failed, and later default selection does not run

### Requirement: Deterministic content- and tenant-bound plans
The CLI SHALL generate a schema-valid plan bound to a deployment UUID, canonical server, tenant UUID/slug, API/language/rule versions, canonical bundle descriptor/digest, ordered resolved actions, original file identities, and expected mutable versions.

#### Scenario: Plan is applied to another target
- **WHEN** the same bundle/plan is presented with a different canonical server or tenant identity
- **THEN** the CLI rejects it before uploading or mutating content rather than substituting target-local resources silently

#### Scenario: Mutable state is persisted
- **WHEN** action state/results or expiring validation tickets change during resume
- **THEN** the immutable `plan_digest` remains stable because only the contract's mutable fields changed

#### Scenario: Caller edits resolved plan content
- **WHEN** an action identity, request digest, expected version, file record, target, or ordering no longer hashes to the plan digest
- **THEN** the CLI rejects the modified plan and does not treat it as authorized deployment intent

### Requirement: Explicit validation and action classification
`deploy validate` and `deploy plan` SHALL perform local checks and authoritative non-mutating server validation whenever required dependencies exist, explicitly mark definition/policy validation that requires a bundle-created ontology or role as `deferred_to_apply`, and classify actions as create, import, publish, select_default, none, or conflict using exact identities and canonical content.

#### Scenario: Immutable version already exists identically
- **WHEN** an exact access-pattern, reasoning-rule, or role identity exists with equivalent normalized content and digest
- **THEN** planning classifies it as `none` and apply does not attempt republication

#### Scenario: Immutable version already exists differently
- **WHEN** an exact immutable identity exists with different content
- **THEN** planning returns a conflict and never edits the old version or silently chooses a newer version

#### Scenario: Policy rules are reordered
- **WHEN** desired and current policy versions differ only in rule array order
- **THEN** canonical comparison classifies the policy as `none` rather than publishing a semantically identical version

#### Scenario: Definition targets a bundle-new ontology
- **WHEN** authoritative validation requires an ontology that the same deployment must first create
- **THEN** validate returns `valid_with_deferred` and a per-resource `deferred_to_apply` result rather than claiming that the definition has passed server validation

#### Scenario: Deferred validation runs during apply
- **WHEN** the required ontology or role creation succeeds during apply
- **THEN** the CLI resolves that action's exact recorded identity and completes server validation before the dependent publication, stopping without that publication or any default change if validation fails

#### Scenario: Plan contains a bundle-created snapshot reference
- **WHEN** a default refers to a snapshot that has no server UUID until its planned import completes
- **THEN** the immutable plan binds the snapshot bundle key/creating action ordinal and apply resolves only that action's verified exact snapshot result

### Requirement: Ordered fail-fast application and default-last promotion
`deploy apply` SHALL verify bundle/plan/target identity, reauthorize and execute each action in plan order, stop on the first unresolved failure, and defer every default-snapshot selection until all non-default actions succeed.

#### Scenario: Reasoning rule publication fails before a default
- **WHEN** an earlier snapshot succeeds but rule publication fails
- **THEN** later policy/default actions remain pending and the prior default remains selected

#### Scenario: Role is referenced by a policy
- **WHEN** a bundle contains a policy constrained to a bundle-local role version
- **THEN** the exact role version resolves and succeeds before the policy is published

#### Scenario: Bundle deploys a new ontology under default deny
- **WHEN** one bundle creates an ontology, supplies its policy, and publishes definitions or imports later snapshots
- **THEN** the policy follows ontology/role dependencies and precedes those policy-protected actions, while a policy revoking the deployer's required authority fails the affected action closed without reordering or override

#### Scenario: Existing sessions outlive deployment
- **WHEN** a new default is selected after successful deployment
- **THEN** existing sessions retain their original snapshots and only new sessions resolve the new default

### Requirement: Idempotent resume with server reconciliation
Every planned mutation SHALL use its deterministic deployment/action idempotency key, and resume SHALL verify actual server state and exact resource identity/digest before skipping, retrying, or advancing.

#### Scenario: Apply crashes after server commit
- **WHEN** the CLI restarts with the same bundle/plan after a response or local state write was lost
- **THEN** identical idempotent retry/reconciliation returns the original result and no duplicate mutation is created

#### Scenario: Concurrent administrator changes expected state
- **WHEN** a policy or ontology current version changes after planning
- **THEN** apply/resume stops with a conflict and requires review of a new plan rather than forcing or merging an update

#### Scenario: Staging or validation ticket expires
- **WHEN** an expirable staged upload or validation digest is no longer accepted, even though all original content and plan identities remain unchanged
- **THEN** the CLI stops with a conflict and requires a new plan rather than substituting a refreshed transient identity

### Requirement: Honest partial application without automatic rollback
The CLI SHALL retain and report exact per-action outcomes for partially applied deployments, SHALL NOT delete or roll back committed immutable resources, and SHALL support forward-only resume or a new versioned plan.

#### Scenario: Mid-deployment failure is inspected
- **WHEN** one or more actions succeeded and a later action failed
- **THEN** `deploy status` returns partial with succeeded/failed/pending actions, exact resource/audit references where available, and no false all-or-nothing claim

#### Scenario: Operator chooses not to resume
- **WHEN** an operator abandons a partially applied plan
- **THEN** Kamaru retains prior immutable versions and audit evidence and performs no automatic deletion, policy restoration, or default reversal

#### Scenario: Plan file is lost
- **WHEN** an operator creates an unrelated new plan after losing the original deployment identity
- **THEN** the CLI does not claim idempotent continuity for new snapshot imports and reports actual newly resolved/created versions honestly
