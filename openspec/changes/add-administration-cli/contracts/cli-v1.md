# Administration CLI Contract, Version 1

**Status:** Normative supporting contract for `administration-cli` and `deployment-bundles`; pre-implementation

This contract fixes command syntax, configuration, output, exit codes, digest calculations, plan state, and retry/interrupt behavior. It is read with `deployment-bundle-v1.schema.json`, `deployment-plan-v1.schema.json`, `cli-output-v1.schema.json`, and `admin-openapi-v1.json`.

## 1. Invocation and distribution

The executable name is `kamaru`. The initial supported distribution is a pinned, unprivileged container image whose entry point is the native Elixir escript. A documentation wrapper may map the local bundle directory read-only and a separate plan directory read-write into the container. It must not mount the Docker socket, server database files, or server application configuration.

```text
kamaru [global-options] version
kamaru [global-options] deploy validate --bundle PATH
kamaru [global-options] deploy plan --bundle PATH --plan-out PATH
kamaru [global-options] deploy apply --bundle PATH --plan PATH [--wait-timeout DURATION]
kamaru [global-options] deploy status --plan PATH [--wait-timeout DURATION]
```

Global options are:

| Option | Environment | Meaning |
| --- | --- | --- |
| `--server URL` | `KAMARU_URL` | Required server base URL except for `version`; no userinfo, query, or fragment |
| `--expected-tenant ID_OR_SLUG` | `KAMARU_EXPECTED_TENANT` | Optional safety assertion for validate/plan; mandatory verification against an existing plan for apply/status |
| `--ca-file PATH` | `KAMARU_CA_FILE` | Optional additional PEM CA bundle; never disables normal hostname/chain checks |
| `--output text\|json` | `KAMARU_OUTPUT` | Defaults to `text`; `json` emits exactly one schema-valid object on stdout |
| `--non-interactive` | `KAMARU_NON_INTERACTIVE=1` | Forbids interactive input; version 1 commands never require prompts |
| `--request-timeout DURATION` | `KAMARU_REQUEST_TIMEOUT` | Bounded individual HTTP timeout; does not cancel already accepted server work |
| `--max-attempts N` | `KAMARU_MAX_ATTEMPTS` | Positive total-attempt bound for each retryable HTTP operation |
| `--wait-timeout DURATION` | `KAMARU_WAIT_TIMEOUT` | Bounded total apply/status wait; client-side only |

Durations use a nonnegative integer followed by `ms`, `s`, or `m`; zero is invalid. `--max-attempts` is an integer from 1 through 20. Defaults are 60 seconds for request timeout, 6 total attempts, and 30 minutes for wait timeout. These are client usability limits, not server performance guarantees. The first backoff delay is 250 milliseconds, doubles after each retry, is capped at 5 seconds, and uses full jitter; a longer valid `Retry-After` takes precedence but remains bounded by the wait timeout.

Token input is mutually exclusive:

- `KAMARU_TOKEN`: plaintext environment secret, omitted from all diagnostics.
- `KAMARU_TOKEN_FILE`: regular readable file containing one token with optional surrounding ASCII whitespace; owner-only permissions are required outside explicitly documented local development.

There is no `--token`, `--password`, `--credential`, `--insecure`, or generic HTTP-method/path option. Environment and flag values must not contain inline credentials. Unknown options or commands exit `2`.

HTTPS is required except for `http://localhost`, `http://127.0.0.1`, and `http://[::1]` development targets. TLS chain, validity, and hostname verification cannot be disabled. Server URLs are normalized by removing a trailing `/`, requiring an absolute HTTP(S) origin/optional base path, and rejecting userinfo/query/fragment. The administration API path is appended to the configured base path without accepting a second API version from the user.

## 2. Command behavior

### 2.1 `version`

Requires no server or token. Output reports CLI implementation version, bundle schema `kamaru.deployment/v1`, plan schema `kamaru.deployment-plan/v1`, output schema `kamaru.cli-output/v1`, administration API version `1`, DSL/AST/rule versions `1`, and supported resource kinds. It does not claim server compatibility before metadata negotiation.

### 2.2 `deploy validate`

1. Load and schema-validate the manifest, reject duplicate resource keys, duplicate immutable identities, multiple desired policies/defaults for one ontology, unknown references/cycles, resolve contained regular files, verify original byte counts and SHA-256, and compute the bundle digest.
2. Authenticate metadata and verify the optional expected tenant and compatible exact versions/limits.
3. Resolve existing target-local references and current state read-only. Preserve a bundle-local reference to a resource that the same plan must create as a symbolic key/action reference.
4. Call the appropriate server validation endpoint for every access pattern, reasoning rule, role, and policy whose required ontology/role dependencies already exist. Do not publish. When a definition needs a bundle-new ontology or a policy needs a bundle-new ontology/role, return `scope: deferred_to_apply` with `valid: null`; do not claim server validation occurred.
5. For snapshots, verify only media type, original bytes/digest, declared size against the advertised limit, and an existing or bundle-created ontology reference. Return `scope: preflight_only`; do not stage an upload or claim RDF syntax/canonical validity.
6. Return all safe per-resource diagnostics in manifest order. A resource with server `valid: false` has no validation digest.

