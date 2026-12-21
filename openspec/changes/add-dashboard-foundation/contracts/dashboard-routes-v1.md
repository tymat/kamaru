# Dashboard Route and Event Contract, Version 1

**Status:** Normative supporting contract for `dashboard-shell`, `dashboard-web-security`, and downstream admin/operations UI changes; pre-implementation

Routes are browser/HTML routes, not additions to the orchestrator JSON API. `:tenant_slug` is navigation context only and must equal the authenticated web session's tenant. All IDs are server-issued UUIDs. Unauthorized/cross-tenant resources return the dashboard's non-disclosing denial/not-found behavior.

## 1. Public and account-security routes

| Method | Route | Behavior |
| --- | --- | --- |
| `GET` | `/login` | Render tenant/email/password form; redirect an already valid session to its tenant home |
| `POST` | `/login` | Generic-failure Argon2id login, rate limits, session rotation, secure cookie creation |
| `POST` | `/logout` | CSRF-protected server-side revocation and cookie clearing |
| `GET` | `/password/change` | Render current/new/confirmation password form; required for `must_change_password` sessions |
| `POST` | `/password/change` | Validate current credential, update Argon2id, clear required-change flag, revoke other sessions |
| `GET` | `/t/:tenant_slug` | Authenticated shell home with capability-filtered destinations |

Unauthenticated protected-page requests redirect to `/login` with only a same-origin, validated return path. Open redirects are rejected. A session marked `must_change_password` can access only password change/logout until cleared. No registration, reset, SSO, or impersonation route exists.

## 2. Administration page routes

All are `GET` LiveViews unless listed otherwise. Every route mount and event independently checks the listed capability and applicable ontology policy.

| Route | Capability | Screen |
| --- | --- | --- |
| `/t/:tenant_slug/admin/accounts` | `accounts.manage` | Bounded account list/filter |
| `/t/:tenant_slug/admin/accounts/new` | `accounts.manage` | Account/initial role/temporary credential creation |
| `/t/:tenant_slug/admin/accounts/:account_id` | `accounts.manage` | Account status/role/dependent-token/session impact and confirmed expected-version erasure |
| `/t/:tenant_slug/admin/roles` | `roles.manage` | Custom roles and copyable baseline templates |
| `/t/:tenant_slug/admin/roles/new` | `roles.manage` | Template clone/custom capability selection |
| `/t/:tenant_slug/admin/roles/:role_id` | `roles.manage` | Immutable versions/status/new-version authoring |
| `/t/:tenant_slug/admin/tokens` | `tokens.manage` | Public token references/scopes/lifecycle |
| `/t/:tenant_slug/admin/tokens/new` | `tokens.manage` | Account-compatible scope/expiration creation and one-time reveal |
| `/t/:tenant_slug/admin/tokens/:token_id` | `tokens.manage` | Scope summary/expiry/revocation; never plaintext recovery |
| `/t/:tenant_slug/admin/policies` | `policies.manage` | Whole-ontology policy versions and matched-rule summary |
| `/t/:tenant_slug/admin/policies/new` | `policies.manage` | Explicit allow/deny publication without ordering/priority |
| `/t/:tenant_slug/admin/ontologies` | `ontologies.read` | Ontology/default/snapshot-version list |
| `/t/:tenant_slug/admin/ontologies/new` | `ontologies.import` | New ontology/RDF import |
| `/t/:tenant_slug/admin/ontologies/:ontology_id` | `ontologies.read` | Immutable snapshots/import/default status |
| `/t/:tenant_slug/admin/ontologies/:ontology_id/import` | `ontologies.import` | Streamed RDF upload and processing status |
| `/t/:tenant_slug/admin/access-patterns` | `definitions.publish` | Definition/version list |
| `/t/:tenant_slug/admin/access-patterns/new` | `definitions.publish` | Metadata/parameter/plain-source publication |
| `/t/:tenant_slug/admin/access-patterns/:definition_id` | `definitions.publish` | Immutable source/digest/new-version copy |
| `/t/:tenant_slug/admin/rules` | `definitions.publish` | Rule/version list |
| `/t/:tenant_slug/admin/rules/new` | `definitions.publish` | Plain rule source/safety/compilation publication |
| `/t/:tenant_slug/admin/rules/:rule_id` | `definitions.publish` | Immutable rule source/digest/new-version copy |
| `POST /t/:tenant_slug/admin/snapshots/:snapshot_id/export` | `ontologies.read` plus source policy | CSRF-protected streamed canonical N-Quads download |

