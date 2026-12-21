## Context

Kamaru's dashboard and orchestrator API already share delegated account authority, whole-ontology policy, RLS, and structured audit. Browser LiveView events are intentionally not a public RPC interface. Scriptable administration therefore needs a separate stable HTTP API and a small CLI that invokes existing domain services rather than duplicating their rules.

The initial deployment unit is trusted administrative configuration: immutable access patterns and reasoning rules, RDF snapshots, custom role versions, whole-ontology policy versions, and default-snapshot selections. It is not a mechanism for installing Elixir code, extending the runtime operation registry, upgrading containers, or deploying autonomous orchestrator identities.

## Goals / Non-Goals

**Goals:**

- Provide a versioned, authenticated machine API for the deployment-facing administrative subset.
- Provide a scriptable CLI with deterministic output, exit codes, retries, and resume behavior.
- Define portable JSON manifests with explicit local file digests and exact resource versions.
- Require server validation and a content/tenant-bound plan before mutation.
- Make every mutation idempotent and every mutable-state transition optimistic-concurrency safe.
- Preserve audit evidence and accurately represent partial application.

**Non-Goals:**

- Arbitrary Elixir, JavaScript, Lua, shell, WASM, container, or runtime-release deployment.
- Direct database, BEAM distribution, LiveView-event, or host-filesystem administration.
- Account/password/token/embedding-secret lifecycle or secrets embedded in bundles.
- A transactional rollback or deletion of already-published immutable resources.
- Embedding migration, shared overlays, fine-grained ACLs, or new runtime capabilities.
- A general-purpose HTTP proxy, arbitrary HTTP method command, or interactive DSL console.
- Full RDF dry-run validation before import in version 1; RDF preflight is explicitly distinguished from actual ingestion.

## Decisions

### 1. Add a narrow administration HTTP API

Mount authenticated endpoints under `/api/v1/admin`; preserve the existing orchestrator session/execution routes without changing their behavior. Bearer tokens resolve an ordinary delegated principal and tenant. No endpoint accepts tenant/account identity as authority, web cookies, or orchestrator-supplied role claims. Every request uses the same capability registry, whole-ontology policies, tenant-safe repository context, and non-disclosing cross-tenant behavior as other entry points.

`contracts/admin-openapi-v1.json` fixes routes, exact lookup filters, request/response bodies, validation envelopes, status values, errors, and required headers. It exposes only metadata, ontologies, staged RDF uploads, snapshots, access patterns, reasoning rules, roles, policies, and default selection. It does not expose accounts, tokens, credentials, arbitrary source execution, audit export, or generic resource proxying.

Validation endpoints return a per-resource result with stable diagnostics and, when valid, a server-issued expiring validation ticket identified by `validation_digest` and bounded by `expires_at`. The ticket binds the exact normalized request and source bytes where present, validator/DSL/AST/rule versions, tenant, resolved ontology, and the server-side ticket identity. Publication requires the still-valid ticket, verifies exact content and current authority, and never treats a CLI plan as proof of validity. Changed content or an expired ticket requires new authoritative validation; no client may refresh or substitute a ticket. Invalid DSL/rule content returns a completed validation result with `valid: false`; attempting to publish it returns 422. DSL failures use `dsl_parse_error` or `dsl_validation_error`, while general role/policy validation retains `validation_failed`.

RDF uploads use streamed raw request bodies with a required original-byte `Content-Digest`. Staged uploads are opaque, tenant-bound, expiring inputs, not ready snapshots. Starting an import consumes the upload and returns the existing asynchronous snapshot lifecycle. A consumed upload cannot start a second import under another idempotency key. Version 1 preflight checks only local/server byte digest, media type, size, and reference validity; full RDF parsing/canonicalization remains part of import and is never reported as completed by preflight.

### 2. Reuse exact domain capabilities and immutable identities

No new authorization capability is introduced. Resource operations require:

| Operation | Existing capability and resource checks |
| --- | --- |
| Ontology creation/staging/import | `ontologies.import`; only creation/initial import has the no-preexisting-policy exception, and later imports require applicable policy |
| Existing-ontology/snapshot read and import status | `ontologies.read` plus applicable whole-ontology policy; `ontologies.import` alone never grants an existing-resource read/status exception |
| Access-pattern/rule validation and publication | `definitions.publish` plus matching ontology policy |
| Role validation/publication/lookup | `roles.manage` |
| Policy validation/publication/lookup | `policies.manage`; referenced role/ontology IDs remain tenant scoped |
| Default selection | Central snapshot service with `ontologies.default.manage`, matching policy, ready snapshot, and expected ontology version |
| Exact metadata/read lookup | The corresponding manage/publish/read capability; no route-only access |

Access patterns and reasoning rules retain `(tenant, ontology, normalized name, positive version)` identity and source/AST digests. Role versions retain tenant/name/version identity and registered capabilities only. Policy rules are unordered explicit allow/deny rules with exact capability sets and optional exact role-version/token constraints; no priority or fine-grained resource selector is accepted.