Overall output is `valid` only when every resource requiring complete definition/role/policy validation has completed it successfully and no deferral remains, `valid_with_deferred` when all completed checks pass but at least one definition/policy is deferred, and `invalid` when any completed validation fails. Ontology/default `not_applicable` and snapshot `preflight_only` results are not presented as complete validation. Deferred and preflight results never mean that the deferred operation or RDF content is valid. Validation performs no domain mutation. Authentication, authorization, validation, and denial audit records may still be generated according to server policy. Validation success does not guarantee that current state will remain unchanged until apply.

### 2.3 `deploy plan`

Perform all validate steps, then resolve and classify each resource. `plan` does not create ontologies, stage RDF, publish versions, or change defaults.

- Existing identical immutable identity/content: `none`.
- Existing different immutable identity/content: `conflict`.
- Missing ontology: `create`; existing matching name: `none`.
- New snapshot action: `import`; identical original/canonical content elsewhere does not implicitly deduplicate the snapshot version.
- New access-pattern/reasoning-rule/role identity: `publish`.
- Policy equal to current canonical rule set: `none`; otherwise `publish` with current version (zero if none) as `expected_version`.
- Default already equal: `none`; otherwise `select_default` with current ontology version as `expected_version`.

Resolve existing bundle-local ontology references to one tenant ontology and role references to exact name/version. For a bundle-created ontology/snapshot, store an immutable symbolic request reference `{"ref": resource_key, "ordinal": creating_action_ordinal}`; the exact UUID is unknown until apply and must not be fabricated. Build the dependency DAG and reject missing/cyclic/wrong-kind references. Ontologies precede their policies/definitions/snapshots, roles precede dependent policies, a bundle-supplied ontology policy precedes other policy-protected mutations for that ontology, snapshots precede dependent defaults, and every default follows every non-default action. Otherwise preserve manifest order. Ordinals are consecutive from 1 after topological ordering. If a policy revokes the deployer's later required authority, the affected action fails closed rather than being reordered around the denial.

Write the plan atomically to `--plan-out` with mode `0600`, refusing to overwrite an existing file unless its exact content is already identical. The command fails if any action is `conflict` or any completed required validation failed; `deferred_to_apply` is allowed and remains visible in the plan. It may emit a plan containing conflicts only for diagnostic inspection, and `apply` must reject such a plan.

### 2.4 `deploy apply`

Require the original bundle and plan, verify their schema/digests/files/target, and reject any `conflict` action or unsupported version. The presence of the reviewed plan is explicit apply approval; no hidden interactive prompt is required.

For each action in ordinal order:

1. Re-read current metadata/resource state as needed and recheck expected versions and compatible validators. Resolve each symbolic reference only from its specified creating action's verified result; never substitute a same-named/latest resource.
2. For `none`, verify exact current identity/content, mark `skipped`, and advance. If it is absent/different, stop with conflict.
3. For `deferred_to_apply`, first ensure the referenced creating actions succeeded, then call authoritative server validation with the exact resolved ontology/role identities. A failed validation stops before that dependent publication. Store the accepted validation ticket and its `expires_at` in mutable state; publication presents exact validated content and never refreshes the ticket in place.
4. If a validation ticket or staged upload has expired, stop with stale-plan/conflict exit 6 and require a new plan. An invalid or content-mismatched validation ticket during apply/resume also maps to exit 6; exit 5 is reserved for actual domain-content validation. Persist accepted transient IDs in mutable state; never substitute a refreshed transient identity under the same plan.
5. Send the exact resolved request/source using the action's deterministic idempotency key. On an ambiguous retryable result, retry/reconcile the same key before any later action.
6. For an import, poll its exact snapshot until `ready` or `failed`; `failed` stops apply. Client wait expiry stops local waiting only.
7. Persist the returned resource identity/version/digests/status, request/audit references, and succeeded state in `state.result` atomically. A successful response whose identity/content differs from the planned input is a conflict, not success.
8. Stop at the first unresolved error. Do not run any default action after any non-default failure.

