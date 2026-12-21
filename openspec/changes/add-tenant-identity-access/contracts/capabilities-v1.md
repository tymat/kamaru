# Capability Registry and Baseline Roles, Version 1

**Status:** Normative supporting contract for `tenant-identity`, `delegated-authorization`, and dashboard consumers; pre-implementation

Capabilities control operation classes. They do not themselves grant ontology resources, sessions, artifacts, or cross-tenant access. Effective authority remains the intersection of account role version, token/web scope, explicit whole-ontology policy, and resource/session restrictions. An administrator role with all capabilities still receives default denial for an ontology without a matching explicit allow.

## 1. Registered capabilities

Unknown names, `*`, wildcard suffixes, and implicit capability inheritance are invalid. These names are the complete initial registry:

| Capability | Scope and permitted operation class |
| --- | --- |
| `accounts.manage` | Tenant account creation, display/role assignment, enable/disable, non-rewriting erasure, dependent credential/session impact administration, and the additional cross-account operational boundary; it does not imply the domain capability |
| `roles.manage` | Custom role creation/versioning/status and baseline-template copying; does not publish ontology policy |
| `policies.manage` | Whole-ontology explicit allow/deny policy versions and dry-run decision evidence; does not grant graph access |
| `tokens.manage` | Scoped token creation, expiration, revocation, and safe public metadata inspection |
| `ontologies.read` | Authorized base/derived graph query, traversal, entity/RDF access, and snapshot metadata/canonical export |
| `ontologies.import` | Create ontologies and import bounded RDF snapshots; does not make snapshots readable |
| `ontologies.default.manage` | Select a ready default snapshot for new sessions with optimistic version checks |
| `definitions.publish` | Publish immutable access-pattern and DL-safe rule versions; does not grant execution or reasoning |
| `executions.create` | Create sessions and submit programs under the current account and matching ontology policy |
| `executions.read` | Inspect authorized session/execution status, safe errors, final results, and references |
| `executions.cancel` | Request authorized execution cancellation; also required with the defined ownership/operations authority for session close/delete |
| `memory.read` | Load/search authorized active artifacts and inspect authorized lifecycle/provenance metadata |
| `memory.write` | Store artifacts and mutate the owning session's private assertion overlay |
| `memory.delete` | Explicit artifact tombstone/deletion and, with `executions.cancel`, session deletion under the defined ownership/operations authority; not a general DSL call |
| `reasoning.execute` | Invoke KM with explicit overlays/rules/semantics under all source-ontology policies |
| `audit.read` | Inspect tenant-authorized structured audit events and bounded integrity results |
| `audit.export` | Generate/download authorized NDJSON/manifest exports; requires `audit.read` separately for interactive inspection |
| `embedding.read` | Inspect safe tenant embedding identity, activation, indexing, and provider status without secrets |
| `embedding.configure` | Activate the one-time embedding identity and rotate same-model credentials; does not imply `embedding.read` |

Ontology-resource capabilities require both the capability and matching whole-ontology allow. The sole creation exception is `ontologies.import` when creating a new ontology, including its initial RDF import: no ontology UUID/policy can exist beforehand, so the explicit tenant-scoped capability is sufficient for that creation operation. Creation grants no `ontologies.read`, definition-publication, default-selection, or later-import authority and automatically creates no allow rule. Subsequent operations on the existing ontology require the normal capability and policy intersection. Tenant-scoped administration and audit capabilities still require their explicit capability but do not use an ontology grant unless the operation also reads ontology/artifact/source data. Publishing definitions requires a matching ontology policy for `definitions.publish`; policy records are not bypassed merely because the capability is tenant scoped.

`audit.export` and `audit.read` are intentionally independent: export-only automation can create an authorized download without interactive history access, while a reader without export cannot download. `embedding.configure` and `embedding.read` are similarly separate; mutation screens require both when they also display current identity/status.

### Ownership and administrative non-escalation

A session/execution is ordinarily available only to its immutable owning account. Submission is owning-account-only. Cross-account execution/session/artifact/evidence operations require `accounts.manage` in addition to the domain capability and every current source policy. Close requires `executions.cancel`; delete requires `executions.cancel` plus `memory.delete`. `accounts.manage` never substitutes for those capabilities.

Role creation/versioning and account role assignment cannot grant capabilities outside the actor's current effective delegable set. Token scopes must fit both the target account's eligible role and the actor's current delegable capability/ontology boundary; cross-account token creation additionally requires `accounts.manage`. `policies.manage` is explicitly root-equivalent for tenant ontology-grant administration, although it neither supplies missing account capabilities nor bypasses source policy for graph/memory access.

## 2. Baseline role templates

Templates are copied into tenant-owned custom role versions during provisioning/administration. Editing a template instance never modifies a global template or an existing assignment. `tenant_admin` includes every registered capability. Other templates contain only the following sets:

| Template | Included capabilities |
| --- | --- |
| `ontology_publisher` | `ontologies.read`, `ontologies.import`, `ontologies.default.manage`, `definitions.publish` |
| `orchestrator_executor` | `ontologies.read`, `executions.create`, `executions.read`, `executions.cancel`, `memory.read`, `memory.write`, `memory.delete`, `reasoning.execute` |
| `auditor` | `audit.read`, `audit.export` |
| `operations_observer` | `ontologies.read`, `executions.read`, `memory.read`, `audit.read`, `embedding.read` |

No baseline template includes an autonomous orchestrator identity, global resource allow, cross-tenant access, provider mutation for an observer, audit access for an executor, or definition publication for an orchestrator. Administrators can narrow custom roles further but cannot introduce unregistered/wildcard capabilities.

The initial bootstrap account receives a tenant-owned copy of `tenant_admin`. Subsequent role assignments refer to exact immutable role versions. Removing a capability in a later role version affects new authorization resolution according to the identity design. Accepted asynchronous work retains its immutable authorization snapshot only as evidence; the shared current-eligibility predicate cancels work after role reassignment/disablement, token or web-session loss, scope/policy narrowing, account/tenant disablement, or session closure.

## 3. Policy capability matching

A policy rule names either one exact registered capability or an explicit nonempty set of exact capabilities. Evaluation selects only rules containing the requested capability. A rule granting `ontologies.read` does not implicitly grant `reasoning.execute`; `accounts.manage` does not imply `roles.manage`; `roles.manage` does not imply `policies.manage`; `embedding.configure` does not imply `embedding.read`.

Policy rule order and display order have no effect. Any matching deny wins; otherwise a matching allow can authorize only when the principal already has the capability and ontology in its effective account/token scope; otherwise default denial applies. Decision evidence includes exact role/policy versions and every matching rule ID.

## 4. Registry evolution

A new operation must use an existing exact capability only when its semantics truly match this table. Otherwise it requires a reviewed registry change, role/template migration decision, policy fixtures, and downstream conformance updates. Consumers must not register local aliases or infer missing names. Removing/renaming a capability requires a versioned migration for existing role versions, token scopes, policies, and audit interpretation; no initial-release removal is planned.