`policies.manage` administers whole-ontology policy bindings independently of role editing. Each policy rule still references a valid ontology and cannot grant the administrator new effective authority. Policy dry-run results show authorization evidence only and never execute graph operations. The `ontologies.read` ontology detail route only displays default status; its `select_default_snapshot` event additionally requires `ontologies.default.manage`, matching ontology policy, a ready snapshot, and the expected ontology version through the central snapshot service. Route access alone never authorizes default mutation.

## 3. Operations page routes

| Route | Capability | Screen |
| --- | --- | --- |
| `/t/:tenant_slug/operations/executions` | `executions.read` | Bounded state/session/snapshot/time filters |
| `/t/:tenant_slug/operations/executions/:execution_id` | `executions.read` | Safe status/error/resource/result/reference detail |
| `/t/:tenant_slug/operations/sessions` | `executions.read` | Session/account/snapshot/activity list |
| `/t/:tenant_slug/operations/sessions/:session_id` | `executions.read` | Exact snapshot/lifecycle/TTL or idle expiry and bounded execution/artifact references; close/delete controls require the central ownership and capability rules below |
| `/t/:tenant_slug/operations/artifacts` | `memory.read` | Authorized metadata/lifecycle/trust list |
| `/t/:tenant_slug/operations/artifacts/:artifact_id` | `memory.read` | Provenance/lineage/lifecycle/dependent-impact detail |
| `/t/:tenant_slug/operations/audit` | `audit.read` | Bounded structured-event filters/pages |
| `/t/:tenant_slug/operations/audit/:event_id` | `audit.read` | Escaped versioned JSON envelope/details |
| `POST /t/:tenant_slug/operations/audit/export` | `audit.export` | CSRF-protected streamed NDJSON/manifest download for validated filters |
| `/t/:tenant_slug/operations/embedding` | `embedding.read` for display | Identity/status/indexing and write-only credential rotation |

Cancellation requires an additional `executions.cancel` check and central ownership predicate. Session close requires `executions.cancel`; delete requires `executions.cancel` plus `memory.delete`; cross-account use additionally requires `accounts.manage`, with current source policy, expected lifecycle version, and explicit confirmation. Artifact deletion requires `memory.delete` and the same ownership/operations/source boundary. Audit download requires `audit.export`, not merely `audit.read`. Embedding display requires `embedding.read`; activation and credential rotation additionally require `embedding.configure`. The operations-observer baseline receives `embedding.read` without provider mutation authority. No operations page grants access by route possession alone.

## 4. LiveView event names and accepted fields

Events are internal browser messages protected by socket authentication, CSRF/origin checks, and server-side validation. They are not a public generic RPC interface. Each handler accepts exactly the whitelisted fields for its form; unexpected keys, IDs outside tenant scope, and missing expected versions are rejected.