Reauthorization occurs on every HTTP request. A valid plan does not preserve revoked token/account/role authority or bypass a new explicit deny. Existing accepted asynchronous snapshot processing retains its documented domain lifecycle; no execution-authorization snapshot is invented for administration.

### 2.5 `deploy status`

Verify the plan digest/target and reconcile every previously attempted action through exact GET and idempotent response identities. Do not start pending creates, uploads, publications, imports, policy changes, or defaults. A locally pending action with an ambiguous prior request may be retried only when resume/apply is requested; plain `status` uses reads and recorded identifiers, never a mutation to discover state.

`status` may wait for an already accepted snapshot import within `--wait-timeout`. It reports pending actions as pending and does not infer success from a newer same-named version. An ambiguous import without a recorded snapshot UUID is explicitly `unverified/pending`: read-only status cannot reconcile it by name or digest, and only `deploy apply` may replay the original idempotent request to recover the exact snapshot identity.

## 3. Canonical digests and idempotency

JSON canonicalization is RFC 8785 JCS over UTF-8. SHA-256 hex is lowercase. Bundle source paths use `/` and are unique after normalization.

The bundle descriptor is:

```text
{
  "manifest": parsed_manifest_object,
  "files": [
    {"path": normalized_relative_path, "sha256": original_file_sha256,
     "bytes": original_file_byte_count},
    ...
  ]
}
```

`files` contains one record per distinct normalized source path, sorted by path bytewise. `bundle.digest = SHA256(JCS(bundle_descriptor))`. Source content is not inlined into the descriptor.

For each action, `input_digest = SHA256(JCS(planned_nonsecret_request_without_inline_source) || 0x00 || source_digest_context)`. The planned request uses exact IDs for existing resources and the specified symbolic key/ordinal references for bundle-created resources. `source_digest_context` is JCS of an array of `{path, sha256, bytes}` records used by that action, or `[]` when none. The literal separator is one zero byte. This binds resolved or symbolic metadata and exact external files without placing source in the plan. Apply resolves symbolic references only from verified creating-action results and includes the actual resolved request in the server idempotency fingerprint.

The immutable plan projection is the complete plan object with `plan_digest` removed and every action's `state` member removed. `plan_digest = SHA256(JCS(immutable_plan_projection))`. Any immutable change requires a new plan. Mutable state includes only the fields inside `state` in the plan schema; no new mutable fields are permitted. `state.result` stores the last verified safe server projection, including exact returned identity/version/digests/status needed by dependent symbolic references.

For action ordinal `n`, the exact key is:

```text
kamaru-deploy-v1:<lowercase-deployment-uuid>:<base-10-ordinal>
```

The same key covers staging/import/publication for one action only when the API operation/resource identity and request fingerprint remain exact. Staged upload and import are separate API operations and use `:upload` and `:import` suffixes respectively for snapshot actions; definition/role/policy/default mutations use the unsuffixed key. Ontology creation uses `:create`. These suffixes are part of the key contract and remain within the server's bounded ASCII limit. Consequently the plan schema's key pattern admits the base key; the concrete transport key is derived by the CLI and is never randomized between retries.

## 4. Output data shapes

All JSON output uses `schema_version: kamaru.cli-output/v1`. Text output presents the same information but is not a stable scripting interface. Stdout contains no progress/log text in JSON mode; safe verbose diagnostics go to stderr.

| Command/status | Required fields inside `data` |
| --- | --- |
| `version` / `succeeded` | `cli_version`, `api_version`, `bundle_schema`, `plan_schema`, `output_schema`, `dsl_version`, `ast_version`, `rule_version`, `resource_kinds` |
| validate / `valid`, `valid_with_deferred`, or `invalid` | `bundle_digest`, `tenant`, `results` (per-resource `key`, `kind`, `scope`, `valid`, `content_digest`, `diagnostics`) |
| plan / `planned` | `deployment_id`, `plan_path`, `plan_digest`, `bundle_digest`, `tenant`, `actions`, `changes` |
| apply/status / `succeeded` or `no_changes` | `deployment_id`, `plan_digest`, `actions`, `changes`, `applied`, `skipped`, `pending`, `failed` |
| apply/status / `partial` | Same fields plus `failed_action`, `resume_hint` containing only `deploy apply --bundle <path> --plan <path>` with shell-safe display quoting |
| any / `failed`, `cancelled`, or `timed_out` | `deployment_id` when known, `plan_digest` when known, `actions` when available, `retryable` boolean |

Per-resource `valid` is `true`, `false`, or `null`; `null` is mandatory with `scope: deferred_to_apply`. Snapshot preflight reports only the result of its explicitly limited checks. `actions` contains only safe plan/action projections and state/results, never inline source/RDF/tokens. `changes` counts operations excluding `none`. `applied`, `skipped`, `pending`, and `failed` are arrays of action ordinals, not fabricated counts. `plan_path` and resume hints are local operator paths and are never sent to server audit.