The CLI's policy deployment represents a complete desired next rule set, not an unordered patch. Planning compares canonical rule sets without depending on order. Publication uses the current policy version as an expected version. If current state contains token-specific rules, their public token UUIDs must be represented explicitly or the proposed replacement is treated as removing them; no silent preservation or omission occurs.

### 3. Define a portable deployment bundle

`contracts/deployment-bundle-v1.schema.json` defines one JSON manifest with `schema_version: kamaru.deployment/v1`, a deployment name, and uniquely keyed resources. Version 1 kinds are `ontology`, `snapshot`, `access_pattern`, `reasoning_rule`, `role`, `policy`, and `default_snapshot`.

Source-bearing resources reference regular files relative to the manifest directory using portable relative paths, original-byte SHA-256, and snapshot media type where applicable. Access-pattern parameter schemas use the ontology DSL contract; rule source uses the KM reasoning contract. References between resources use bundle keys, allowing ontology/role/snapshot UUIDs to be resolved for each target tenant. Exact existing snapshot UUID references are also supported for default selection.

Unknown fields/kinds, duplicate keys, duplicate immutable resource identities, multiple desired policies/defaults for one ontology, absolute paths, traversal, symlink escapes, invalid UTF-8 DSL/rule source, digest mismatch, undeclared references, cycles, wildcard capabilities, secret-bearing fields, and unsupported policy granularity fail local validation. JSON is the only manifest format in version 1. The schema does not claim to detect secrets embedded inside source or RDF; operators remain responsible for reviewing content.

### 4. Separate validation, planning, application, and status

The commands are fixed in `contracts/cli-v1.md`:

- `deploy validate` checks schema/files/references and calls non-mutating server validation for definitions, roles, and policies whose referenced ontology/role dependencies already exist. A definition or policy depending on a bundle-new ontology or role is explicitly `deferred_to_apply`, and the command returns `valid_with_deferred` when all completed checks pass. Snapshot results are labelled `preflight_only`; no ready snapshot or published version is created.
- `deploy plan` resolves existing tenant-local names/references and current versions, performs the same validation, classifies each action, and writes a reviewed plan with an immutable content binding and mutable action state. References to resources created by the plan remain symbolic bundle-key/action bindings until their exact server IDs are returned.
- `deploy apply` accepts both the original bundle and its plan, rechecks every digest and target identity, reauthorizes every request, and executes actions in plan order. After creating a required ontology or role, it resolves the exact returned identity and performs every deferred validation before the dependent publication. It never selects newer definitions, rules, roles, or snapshots implicitly.
- `deploy status` reads server state for actions already attempted and reports pending/in-progress/succeeded/skipped/failed without starting pending mutations. If an ambiguous import has no recorded snapshot UUID, status marks it unverified/pending rather than inventing an identity; only apply/resume may replay the original idempotent import request to recover its exact server result.

Planning classifies an exact existing immutable identity with identical canonical content as `none`; the same identity with different content is a conflict. Ontologies are ensured by tenant-local name. A snapshot with a new idempotency identity is a new immutable import even if canonical content duplicates an earlier snapshot. Mutable policies/default selections become `none` when already equal; otherwise their current versions are recorded for optimistic checks.

Dependencies precede dependents. Ontologies precede their policies/definitions/snapshots, roles precede policies that reference them, and a bundle-supplied ontology policy precedes other policy-protected mutations for that ontology so a new ontology can be deployed under default deny. Snapshots precede defaults, and all default selections occur only after every non-default action succeeds. Ties preserve manifest order. There is no user-supplied arbitrary dependency scripting. A policy that removes the deployer's own required authority causes the affected later action to fail closed; the CLI never reorders around or overrides that denial.

### 5. Make plans content-bound and mutations retry-safe

A plan binds a generated deployment UUID, canonical server URL, tenant UUID/slug, API/DSL/AST/rule versions, bundle descriptor/digest, ordered actions, expected versions, and original file digests. Existing resources use exact server IDs; bundle-created resources use an immutable symbolic reference containing their bundle key and creating action ordinal until apply records the returned ID/version/digest in mutable action results. `plan_digest` covers the immutable plan content only; mutable per-action status/result/validation-ticket fields are excluded as specified in the CLI contract. Plans and state files are written atomically with owner-only permissions and contain no bearer token/password/provider credential.

Each action receives `kamaru-deploy-v1:<deployment_uuid>:<ordinal>` as its idempotency key. The server scopes keys to tenant/account/token, operation, and resource identity and fingerprints the exact normalized request and payload digest. Identical retries return the original resource/result; a key with another fingerprint returns 409. A retry after an ambiguous network failure uses the same key before attempting any later action.

Apply does not trust local `succeeded` markers. On resume it reconciles exact server state and idempotent results, verifies the recorded identity/digest, and only then advances. Changed bundle bytes, target tenant/server, expected current version, validator identity, or resolved resource content produce a conflict or revalidation rather than silent substitution. An expired staged upload or validation digest stops apply and requires a new plan. A plan never substitutes a new transient identity, even for byte-identical content.