| Event | Accepted fields | Service action |
| --- | --- | --- |
| `create_account` | `email`, `display_name`, `role_version_id`, `mutation_id` | Idempotently create account and one-time temporary credential within delegable authority |
| `replace_account_credential` | `account_id`, `expected_version`, `mutation_id`, `confirmation` | Revoke an unconfirmed/lost temporary credential and issue a replacement for the same account |
| `erase_account` | `account_id`, `expected_version`, `confirmation` | Disable/revoke/cancel/clean up and restrict mutable mappings without rewriting audit |
| `set_account_status` | `account_id`, `status`, `expected_version`, `confirmation` | Enable/disable account and review dependent revocation |
| `assign_account_role` | `account_id`, `role_version_id`, `expected_version` | Assign exact valid role version |
| `create_role` | `name`, `description`, `capabilities`, `template_id`, `mutation_id` | Idempotently create custom role/version within delegable authority |
| `set_role_status` | `role_id`, `status`, `expected_version`, `confirmation` | Disable/enable without deleting evidence |
| `create_token` | `account_id`, `role_version_id`, `capabilities`, `ontology_ids`, `expires_at`, `mutation_id` | Idempotently create scoped token within target/actor authority and one-time secret |
| `revoke_token` | `token_id`, `expected_version`, `confirmation` | Revoke and trigger safe active-work policy |
| `publish_policy` | `ontology_id`, `rules`, `expected_version`, `confirmation` | Publish immutable unordered allow/deny version |
| `preview_policy` | `account_id`, `token_id`, `ontology_id`, `capability` | Dry-run decision with matched rules; no graph operation |
| `import_snapshot` | `ontology_id` or `ontology_name`, `upload_ref` | Validate/stage/start bounded RDF ingestion |
| `select_default_snapshot` | `ontology_id`, `snapshot_id`, `expected_version`, `confirmation` | Change default for new sessions only |
| `validate_access_pattern` | `ontology_id`, `name`, `version`, `description`, `parameter_schema`, `source` | Return static validation; never publish implicitly |
| `publish_access_pattern` | Same fields plus `validation_digest`, `confirmation` | Publish exact newly validated immutable version |
| `validate_rule` | `ontology_id`, `name`, `version`, `description`, `source` | DL-safety/KM compilation validation only |
| `publish_rule` | Same fields plus `validation_digest`, `confirmation` | Publish exact newly validated immutable rule |
| `cancel_execution` | `execution_id`, `observed_status`, `confirmation` | Request service cancellation and resume actual-state polling |
| `close_session` | `session_id`, `expected_lifecycle_version`, `confirmation` | Prevent/cancel work and prohibit new executions through the session lifecycle service |
| `delete_session` | `session_id`, `expected_lifecycle_version`, `confirmation` | Close/tombstone and schedule cascading cleanup without rewriting audit evidence |
| `delete_artifact` | `artifact_id`, `expected_lifecycle_version`, `confirmation` | Tombstone/delete with impact review |
| `verify_audit_chain` | `from_sequence`, `to_sequence` | Verify a bounded tenant range and show actual result |
| `export_audit` | Validated audit filter fields, `confirmation` | Stream authorized NDJSON/manifest and audit export |
| `refresh_audit_status` | No resource fields | Read bounded chain-head, archive/checkpoint, retention, and capacity status through the audit service |
| `activate_embedding` | Provider identity fields, `credential`, `endpoint`, `confirmation`; external providers also require explicit `corpus_egress_confirmation` and `query_egress_confirmation` | Probe and set once; credential is write-only |
| `rotate_embedding_credential` | `configuration_id`, `credential`, `expected_version`, `confirmation` | Same-identity validation/rotation only |
| `filter` | Screen-specific declared filter fields | Reset cursor and query bounded first page |
| `next_page` | `cursor` | Validate cursor against screen/filter/tenant identity |

`validation_digest` identifies an expiring server ticket bound to exact normalized metadata/source, validator versions, tenant/ontology, and ticket identity; a later edit or expiry requires fresh server validation. `mutation_id` is 1–255 visible ASCII characters, generated once per creation intent and bound to tenant/actor/operation/normalized request. Exact replay returns the original safe result but never another plaintext secret. Lost/ambiguous reveal returns `credential_reveal_unavailable`, revokes the stranded credential, and requires new-ID token creation or same-account credential replacement rather than duplicate account creation. Role/account/token administration enforces the identity contract's non-escalation rules. Session close/delete conflicts require refreshed lifecycle review, and tombstone inspection exposes no deleted payload. Audit archive/checkpoint/retention/capacity status is read-only operational information, never an evidence-edit or LLM-interpretation control. UI copy buttons cannot reveal previously hidden credentials. All mutation confirmations are explicit values generated for the displayed action, not a boolean supplied by an untrusted script alone.

## 5. Shared response behavior

- Mutation success displays the actual committed version/state and authorized audit reference.
- Validation errors display safe phase/code/message and source/form location without raw internal errors.
- Optimistic conflicts refresh current state and require new confirmation; they do not force updates.
- Async status uses bounded polling and stops for terminal/absent pages.
- Download responses use attachment filenames derived from safe server metadata, never caller paths; `Content-Type` is `application/n-quads` for snapshots and `application/x-ndjson` for audit exports. Manifest downloads use `application/json`.
- Tokens, provider credentials, password values, arbitrary artifact payloads, and sensitive result data never appear in URLs, browser storage, logs, or data attributes.

No visual ontology, graph explorer, visual DSL, raw SPARQL, embedding migration, or LLM audit-interpretation route/event exists in version 1.
