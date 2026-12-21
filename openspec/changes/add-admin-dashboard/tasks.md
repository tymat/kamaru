## 1. Identity and policy administration

- [ ] 1.1 Add account list/create/role-assign/enable/disable LiveViews with one-time temporary credentials and dependent-impact confirmation.
- [ ] 1.2 Add baseline-template cloning, custom role/version forms, registered capability selection, and assignment-version handling.
- [ ] 1.3 Add scoped token creation/expiration/revocation screens with subset validation and one-time non-persisted plaintext display.
- [ ] 1.4 Add immutable whole-ontology allow/deny policy forms, version/matched-rule summaries, dry-run decisions, and no priority/fine-grained controls.

## 2. Snapshot administration

- [ ] 2.1 Add ontology/version lists and streamed RDF upload forms with server-enforced type/size handling and bounded status refresh.
- [ ] 2.2 Connect import status, safe diagnostics, digest/triple counts, ready/failed states, canonical export, and audit references to actual snapshot services.
- [ ] 2.3 Call the central snapshot default service with `ontologies.default.manage`, matching policy and expected version, explain existing/new-session behavior, and test cross-tenant/not-ready/read-only rejection.

## 3. Access-pattern and rule publication

- [ ] 3.1 Add access-pattern metadata/parameter/plain-source forms, server validation locations, review digests/capabilities, exact-content-bound expiring validation tickets with revalidation after change/expiry, immutable publication, and new-version copying.
- [ ] 3.2 Add DL-safe rule plain-source forms, conservative safety/KM compilation validation, expiring exact-content-bound tickets and fresh revalidation, immutable versions, and no unsafe override.
- [ ] 3.3 Ensure definition screens expose no visual builder, raw SPARQL, arbitrary execute-as-publisher, or base-ontology mutation.

## 4. Verification

- [ ] 4.1 Add browser/integration tests for every capability boundary, forged events, CSRF, one-time secrets, deny precedence, assigned-role-version ineligibility, stale versions, import-only read denial, malicious imports, default races/read-only denial, changed/expired tickets, immutable definitions, and audit references.
- [ ] 4.2 Verify upload/export resource behavior, escaped source/RDF content, keyboard/accessibility flows, and bounded polling in containers.
- [ ] 4.3 Run all checks in Docker, audit every scenario, and strictly validate this change without adding parallel runtime semantics.
