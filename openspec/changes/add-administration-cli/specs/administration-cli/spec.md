## ADDED Requirements

### Requirement: Containerized native administration CLI
Kamaru SHALL provide a native Elixir `kamaru` CLI in a pinned unprivileged container image that communicates only through the public administration HTTP API and requires no host Elixir, Node, Python, database driver, or Docker socket.

#### Scenario: Operator invokes the CLI container
- **WHEN** an operator runs the documented pinned image with a server URL and scoped API token
- **THEN** the `kamaru` entry point executes without installing a language toolchain or mounting the host Docker control socket

#### Scenario: CLI attempts a direct privileged connection
- **WHEN** configuration supplies a PostgreSQL address, BEAM cookie, LiveView event, local server path, or generic HTTP target instead of the supported administration API configuration
- **THEN** the CLI rejects or ignores it as unsupported rather than opening a privileged side channel

### Requirement: Noninteractive scoped authentication and verified transport
The CLI SHALL accept bearer secrets only through `KAMARU_TOKEN` or `KAMARU_TOKEN_FILE`, bind plans to an expected tenant, verify TLS without an insecure-disable option, and restrict plain HTTP to loopback development URLs.

#### Scenario: Token appears in process arguments
- **WHEN** a user attempts a token/password/credential command-line option
- **THEN** the CLI rejects the unsupported option and does not echo the supplied secret in usage or diagnostics

#### Scenario: Server certificate is invalid
- **WHEN** the target presents an untrusted, expired, or hostname-mismatched certificate and no valid explicit CA file resolves it
- **THEN** the CLI fails before sending the token or deployment content and offers no insecure bypass

#### Scenario: Plan targets an unexpected tenant
- **WHEN** authenticated metadata differs from the plan or `--expected-tenant` identity
- **THEN** validation/apply/status fails before any mutation and identifies only safe target mismatch details

### Requirement: Stable machine-readable output and exit codes
The CLI SHALL implement the normative `version`, `deploy validate`, `deploy plan`, `deploy apply`, and `deploy status` commands, emit exactly one schema-valid JSON object on stdout with `--output json`, and use the documented stable exit-code mapping.

#### Scenario: CI parses a successful plan
- **WHEN** `deploy plan --output json` succeeds
- **THEN** stdout contains one `kamaru.cli-output/v1` object with deployment ID, plan digest, action summaries, and no log prefixes or progress lines

#### Scenario: Deployment fails after earlier success
- **WHEN** at least one mutation commits and a later action cannot complete
- **THEN** the CLI emits `partial` with every action state and exits with the dedicated partial-deployment code rather than success or generic failure

#### Scenario: Diagnostics contain an audit reference
- **WHEN** JSON output includes request/audit references
- **THEN** they are structured optional fields and do not expose protected response bodies or imply audit-read permission

### Requirement: Bounded retry and honest asynchronous waiting
The CLI SHALL use bounded exponential backoff with jitter for retryable transport failures, 429, 502, 503, and 504, honor `Retry-After`, retry mutations only with their stable idempotency key, and poll snapshot state within a bounded client wait. Remaining 5xx outcomes SHALL map to exit 8 after the actual bounded attempts (one when nonretryable), with partial-deployment exit 9 retaining precedence.

#### Scenario: Response is lost after a publication commit
- **WHEN** the CLI encounters a retryable ambiguous transport outcome
- **THEN** it repeats the exact request/key, reconciles the original resource, and does not advance after creating a duplicate version

#### Scenario: Rate limit supplies a retry delay
- **WHEN** the server returns 429 with `Retry-After`
- **THEN** the CLI respects that delay within its configured retry/wait bounds and does not tight-loop

#### Scenario: Client wait expires during RDF import
- **WHEN** the configured wait timeout expires while a snapshot remains processing
- **THEN** the CLI returns the local timeout outcome, preserves resumable state, and does not claim that the server import was cancelled or failed

#### Scenario: Validation ticket expires during apply
- **WHEN** apply/resume encounters an expired, invalid, or content-mismatched validation ticket
- **THEN** it stops with stale-plan exit 6 rather than actual domain-content exit 5 and requires a newly validated plan

#### Scenario: Read-only status lacks an ambiguous import identity
- **WHEN** an import response was lost before its snapshot UUID was recorded
- **THEN** plain status reports unverified/pending without a mutation or name-based inference, and apply alone replays the original idempotent request

### Requirement: Secret-safe and interrupt-safe operation
The CLI SHALL redact credentials, authorization/cookie headers, source/RDF bodies, and secret-bearing configuration from output/files, write plans atomically with owner-only permissions, and handle catchable interruption without fabricating remote state.

#### Scenario: HTTP debug logging is enabled
- **WHEN** verbose diagnostics are requested for an authorized deployment
- **THEN** logs contain safe method/route/status/timing metadata but no bearer token, source/RDF payload, secret environment value, or credentialed URL

#### Scenario: Operator interrupts an apply
- **WHEN** the CLI receives SIGINT or SIGTERM between requests or while waiting
- **THEN** it stops local work, reports the timeout/cancellation mapping with last verified states, and neither rolls back nor asserts remote cancellation

#### Scenario: Process is killed before state is flushed
- **WHEN** a later invocation resumes a plan whose local action state is stale or absent
- **THEN** the CLI reconciles server/idempotent state before advancing instead of trusting the local marker
