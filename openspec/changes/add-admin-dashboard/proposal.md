## Why

Initial users need a usable dashboard for tenant identity, custom roles, scoped tokens, whole-ontology policy, immutable snapshots, and administrator-published definitions. These screens expose existing runtime services without introducing a separate authorization path.

## What Changes

- Add account, role-template/custom-role, token, and whole-ontology policy administration screens.
- Add RDF import, processing status, snapshot-version listing/export, and default selection for new sessions.
- Add plain-source access-pattern and DL-safe rule publication with validation diagnostics and immutable version history.
- Require per-action capabilities, tenant scope, CSRF-safe forms, confirmation for destructive/security-sensitive changes, and audit evidence.
- Exclude visual ontology editing, graph exploration, and visual DSL construction.

## Capabilities

### New Capabilities

- `identity-policy-admin-ui`: Browser administration of accounts, custom roles, scoped tokens, and versioned whole-ontology policies.
- `ontology-definition-admin-ui`: Browser administration of RDF snapshots, defaults, access patterns, and DL-safe rule versions.

### Modified Capabilities

None. This change consumes existing identity, snapshot, ontology-access, and KM definition services.

## Impact

Adds LiveViews, forms, upload/export handling, components, and browser/integration tests. Depends on `add-dashboard-foundation`, `add-tenant-identity-access`, `add-ontology-snapshots`, `add-ontology-access`, and the rule-definition portion of `add-km-reasoning`. It does not create new runtime semantics.
