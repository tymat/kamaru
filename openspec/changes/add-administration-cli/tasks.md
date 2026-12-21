## 1. Administration HTTP foundation

- [ ] 1.1 Add the authenticated `/api/v1/admin` route scope, shared error/idempotency envelopes, metadata endpoint, request IDs, rate/body limits, and normative OpenAPI fixtures without changing orchestrator routes.
- [ ] 1.2 Connect every controller to the ordinary delegated principal, exact existing capability checks, whole-ontology policy, tenant-safe repository context, non-disclosing lookups, and audit writer; verify that import-only authority cannot read existing ontologies or import status.
- [ ] 1.3 Implement durable scoped administrative idempotency records with request/payload fingerprints, identical-retry responses, conflicting-key rejection, concurrent-request serialization, and retention/cleanup tests.

## 2. Deployment resource APIs

- [ ] 2.1 Implement ontology ensure/exact lookup, streamed digest-checked staged RDF uploads, import creation/status, upload expiry/single-use behavior, and safe preflight-versus-ingestion results.
- [ ] 2.2 Implement access-pattern and reasoning-rule exact lookup, expiring exact-content/tenant/validator-bound validation tickets, immutable publication with fresh revalidation after change/expiry, `dsl_parse_error`/`dsl_validation_error` diagnostics, and duplicate/conflict handling.
- [ ] 2.3 Implement role validation/exact lookup/immutable version publication with registered capabilities and baseline-template compatibility.
- [ ] 2.4 Implement complete desired policy validation/current lookup/version publication with canonical unordered comparisons, exact role/token constraints, and no priority/fine-grained controls.
- [ ] 2.5 Delegate ready-default selection to the central snapshot service with `ontologies.default.manage`, matching policy, expected ontology version, exact snapshot identity, existing-session pinning, and read-only denial tests.

## 3. Bundle and plan implementation

- [ ] 3.1 Implement JSON Schema validation and semantic checks for all seven resource kinds, unique keys, unique immutable identities, single desired policy/default per ontology, references/dependencies, capabilities, policy rules, portable paths, regular-file containment, source encoding, and original-byte digests.
- [ ] 3.2 Implement canonical bundle/plan/output serialization, immutable-versus-mutable plan field separation, deployment UUIDs, per-action idempotency keys, symbolic bundle-created references, atomic owner-only plan writes, and target/content binding.
- [ ] 3.3 Implement server resolution and validate/plan action classification for create/import/publish/select/none/conflict, including `preflight_only` RDF, `deferred_to_apply` definitions/policies, `valid_with_deferred` output, and exact canonical no-op comparisons.

## 4. CLI transport and lifecycle

- [ ] 4.1 Build the native Elixir escript and pinned unprivileged CLI container entry point with no host toolchain, Docker socket, direct database, BEAM RPC, or generic HTTP proxy.
- [ ] 4.2 Implement documented flags/environment, token env/file input, expected-tenant checks, verified TLS/custom CA/loopback HTTP rules, redaction, and secret-safe diagnostics.
- [ ] 4.3 Implement `version`, `deploy validate`, `deploy plan`, `deploy apply`, and `deploy status`, one-object JSON output, stable exit codes, and no hidden interactive input requirement.
- [ ] 4.4 Implement bounded retry/backoff/`Retry-After`, request/wait timeouts, snapshot polling, SIGINT/SIGTERM handling, and explicit non-cancellation of server work.

## 5. Apply, resume, and audit behavior

- [ ] 5.1 Implement dependency-ordered fail-fast apply with ontologies before their policies/definitions/snapshots, roles before dependent policies, a bundle policy before other policy-protected mutations for that ontology, snapshots before defaults, deferred validation after exact dependency creation and before publication, and every default after all non-default success.
- [ ] 5.2 Implement exact request replay, ambiguous-result recovery, server reconciliation, symbolic-reference resolution from verified action results, stale plan/expected-version/content/target detection, expired staging/validation rejection, and no silent latest-version selection.
- [ ] 5.3 Implement per-action persisted state/results, partial-versus-unapplied failure reporting, forward-only resume/new-plan behavior, and prohibition on automatic immutable deletion/rollback.
- [ ] 5.4 Record exact resource/digest/version/actor/idempotency evidence through existing audit events without source/RDF/secrets/local paths and verify fail-closed audit commits.

## 6. Verification and handoff

- [ ] 6.1 Add API/schema conformance fixtures for every route, request/response/error, resource kind, output status, exit code, and internal JSON reference; validate all machine-readable contracts in Docker.
- [ ] 6.2 Add authorization, revocation, cross-tenant, malicious path/RDF/source, wildcard/fine-grained policy, secret-redaction, request-limit, concurrent idempotency, stale-version, and audit-failure tests.
- [ ] 6.3 Add interrupted upload/request, crash before/after commit, expired staging/validation, changed/tampered validation tickets, duplicate plan apply, retry exhaustion, local timeout/signal, lost/modified state, resume, and partial-deployment tests.
- [ ] 6.4 Add the synthetic-enterprise CLI deployment/reapply/conflict/mid-failure/default-pinning journey to end-to-end validation and retain redacted JSON results as release evidence.
- [ ] 6.5 Document container invocation, token provisioning, bundle examples, CI usage, partial recovery, actual limitations, and unpinned numeric settings; run all checks in Docker and strictly validate this change.
