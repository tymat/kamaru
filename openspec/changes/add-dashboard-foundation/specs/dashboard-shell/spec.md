## ADDED Requirements

### Requirement: Tenant-bound dashboard routes
The authenticated shell SHALL use `/t/:tenant_slug` routes bound to the web session's verified tenant and SHALL NOT provide cross-tenant impersonation or a universal tenant switcher.

#### Scenario: Route tenant matches session
- **WHEN** an authenticated user opens its own tenant shell
- **THEN** the layout displays the verified tenant/account and authorized navigation

#### Scenario: Route tenant differs from session
- **WHEN** a user changes the slug to another tenant
- **THEN** the shell denies access and does not expose that tenant's accounts, ontologies, or metadata

### Requirement: Shared delegated web principal
Dashboard authentication SHALL construct the same delegated principal model as API authentication, with a web-session reference in place of a token reference and current account/role status checks.

#### Scenario: Account is disabled while mounted
- **WHEN** an administrator disables the account associated with an active web session
- **THEN** subsequent mount/request/event authorization fails rather than relying on stale page state

### Requirement: Mount and mutation authorization
Every feature LiveView SHALL declare required capabilities/resource context, and every sensitive mount and `handle_event` SHALL invoke the shared authorizer before accessing or changing data.

#### Scenario: Navigation capability is absent
- **WHEN** a user lacks the capability for a feature destination
- **THEN** navigation omits it and direct route access is still denied

#### Scenario: Browser event is forged
- **WHEN** a user manually sends an event for a hidden or unauthorized action
- **THEN** the event is rejected and audited without executing the domain mutation

### Requirement: Accessible common shell
The shell SHALL provide semantic landmarks, tenant/account context, keyboard-operable navigation, associated labels, visible focus, accessible error/status announcements, and sufficient contrast.

#### Scenario: Keyboard user navigates the shell
- **WHEN** a user navigates navigation, forms, dialogs, and status controls without a pointer
- **THEN** all critical actions have visible focus, logical order, labels, and no keyboard trap

### Requirement: Shared bounded UI conventions
Feature screens SHALL use common bounded keyset lists, validated filters, immutable version/lifecycle badges, safe structured errors, duplicate-submit protection, and confirmation for sensitive changes.

#### Scenario: Sensitive action is submitted twice
- **WHEN** a user double-clicks a confirmed security-sensitive form action
- **THEN** UI duplicate protection and service idempotency/version checks prevent duplicate visible effects

#### Scenario: Audit link is unauthorized
- **WHEN** an execution view is visible to a principal without `audit.read`
- **THEN** its audit-reference link/details are withheld even though execution metadata remains available

### Requirement: Containerized self-hosted assets
Phoenix/LiveView and any asset tools SHALL run in Docker, use reviewed self-hosted assets, and SHALL NOT require host Node installation or third-party browser CDNs.

#### Scenario: Assets are built for tests
- **WHEN** the documented dashboard asset/test command runs
- **THEN** all compilation and asset steps execute inside containers using pinned dependencies and no remote browser-script dependency