### 6. Report ordered partial application honestly

Application stops at the first unresolved failure. Earlier successful creates/publications/imports remain valid and audited; later actions remain pending. No automatic rollback, deletion, policy restoration, or default reversal is attempted. A default is never changed if any earlier action failed.

The CLI distinguishes a failure before any change from a partially applied deployment. Partial application has a dedicated exit code and JSON status with per-action outcomes and audit/request references. Operators resume the same plan after correcting transient/server/state issues, or create a new forward-only plan to publish newer versions. Losing the plan can lose the idempotency continuity for new snapshot imports; the CLI warns rather than claiming automatic recovery.

Client wait timeout, SIGINT, or SIGTERM stops local waiting but does not cancel a server import or undo a committed action. Forced process termination cannot guarantee a clean status write, so resume always reconciles server state.

### 7. Make CLI automation safe and predictable

The CLI is native Elixir packaged as an escript inside a pinned image with a `kamaru` entry point. It uses only the public administration HTTP API, never a direct repository/BEAM connection. Containerized invocation is the supported initial distribution; host Elixir, Node, and Python are not required. Runtime images pin their dependency/image digests during implementation and run unprivileged with no Docker socket.

Configuration comes only from documented flags and `KAMARU_*` environment variables. Tokens come from `KAMARU_TOKEN` or `KAMARU_TOKEN_FILE`, never a command-line token argument. TLS verification cannot be disabled; plain HTTP is limited to loopback development URLs. Additional CA certificates come from an explicit file. CLI logs redact authorization/cookie headers, source bodies, RDF bodies, credentials, and signed URLs.

`--output json` writes exactly one object conforming to `contracts/cli-output-v1.schema.json` to stdout and human diagnostics only to stderr. Stable exit codes distinguish usage/local validation, authentication, authorization, actual domain-content validation, stale/conflicting plans including invalid/expired/mismatched validation tickets, limits, transport/service failure, partial deployment, and local timeout/cancellation. Retry is bounded, honors `Retry-After`, and is limited to safe reads and idempotent mutations after retryable transport/429/502/503/504 outcomes. Remaining 5xx outcomes use the service-failure exit after the actual bounded attempt sequence (immediately when nonretryable); partial deployment retains precedence.

### 8. Audit administration without recording deployment secrets

Domain mutations use their existing `ontology.imported`, `definitions.published`, and `admin.changed` events. Details include actor/token, request ID, idempotency fingerprint, resource identity/version/digest, expected/actual versions where relevant, and outcome. They do not include bearer tokens, full source/RDF payloads, local paths, plan files, or secret environment values.

Validation and denied requests retain safe diagnostics and audit references where required. A failed audit append fails the associated domain commit closed. CLI audit IDs are references only and do not imply that the caller has `audit.read`.

### 9. Verify the complete automation boundary

Containerized tests cover OpenAPI/schema fixtures, every capability and deny/default-deny path, token revocation/expiry, tenant confusion, malicious manifests/paths/uploads, DSL/rule diagnostics, exact no-op/conflict behavior, idempotent concurrent retries, stale policy/default versions, validation-ticket content binding/tampering/expiry, upload expiry/consumption, read-only default denial, audit failure, retry/backoff, redaction, SIGINT/wait timeout, crash/resume, and partial application.

End-to-end validation must deploy the synthetic enterprise's definitions/rules/snapshot/policy through the CLI in noninteractive JSON mode, rerun the same plan, inject a conflict and a mid-deployment failure, and verify that existing sessions remain pinned and no default promotion follows failure.

## Risks / Trade-offs

- **Immutable multi-resource deployments cannot be atomic** → Use ordered idempotent actions, explicit partial results, forward-only resume/new plans, and default-last promotion.
- **A reviewed plan can become stale** → Bind exact content/target and recheck current authority, expected versions, validation identity, and resource state at apply/resume.
- **RDF preflight is not full validation** → Label it `preflight_only` and preserve actual import status/errors; never report a ready snapshot before ingestion completes.
- **Policy replacement can remove access** → Show canonical differences and expected versions, preserve explicit token/role constraints, stop on conflict, and require a distinct `policies.manage` grant.
- **Container CLI setup can be cumbersome** → Supply one pinned entry point and documented wrapper; do not trade it for host dependencies or direct database access.
- **Local plan state can be lost or modified** → Treat it as a resumable hint, verify all state server-side, use content digests/owner-only files, and never use it as authority.

## Migration Plan

Add administrative routes/controllers and CLI packaging after all owning domain services are available. Staged-upload/idempotency persistence follows the PostgreSQL/RLS conventions. No existing orchestrator route, browser event, domain identity, or authorization rule is migrated. Future bundle/API versions must be additive or explicitly versioned; version 1 readers reject unknown versions rather than guessing.

## Open Questions

No behavioral questions remain. Concrete HTTP client/CLI argument parser dependencies, container base-image digests, staged-upload retention, request/poll limits, and numeric server ceilings are implementation-time choices constrained by security tests and benchmarks. They must not change the public semantics in these contracts.
