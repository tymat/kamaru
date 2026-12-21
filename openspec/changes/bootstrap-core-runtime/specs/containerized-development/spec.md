## ADDED Requirements

### Requirement: Docker-isolated development
The project SHALL provide Dockerfiles and Compose configuration that run all project development tools, builds, services, and tests without requiring project-specific toolchains or dependencies on the host workstation.

#### Scenario: Contributor runs the complete local checks
- **WHEN** a contributor invokes the documented Compose commands for formatting, compilation, and tests
- **THEN** all checks execute inside containers and require no host installation of Elixir, Erlang, Mix, PostgreSQL, KM, Konclude, Node, or OpenSpec

#### Scenario: Contributor inspects the host requirements
- **WHEN** a contributor follows the development setup instructions on a clean workstation
- **THEN** only Docker and ordinary source-editing and version-control tools are required outside the containers

### Requirement: Reproducible pinned toolchains
Container images and project dependencies SHALL use recorded versions, and downloaded external binaries SHALL be verified against recorded SHA-256 checksums during image construction.

#### Scenario: External tool checksum matches
- **WHEN** a container build downloads a pinned KM or Konclude release artifact with a matching checksum
- **THEN** the build installs that artifact inside the image

#### Scenario: External tool checksum does not match
- **WHEN** a downloaded artifact differs from its recorded SHA-256 checksum
- **THEN** the container build fails without installing or executing the artifact

#### Scenario: Dependencies are resolved repeatedly
- **WHEN** two development images are built from the same pinned inputs
- **THEN** they use the same base images, external-tool versions, OpenSpec version, and locked Elixir dependencies

### Requirement: Compose development services
Compose SHALL provide application, PostgreSQL-with-vector-support, and OpenSpec tooling services with health and dependency behavior required for reliable development use.

#### Scenario: PostgreSQL-dependent container check runs
- **WHEN** a contributor starts the explicitly documented PostgreSQL-dependent tool/container check
- **THEN** Compose starts the PostgreSQL service and waits for its health check before running that command

#### Scenario: PostgreSQL development data is retained
- **WHEN** the PostgreSQL container is recreated using the same named development volume
- **THEN** its development data remains available

#### Scenario: OpenSpec is invoked
- **WHEN** a contributor invokes the documented OpenSpec Compose command
- **THEN** the pinned OpenSpec CLI runs inside its container against the mounted project without installing OpenSpec on the host

### Requirement: Development service isolation
Development services SHALL avoid unnecessary host exposure, and Konclude SHALL remain test-only tooling that is not invoked by Kamaru application code.

#### Scenario: PostgreSQL uses the default configuration
- **WHEN** the development Compose configuration starts PostgreSQL without an explicit host-port override
- **THEN** PostgreSQL is reachable only through the private Compose network

#### Scenario: Application code is inspected for reasoner integration
- **WHEN** the initial scaffold is built and tested
- **THEN** KM and Konclude are available as container tools but no application execution path invokes either binary

### Requirement: Containerized validation workflow
The project SHALL document and support Compose commands for formatting, compilation with warnings treated as errors, tests, and tool smoke checks.

#### Scenario: Formatting check runs
- **WHEN** a contributor runs the documented formatting command through Compose
- **THEN** `mix format --check-formatted` executes inside the application container

#### Scenario: Compile and test checks run
- **WHEN** a contributor runs the documented compile and test commands through Compose
- **THEN** `mix compile --warnings-as-errors` and `mix test` execute inside the application container and return their actual exit status

#### Scenario: Tool smoke checks run
- **WHEN** a contributor runs the documented tool smoke checks
- **THEN** the containers report the pinned KM, Konclude, PostgreSQL, and OpenSpec versions without installing host fallbacks
