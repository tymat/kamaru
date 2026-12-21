## Context

Kamaru's orchestrator acts only with authority delegated by a user. The authorization layer must be usable by HTTP, internal execution, background work, and the dashboard without depending on any of those entry points.

## Goals / Non-Goals

**Goals:**

- Define tenant accounts, custom roles, baseline templates, and scoped API tokens.
- Define an immutable authorization snapshot for each execution.
- Implement deny-over-allow/default-deny whole-ontology policy evaluation.
- Separate administrative and operational capabilities.

**Non-Goals:**

- Autonomous model identities, privilege override, or cross-tenant impersonation.
- Entity-, relationship-, property-, or triple-level rules.
- Rule priorities, first-match behavior, or implicit allow.
- Dashboard presentation and web login mechanics.

## Decisions

### 1. Model accounts, roles, and assignments within one tenant

Accounts have random opaque UUID identity from creation, tenant, normalized unique email, display name, enabled status, and timestamps. Mutable email/display-name mappings remain outside immutable audit events, which retain only stable identifiers and required delegation evidence. Email is an identifier here; password verification belongs to the dashboard foundation. Accounts cannot move between tenants.

Roles have tenant-scoped UUIDs, unique normalized names, descriptions, immutable role versions, enabled status, and a set of named capabilities. Account assignments reference an explicit immutable role version. Publishing a new role version never silently rewrites an existing assignment. Disabling a role or assigned version makes it ineligible until an authorized administrator deliberately assigns an eligible version. Tokens may reference that same role or an explicit narrower subset of its capabilities and ontology bindings. A token cannot refer to a role from another tenant or add capabilities absent from the account's role.

Administrative delegation is non-escalating. A new or changed role version's capabilities must be a subset of the actor's current effective delegable capabilities. Account creation/assignment requires `accounts.manage`, and the assigned role must also fit that boundary. Token creation requires `tokens.manage`; its capability and ontology scopes must fit both the target account's eligible role and the actor's current effective delegable capability/ontology boundary. Creating a token for another account additionally requires `accounts.manage`. These checks are repeated on exact idempotent retry. `policies.manage` can publish grants for any tenant ontology and is therefore root-equivalent for ontology-grant administration; it is not a narrow read-only policy editor and does not itself add an account capability.

Provide copyable baseline templates for tenant administration, ontology publication, orchestrator execution, audit inspection, and operations observation. Templates are starting points, not privileged undeletable roles. Custom roles select only registered capabilities; unknown capabilities are rejected. The exact registry and template membership are fixed in `contracts/capabilities-v1.md`.

### 2. Use explicit capability names and resource grants

Register at least:

- `accounts.manage`, `roles.manage`, `policies.manage`, `tokens.manage`
- `ontologies.read`, `ontologies.import`, `ontologies.default.manage`
- `definitions.publish`
- `executions.create`, `executions.read`, `executions.cancel`
- `memory.read`, `memory.write`, `memory.delete`
- `reasoning.execute`
- `audit.read`, `audit.export`
- `embedding.read`, `embedding.configure`

A capability controls an operation class; ontology policy controls which ontology it applies to. `ontologies.read` is required for query and traversal. `reasoning.execute` additionally permits reasoning, while `memory.*` controls artifacts and overlays. Administrative permissions never implicitly grant `ontologies.read`, `audit.read`, or memory access. Token scopes may only narrow both sets.

Creating a new ontology, including its initial RDF import, requires `ontologies.import` but cannot require a preexisting whole-ontology policy for a resource that does not yet exist. This creation exception does not create an allow rule or grant read, publication, default-selection, or subsequent import authority. Every later operation on the existing ontology uses the normal capability-plus-policy decision.

Whole-ontology policies reference a stable ontology UUID, not a snapshot UUID, so an update does not silently remove authorization. Rules have effect `allow` or `deny`, a capability or explicit capability set, optional role/token scope constraints, and no priority. Policy publication creates an immutable policy version; mutations create a new version. Matching ignores rule order.

### 3. Authenticate API tokens without retaining their secrets

Tokens contain a public UUID reference, a random high-entropy secret, tenant/account/role binding, explicit capability subset, optional ontology UUID allowlist, creation and expiration timestamps, optional revocation timestamp, and optional last-use metadata. Store only a versioned keyed HMAC-SHA-256 verifier using deployment-managed keys outside the database compromise boundary, with key identifiers, rotation, and constant-time verification; the plaintext appears only at creation. Authentication is constant-time at the credential comparison boundary and returns the same external failure for malformed, unknown, expired, revoked, or disabled credentials.