## 5. Stable exit codes

| Code | Meaning | Typical outcomes |
| --- | --- | --- |
| 0 | Command completed successfully, including explicit deferred/preflight results, or verified no-op | Valid, valid with deferrals, planned, applied, no changes, current status |
| 1 | Unexpected CLI internal error | Unclassified implementation defect with safe diagnostic |
| 2 | Usage, configuration, schema, local file, or local digest error | Unknown option, invalid bundle, path escape, missing token configuration |
| 3 | Authentication or target negotiation failure | Invalid/expired/revoked token, tenant mismatch, incompatible API/version |
| 4 | Authenticated denial or non-disclosing unavailable resource | Capability/policy denial, cross-tenant/unknown exact resource |
| 5 | Actual server/domain-content validation failure | Invalid DSL/rule/policy content or RDF import failed |
| 6 | Conflict or stale plan/state | Idempotency conflict, changed immutable identity, expected-version mismatch, modified plan, invalid/expired/mismatched validation ticket during apply/resume |
| 7 | Governed resource/admission limit | Upload/source/body/resource quota or configured CLI bound exceeded |
| 8 | Transport/service failure, after actual bounded attempts when retryable | Timeout, connection failure, 429/502/503/504 after bounds, or remaining 5xx outcome (immediately when nonretryable) |
| 9 | Partial deployment | At least one mutation succeeded and an unresolved later failure remains |
| 10 | Local wait timeout or catchable operator interruption | Wait deadline, SIGINT, SIGTERM; no remote cancellation claim |

Exit `9` takes precedence over the underlying later-action code when any deployment mutation succeeded. Before any mutation, use the specific failure code. For `deploy status`, exit `9` while the verified state is partial, `5` for a failed import with no successful deployment changes, and `0` only for complete success/no changes. Administration DSL content failures map to exit 5 using `dsl_parse_error` or `dsl_validation_error`; actual role/policy content failures retain `validation_failed`. Invalid, expired, or mismatched validation tickets during apply/resume map to exit 6 because the plan/transient validation state is stale, not because newly supplied domain content failed validation. Forced SIGKILL or host failure cannot guarantee an exit/status write; resume reconciliation handles it.

## 6. Retry, timeout, and interruption matrix

| Outcome | Retry behavior |
| --- | --- |
| Connection failure, individual request timeout | Retry only within attempt/wait bounds using the same idempotency key for mutations |
| 429, 502, 503, 504 | Retry with bounded full-jitter backoff and valid `Retry-After` |
| 400, 401, 403, 404, 409, 413, 415, 422 | Do not retry; map to the stable exit category |
| Other 5xx | Retry only when explicitly classified safe/retryable; otherwise stop after the one actual attempt; either path maps to exit 8, subject to partial-deployment precedence |
| Snapshot `processing` | Poll exact snapshot ID with bounded interval/backoff until ready/failed or local wait deadline |
| SIGINT/SIGTERM | Stop after the current safe cancellation point, persist last verified state, exit 10; do not issue remote mutation/cancel |
| Client wait timeout | Exit 10 with last verified state; server import continues under its own lifecycle |

No retry loop resets merely because an action advanced; each action has its own request bound and the overall wait deadline remains absolute. Progress output never goes to stdout in JSON mode.

## 7. Minimal bundle example

```json
{
  "schema_version": "kamaru.deployment/v1",
  "name": "crm-foundations",
  "resources": [
    {"key": "crm", "kind": "ontology", "name": "crm"},
    {
      "key": "crm-v1", "kind": "snapshot",
      "ontology": {"ref": "crm"},
      "source": {
        "path": "rdf/crm.ttl",
        "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
        "bytes": 12345,
        "media_type": "text/turtle"
      }
    },
    {
      "key": "account-summary-v1", "kind": "access_pattern",
      "ontology": {"ref": "crm"}, "name": "crm.account-summary",
      "version": 1, "description": "Bounded account summary",
      "parameter_schema": {
        "type": "object",
        "properties": {"account": {"type": "string", "format": "iri"}},
        "required": ["account"],
        "additionalProperties": false
      },
      "source": {
        "path": "patterns/account-summary.km",
        "sha256": "abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789",
        "bytes": 456
      }
    },
    {
      "key": "crm-default", "kind": "default_snapshot",
      "ontology": {"ref": "crm"}, "snapshot": {"ref": "crm-v1"}
    }
  ]
}
```

The example digests/byte counts are illustrative and are not valid measurements or precomputed fixtures. Implementation tests must compute real values.
