## 1. Identity and role model

- [ ] 1.1 Implement tenant-scoped account schemas, normalized email/status rules, and account administration with explicit principal checks.
- [ ] 1.2 Implement the capability registry, versioned custom roles, explicit assigned role-version eligibility on every request, and tenant-safe validation without silently rewriting assignments.
- [ ] 1.3 Seed copyable baseline templates for administration, publication, execution, audit inspection, and operations observation.
- [ ] 1.4 Add the containerized initial tenant-administrator provisioning command without self-registration.

## 2. Scoped API tokens

- [ ] 2.1 Implement high-entropy token creation, one-time secret display, versioned HMAC-SHA-256 verifiers with deployment-managed key identifiers/rotation and constant-time comparison, public references, and safe metadata.
- [ ] 2.2 Enforce token capability and ontology subsets, expiration, revocation, and dependent account/role status.
- [ ] 2.3 Implement non-disclosing token authentication and construction of verified delegated principals.
- [ ] 2.4 Add token tests for malformed/unknown/expired/revoked credentials, excessive scope, disabled dependencies, and secret non-disclosure.

## 3. Whole-ontology authorization

- [ ] 3.1 Implement immutable policy versions and explicit allow/deny rules for stable ontology UUIDs with no priorities or fine-grained resources.
- [ ] 3.2 Implement total order-independent deny-over-allow/default-deny decisions with structured policy evidence.
- [ ] 3.3 Implement account → token/web session → execution delegation records, versioned authorization snapshots, current role-version/account/token eligibility at lease acquisition and bounded heartbeats, and audited safe cancellation on revocation/disablement without rewriting evidence.
- [ ] 3.4 Add decision-table, property, and integration tests covering capability intersections, default denial, deny precedence, policy order, tenant isolation, and coarse snapshot grants.

## 4. Contracts and verification

- [ ] 4.1 Publish principal, capability registry, policy decision, token authentication, and authorization-snapshot contracts for API and dashboard contributors.
- [ ] 4.2 Verify administration permissions are separated from ontology, execution, memory, and audit access with adversarial tests.
- [ ] 4.3 Run all checks in Docker, audit every scenario against evidence, and strictly validate the change with all tasks honestly reported.