Every authenticated request resolves a `%Kamaru.Auth.Principal{}` containing tenant, account, account role version, token reference when applicable, effective capability set, effective ontology scope, and a unique delegated-authority reference. Principal construction verifies current account, assigned role version, exact originating token or web-session credential, and tenant status on every request. Accepted executions retain their original authorization snapshot as evidence, not continuing permission. One shared current-eligibility predicate is evaluated at lease acquisition, bounded heartbeats, and fenced terminal commit: the tenant and account are enabled; the account still has the unchanged, enabled assigned role version; the exact originating token/web-session credential remains eligible and unexpired/unrevoked; its effective capability and ontology scope still covers the work; the owning session is active; and every current source policy allows the operation. Role reassignment, scope narrowing, source-policy loss, web-session revocation, or credential/account/tenant disablement therefore stops continuation, not just token revocation. Loss safely cancels affected work and prevents fenced side effects; a later execution keeps the original authorization snapshot unchanged for reproducibility, while fresh entry-point requests re-authenticate.

### 4. Make the delegated chain explicit

A delegated principal always identifies a real enabled user account. The orchestrator is a caller using that account's token, not another principal with independent authority. Effective access is the intersection of account role, token scope, ontology policy, and any execution/session restrictions. No model field, DSL value, fine-tuned model identity, or internal request header can broaden it.

For an execution, serialize the authorization snapshot as versioned JSON-compatible data: principal identifiers, role and policy versions, scopes, exact originating token/web-session reference, and creation time. Subsequent asynchronous work uses this snapshot, not ambient process state or new caller-supplied tenant identifiers. The shared current-eligibility predicate above governs all new, queued, running, and committing work; its failure triggers safe audited cancellation. Current eligibility checks do not rewrite the recorded original authorization evidence.

### 5. Use a total, deterministic policy decision function

`Kamaru.Auth.Authorizer.authorize(principal, capability, ontology_id)` returns an allow decision or a structured denial. It selects policy rules matching the principal's tenant, role/token constraints, exact capability, and ontology. Any matching explicit deny wins; otherwise an explicit allow permits only if the capability is already in the principal's effective set and ontology scope; otherwise deny. Ontology existence is not revealed before authorization.

A decision result includes the decision, stable reason code, policy version, and matching allow/deny rule identifiers. These values feed audit events. Named access patterns later further constrain permitted query shapes but never replace or broaden this decision.

### 6. Require administrative authorization for every mutation

Role, token, account, and policy services accept an authenticated principal and check the corresponding capability before exposing resource details. Account and role disabling revokes dependent token usability. Bootstrap provisioning runs as an explicit containerized setup command, creates one initial tenant administrator, and cannot be invoked through an unauthenticated API.

### 7. Centralize resource ownership and operational authority

Sessions and executions have one immutable owning account in their tenant. Submission is owning-account-only: it requires an active owning session, `executions.create`, every statically required operation capability, and all current source policies. Cross-account operational read, cancellation, artifact, evidence-export, and session actions require `accounts.manage` in addition to the otherwise-required domain capability and every current source policy; neither operations authority nor route possession alone suffices. Ordinary owning-account access still requires the domain capability and policies.

Session close requires `executions.cancel`; session delete requires both `executions.cancel` and `memory.delete`. Artifact deletion continues to require `memory.delete`. Cross-account forms of all three additionally require `accounts.manage`. These definitions are consumed by the execution, artifact, and dashboard contracts rather than reinterpreting "current delegated session authority" locally.

### 8. Provide an invocable non-rewriting account-erasure operation

The identity service exposes an authenticated account-erasure operation requiring `accounts.manage`, the expected current account version, and an exact action-bound confirmation. It disables the account, revokes its API credentials and web sessions, safely cancels eligible queued/running work, invokes the ordinary close/delete lifecycle for owned sessions, and removes or restricts mutable email/display-name mappings under policy. It never rewrites, pseudonymizes, or recomputes historical audit event identifiers, bytes, digests, or chain links. The operation and every dependent effect are audited; no autonomous identity or public self-service erasure route is introduced.

## Risks / Trade-offs

- **Whole-ontology grants can expose sensitive inferred content** → Treat derived content as inheriting source restrictions and keep the coarse scope visible in administration.
- **Policy snapshots can diverge from current administration** → Record exact versions; fresh requests use current state and accepted work uses its recorded snapshot.
- **Fine-grained capability names can become inconsistent** → Maintain one registry consumed by role validation, authorizer, API, and dashboard.
- **Custom roles increase administrative complexity** → Supply templates and always test unknown, empty, and overly broad grants.

## Migration Plan

New tables and role-template seeds are introduced through tenant-aware migrations. Later API and dashboard changes use the same principal and authorizer rather than introducing parallel policy stores.

## Open Questions

No behavioral questions remain. Token byte length, HMAC key rotation parameters, and provisioning secrets handling are selected and documented with security tests during implementation.
