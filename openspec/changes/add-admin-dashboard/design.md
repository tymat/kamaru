## Context

The identity, snapshot, access-pattern, and rule services define all administration semantics. The dashboard exposes those services through explicit forms and immutable version views; it must not create client-side shortcuts or parallel configuration records.

## Goals / Non-Goals

**Goals:**

- Provide usable account/role/token/policy administration.
- Provide safe asynchronous RDF imports, version/default management, and canonical export.
- Provide plain-source access-pattern and rule publication with precise diagnostics.

**Non-Goals:**

- Visual ontology editing/exploration, visual DSL builder, or raw SPARQL console.
- Fine-grained ACLs, rule priorities, direct base mutation, or definition editing in place.
- New administration capabilities or hidden shared overlays.

## Decisions

### 1. Add capability-scoped identity screens

Under `/t/:tenant_slug/admin`, register accounts, roles, tokens, and policies. Each mount checks its corresponding read/manage capability and each event rechecks it. Account forms create normalized email/display-name records, generate a one-time temporary password with mandatory change, assign valid role versions, enable/disable accounts, and invoke the identity service's confirmed expected-version account-erasure operation. Role assignment/creation is non-escalating under the identity contract. Disabling shows dependent active-token/web-session impact and requires confirmation; it never deletes audit identities. Erasure disables/revokes/cancels/cleans up through ordinary services and restricts mutable mappings without changing audit bytes.

Role screens list/copy baseline templates and custom roles, edit registered capability checkboxes, validate nonempty understandable names, and publish new immutable versions. Assignment forms resolve current role versions explicitly. Deleting audit-referenced roles is not offered; disable instead.

Token forms select an account, expiration, role-compatible capability subset, and ontology UUID subset. Scopes fit both the target role and the actor's current delegable boundary; cross-account creation additionally requires `accounts.manage`. The plaintext token is shown once after creation with no subsequent reveal or browser persistence. Lists show public reference, scope summary, expiry, last-use metadata, and revocation state only. Revocation requires confirmation and immediately invokes the identity service's new-work denial/safe-cancellation behavior.

### 2. Visualize policy semantics without rule ordering

Policy forms select an ontology UUID, registered capability or explicit capability set, role/token scope constraints, and `allow` or `deny`. There is no priority, drag ordering, first-match toggle, or fine-grained entity/property selector. Publication creates an immutable policy version; prior versions remain inspectable for evidence.

The policy summary groups explicit denies and allows and explains deny-over-allow/default-deny in text. An optional dry-run authorization check evaluates a selected account/token/capability/ontology without executing an ontology operation and displays matched rule IDs/policy version only to authorized policy administrators. Publication and disable/revoke changes require confirmation and display the resulting audit reference.

### 3. Stage RDF import and display asynchronous status

Snapshot screens list existing ontologies and immutable versions only for principals with `ontologies.read` and applicable whole-ontology policy. New-ontology creation/initial import alone uses `ontologies.import` without requiring a policy for a resource that does not yet exist; subsequent imports require `ontologies.import` plus applicable policy, and import authority grants no existing-resource read/status exception. Import forms accept an ontology name or existing ontology UUID plus one Turtle, N-Triples, or RDF/XML file within displayed configured byte limits. Browser extension/media checks are advisory; the ingestion service performs authoritative parsing and limits.

Uploads stream to the staging service rather than LiveView memory or arbitrary filesystem paths. Successful staging returns a snapshot UUID in `uploading`/`processing`; the screen uses bounded periodic refresh for status, triple count, digest, safe validation diagnostics, and ready/failed state. It does not expose raw stacktraces or parser host paths.

Only ready versions can be selected as default. Default selection requires `ontologies.default.manage`, exact expected ontology/default version to prevent lost updates, and confirmation explaining that only new sessions are affected. Canonical N-Quads export requires the same authorized export service and streams digest-labelled content. Failed snapshots remain inspectable with safe errors but cannot become default or export partial data.

### 4. Publish access patterns as immutable plain source

Access-pattern screens provide metadata fields for ontology, normalized name, version, description, and parameter schema plus a monospaced plain-text DSL source editor. This is not a visual builder. Validate on the server using the exact definition-time parser/validator and show phase, stable code, safe message, line/column, and relevant details.

Publish requires `definitions.publish`, a new unused version, valid parameter schema, and successful static validation. Validation returns an expiring server ticket bound to exact normalized metadata/source, validator versions, tenant/ontology, and ticket identity. The review step shows source digest, ontology, name/version, required operation capabilities, validation status, and expiry before committing; changed or expired validation must be performed again before publication. Published versions are read-only; duplicate/new version forms copy source client-side but must create a new version through the service. No execute-as-publisher option exists.

### 5. Publish DL-safe rules through the same pattern

Rule screens expose ontology, normalized name, new version, description, and plain rule source. Server validation checks conservative DL safety and KM compilation support before publication and uses the same exact-content-bound expiring ticket lifecycle; changed or expired tickets require fresh validation. Review displays exact source/AST digest and enabled compatibility metadata; unsafe or unsupported source never becomes published by clicking past warnings.

Version lists identify publisher, timestamp, digest, and status but do not edit historical ASTs. Runtime reasoning selection remains outside the admin UI; no reasoner test invocation with elevated publisher identity is offered.

### 6. Preserve audit, safety, and accessibility

All forms use CSRF/origin protection, service-side tenant derivation, bounded fields, duplicate-submit protection, and expected version checks for mutable administration state. Account, role, and token creation each supply a bounded 1–255-visible-ASCII `mutation_id`, scoped by tenant/actor/operation and exact normalized request fingerprint. An identical retry returns the original safe resource/result without duplicating a version or credential; changed content under the same ID conflicts. Creation idempotency never stores or reveals plaintext again.

After an ambiguous or lost credential reveal, the retry returns `credential_reveal_unavailable`. The UI/service revokes the stranded unconfirmed credential before recovery. Token recovery creates a new token with a new mutation ID; account recovery revokes/replaces only the temporary credential for the already created account with a new mutation ID rather than creating a duplicate account. Role retry returns its original immutable version normally because it has no secret. Sensitive changes and exports emit audit events. User/RDF/source content is escaped; syntax highlighting, if added, cannot inject HTML. Async progress is accessible and polling stops when the page is absent or terminal.

Browser tests cover every capability boundary, direct event forging, cross-tenant IDs, token one-time reveal, deny-over-allow presentation, import-only read denial, malicious imports, stale/read-only default updates, immutable definition publication, changed/expired validation tickets, validation locations, CSRF, and audit references.

## Risks / Trade-offs

- **Coarse policies can be granted too broadly** → Show explicit scope and matched-rule dry runs without implying fine-grained protection.
- **Large uploads can exhaust web workers** → Stream staging and hand off quickly to bounded asynchronous ingestion.
- **Plain-source editors can be mistaken for safe execution** → Only validated immutable definitions are published; no arbitrary evaluation button exists.
- **One-time secrets can leak through UI state** → Render once without browser storage/logging and revoke on demand.

## Migration Plan

Register admin LiveViews after all owning services exist. UI additions invoke existing versioned services and require no parallel dashboard tables beyond transient upload/session state.

## Open Questions

No behavioral questions remain. Exact component layout and upload chunk sizing are implementation concerns constrained by service limits and accessibility tests.
