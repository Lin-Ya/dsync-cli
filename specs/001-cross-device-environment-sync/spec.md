# Feature Specification: Cross-Device Development Environment Sync

**Feature Branch**: `spec`

**Created**: 2026-11-22

**Status**: Draft

**Input**: User description: "dsync 是一个跨设备开发环境同步工具，具体的需求和已经完成的功能你既可以查阅 docs 也可以查阅源码以及 e2e 测试。"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Set Up a New Device (Priority: P1)

As a developer setting up a new device, I want to provide or create a shared
configuration repository and run one repeatable setup flow so that my tools,
shell, configuration files, and system prerequisites are brought into a usable
state without manually repeating every step.

**Why this priority**: New-device setup is the primary value of a cross-device
synchronization tool and establishes the state required by every later workflow.

**Independent Test**: Starting from a clean user environment with the required
base command runner available, provide a valid shared configuration repository or
create one from the built-in starter content. Complete setup twice and verify that
the expected configuration, tools, and enabled system prerequisites are present,
and that the second run reports no outstanding work.

**Acceptance Scenarios**:

1. **Given** a new device and a valid shared configuration repository, **When** the
   user starts setup with that repository, **Then** the tool obtains the repository,
   records device-local settings, deploys the configuration, installs enabled system
   prerequisites, and installs the declared development tools.
2. **Given** a new device without a shared configuration repository, **When** the user
   chooses to create one, **Then** the tool creates a usable starter repository and
   deploys it locally.
3. **Given** a partially completed or interrupted setup, **When** the user repeats
   the same setup command, **Then** completed steps are recognized, remaining steps
   continue, and existing unrelated content is not overwritten.
4. **Given** a requested repository destination already contains unrelated content,
   **When** the user starts setup, **Then** the tool refuses to use that destination
   and leaves the existing content unchanged.

---

### User Story 2 - Synchronize Shared Configuration Safely (Priority: P1)

As a developer using more than one device, I want to bring shared configuration
changes to the current device and understand local differences before they are
replaced so that devices converge without losing work.

**Why this priority**: Safe convergence is the core recurring operation after initial
setup and directly protects the user's personal environment.

**Independent Test**: Use a fixture shared repository and two device states to create
remote changes, local changes, and a clean state. Run synchronization for each state
and verify the resulting deployment, conflict behavior, failure behavior, and status
report.

**Acceptance Scenarios**:

1. **Given** a clean local device and newer shared changes, **When** the user runs
   synchronization, **Then** the shared changes are obtained and deployed, enabled
   system prerequisites are reconciled, and declared tools are installed according
   to the shared tool state.
2. **Given** a locally modified managed file, **When** synchronization would replace
   it, **Then** the user is informed that the local file differs and can preserve it
   by explicitly capturing the change before synchronization.
3. **Given** a synchronization step fails, **When** the failure is reported, **Then**
   later deployment or installation steps are not run and the error identifies the
   failed operation.
4. **Given** the local state already matches the shared state, **When** the user runs
   synchronization again, **Then** no unnecessary change is made and the resulting
   status reports no drift or pending work.

---

### User Story 3 - Manage Tools and Local Configuration (Priority: P1)

As a developer, I want to add or remove development tools and change device-specific
settings without editing generated files by hand so that shared and local concerns
remain separate and changes can be propagated deliberately.

**Why this priority**: Tool and local-setting changes are the most common day-to-day
updates in a personal development environment.

**Independent Test**: In an initialized fixture repository, add and remove a declared
tool, change device-local identity, tags, and proxy settings, and inspect the shared
repository, deployed files, and local configuration after each operation.

**Acceptance Scenarios**:

1. **Given** a valid tool specification, **When** the user adds it, **Then** the
   shared tool declaration is updated, the tool is deployed and installed, the lock
   state is refreshed, and the repository change is committed.
2. **Given** a declared tool, **When** the user removes it, **Then** the declaration
   and lock state are updated and committed, while already-installed files or tool
   versions are not silently removed.
3. **Given** device-specific identity, tags, or proxy settings, **When** the user
   changes them through the local configuration commands, **Then** the local settings
   are validated and saved without entering the shared repository, and settings that
   affect rendered configuration are applied as documented.
4. **Given** an invalid local setting or an unknown setting name, **When** the user
   attempts to save it, **Then** the operation fails before writing a partial update.

---

### User Story 4 - Capture Deliberate Local Changes (Priority: P1)

As a developer who changed a managed file on the current device, I want to explicitly
capture that change into the shared configuration when it is safe to do so, while
being prevented from accidentally freezing device-specific rendered values into
shared templates.

**Why this priority**: Explicit reverse synchronization is necessary for useful
multi-device workflows while protecting shared configuration from accidental
machine-specific values.

**Independent Test**: Change an ordinary managed file, a managed template with
variables, an unmanaged file, and a newly managed file. Run capture for each and
verify the accepted, rejected, and guided outcomes.

**Acceptance Scenarios**:

1. **Given** an ordinary managed file changed locally, **When** the user captures it,
   **Then** the source configuration is updated and the user can commit or push it
   according to the selected options.
2. **Given** a managed file whose source contains variables, **When** the user tries
   to capture the rendered file, **Then** the tool refuses the operation and directs
   the user to edit the source template instead.
3. **Given** an unmanaged file, **When** the user tries to capture it, **Then** the
   tool refuses the operation and explains that it must first be explicitly managed.
4. **Given** a managed file with no local change, **When** the user captures it,
   **Then** the tool does not create an unnecessary repository change or empty commit.

---

### User Story 5 - Switch Sources and Validate Configuration (Priority: P2)

As a developer working in different network environments, I want to switch between
configured sources and validate all supported configuration variants so that the
same shared repository works predictably on each device.

**Why this priority**: Source switching and validation make a shared configuration
portable across geographic and operating-system differences.

**Independent Test**: Start with a fixture repository containing rendered settings,
switch between the configured source modes, and validate the repository under each
supported environment variant.

**Acceptance Scenarios**:

1. **Given** a configured device, **When** the user selects a different source mode,
   **Then** local settings and rendered configuration are updated together, including
   environment values used by newly started shells.
2. **Given** a repository with valid templates and a supported configuration manifest,
   **When** the user validates it, **Then** the tool evaluates the supported operating
   system and source-mode combinations and reports success or each specific failure.
3. **Given** an invalid manifest or template reference, **When** the user validates the
   repository, **Then** the tool reports a non-success result with the affected file
   or configuration entry.
4. **Given** encrypted configuration material, **When** the tool prepares deployment,
   **Then** encryption settings and recipient information are preserved without
   placing private decryption material in the shared repository.

---

### User Story 6 - Inspect, Diagnose, and Repair the Environment (Priority: P2)

As a developer maintaining a device, I want concise human-readable and structured
status, diagnostic, and plan output so that I can identify drift, missing tools,
failed prerequisites, and the next safe action.

**Why this priority**: Clear inspection reduces recovery time and prevents users from
making blind changes to personal configuration.

**Independent Test**: Construct healthy, drifted, incomplete, and invalid fixture
states. Run status, diagnostics, and prerequisite-plan commands in both human-readable
and structured-output modes and verify their findings, warnings, and exit outcomes.

**Acceptance Scenarios**:

1. **Given** a healthy environment, **When** the user requests status, **Then** the
   output identifies the device, source mode, repository state, configuration drift,
   tool state, and pending prerequisites, with empty collections represented as empty
   collections in structured output.
2. **Given** missing base tools, invalid local configuration, or a missing repository,
   **When** the user requests diagnostics, **Then** each issue is identified with a
   severity and a suggested corrective action, and a failed diagnostic result has a
   non-success exit status.
3. **Given** system prerequisites have not been reconciled, **When** the user requests
   a plan, **Then** the output distinguishes completed, pending, and manual actions
   without executing them.
4. **Given** a command is writing diagnostics to a non-interactive output, **When** it
   fails, **Then** results and error messages remain separated and the message is
   understandable without terminal-specific formatting.

---

### User Story 7 - Prepare a Windows Host and Linux Environment (Priority: P2)

As a developer starting from a Windows host, I want the host setup flow to prepare
an isolated Linux environment and continue safely across interruptions so that I do
not have to manually coordinate host prerequisites, environment initialization, and
configuration deployment.

**Why this priority**: Windows-host setup is a major supported entry path for the
cross-platform tool and must be safe to rerun after restart or first-run prompts.

**Independent Test**: In a disposable host environment, inspect the setup plan, execute
it with required permissions, interrupt at a restart or first-use boundary, then rerun
it and verify that completed steps are retained and the Linux environment reaches the
same clean status as direct setup.

**Acceptance Scenarios**:

1. **Given** a Windows host missing one or more supported host prerequisites, **When**
   the user requests a plan, **Then** the tool reports each completed, pending, and
   administrator-only action without changing the host.
2. **Given** the user explicitly runs host setup with the required permission, **When**
   setup is executed, **Then** the host environment, Linux environment integration,
   agent access, and in-environment configuration setup are performed as applicable.
3. **Given** setup requires a restart, first launch, or first-user action, **When** the
   tool reaches that boundary, **Then** it pauses with an actionable explanation and
   the same command can be run again to continue.
4. **Given** host configuration is changed, **When** the change is first applied, **Then**
   an equivalent recoverable backup is created before the original setting is changed.

---

### User Story 8 - Update and Operate the CLI Predictably (Priority: P3)

As a developer using the tool in scripts and interactive terminals, I want stable
commands, meaningful exit results, fast help, safe previews, and verified updates so
that routine operation remains predictable.

**Why this priority**: These qualities support every workflow but do not represent a
single setup or synchronization journey.

**Independent Test**: Exercise command help, version reporting, invalid arguments,
preview mode, structured output, and update installation against controlled fixtures
and verify output channels, exit statuses, and side effects.

**Acceptance Scenarios**:

1. **Given** a command that changes local or shared state, **When** the user requests
   a preview, **Then** the tool describes intended changes without performing them.
2. **Given** an invalid argument or unsupported structured-output option, **When** the
   user invokes a command, **Then** the tool prints usage guidance and returns the
   documented usage error status.
3. **Given** an available signed or checksum-verifiable release, **When** the user
   requests a self-update, **Then** the tool verifies the release before replacing the
   installed executable and reports the selected version.
4. **Given** a script invokes the CLI, **When** the command succeeds or fails, **Then**
   its output channels and exit status allow the script to distinguish success,
   diagnostics, detected problems, and usage or execution errors.

### Edge Cases

- A local configuration file is malformed or contains an unknown setting; commands
  that would rewrite it stop before changing it.
- A shared repository is absent, points to an invalid location, or uses a legacy layout;
  the tool reports the state and applies only supported compatibility behavior.
- The destination for a new clone already contains unrelated files; setup refuses rather
  than merging or overwriting them.
- The source repository has no remote, an unexpected remote, no upstream, unpushed commits,
  or configured mirror destinations; save reports the relevant state and each push failure.
- A local managed file and its shared source differ, including a rendered template whose
  local value cannot safely be reverse-captured; the user receives an explicit next step.
- A shared tool manifest has no lock state, has inconsistent lock state, or requests a
  tool that cannot be installed; installation reports the failure rather than silently
  using a different resolution.
- A prerequisite is unsupported on the current operating system, requires administrator
  access, needs a restart, or fails after partial progress; rerunning remains safe.
- Network access is unavailable, a release or dependency checksum is invalid, or a download
  exceeds its allowed wait; the operation stops without treating an incomplete download as
  valid.
- A user requests an unsupported operating system, shell, source mode, or structured-output
  combination; the command reports the invalid combination instead of ignoring it.
- Sensitive configuration uses encryption; decryption material is unavailable or cannot be
  preserved, so deployment stops rather than weakening protection.
- The user runs a write operation in preview mode; read-only inspection still works, while
  filesystem, repository, and host changes are not performed.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The tool MUST provide a repeatable setup flow that accepts an existing shared
  configuration repository, an existing local repository directory, or a built-in starter
  repository, and MUST reject mutually exclusive setup inputs.
- **FR-002**: The tool MUST maintain a clear separation between shared configuration state
  and device-local state; device-local settings MUST NOT be written to the shared repository
  unless the user explicitly changes shared source content.
- **FR-003**: The tool MUST support repeatable setup and synchronization operations that
  detect completed work, apply remaining work, and avoid unnecessary changes when the
  environment already matches the declared state.
- **FR-004**: The tool MUST deploy shared configuration files and rendered values to the
  user's environment, and MUST allow templates to vary by source mode, operating-system
  context, device tags, and configured user values.
- **FR-005**: The tool MUST manage declared development tools by supporting add, remove,
  installation, and lock-state refresh operations, and MUST report failures without silently
  falling back to an unverified or unlocked state.
- **FR-006**: The tool MUST provide explicit reverse synchronization for ordinary managed
  files and MUST reject capture of rendered files containing variables when the operation
  would replace shared template logic with device-specific output.
- **FR-007**: The tool MUST provide explicit repository save behavior that can commit shared
  changes, optionally push to the configured upstream, and optionally push to configured
  mirrors while identifying the destination of each failure.
- **FR-008**: The tool MUST support source-mode selection with a defined precedence between
  explicit command input, device-local settings, environment overrides, legacy state, and
  the default, and MUST apply the selected mode consistently to rendered files and shell
  environment values.
- **FR-009**: The tool MUST provide system-prerequisite planning and execution with explicit
  completed, pending, and manual states, support selecting a subset of steps, and remain
  safe to rerun after partial completion.
- **FR-010**: The tool MUST provide status and diagnostic reports that identify platform
  context, source mode and origin, repository and synchronization state, configuration drift,
  missing tools, pending prerequisites, warnings, and corrective actions.
- **FR-011**: The tool MUST provide structured output for supported inspection and planning
  operations, preserve stable field meanings, represent empty collections consistently, and
  reject structured-output requests on unsupported commands.
- **FR-012**: The tool MUST provide a validation operation that evaluates the shared manifest
  and all supported template/environment combinations and reports each error and warning
  with enough context to locate the problem.
- **FR-013**: The tool MUST provide a Windows-host setup flow that plans and, when authorized,
  applies host prerequisites, Linux-environment integration, agent access, and in-environment
  setup; it MUST pause at restart or first-use boundaries with an actionable rerun instruction.
- **FR-014**: The tool MUST create a recoverable backup before changing host configuration and
  MUST refuse or stop if required configuration, encryption recipient information, or other
  safety-critical state cannot be preserved.
- **FR-015**: The tool MUST support preview mode for write operations and MUST ensure preview
  mode does not modify local files, shared repositories, installed tools, or host settings.
- **FR-016**: The tool MUST keep errors distinguishable from normal results, return documented
  non-success statuses for detected problems and invalid invocations, and avoid terminal-only
  formatting when output is not interactive.
- **FR-017**: The tool MUST verify release and dependency integrity before installation or
  replacement, and MUST not treat failed, incomplete, or unverifiable downloads as valid.
- **FR-018**: The tool MUST support the documented shell initialization outputs and MUST expose
  proxy, source-mode, and environment integration behavior without requiring users to edit
  generated configuration by hand.
- **FR-019**: The tool MUST preserve secrets safety: sensitive material MUST NOT be stored or
  transmitted in plaintext by the tool, and decryption means MUST remain separate from shared
  encrypted data.
- **FR-020**: The tool MUST surface divergent local and shared configuration before applying a
  conflicting change and MUST require an explicit user resolution or capture action rather
  than silently preferring either side.
- **FR-021**: The tool MUST define and test path, permission, line-ending, and symbolic-link
  behavior for every supported environment and MUST reject implicit platform-dependent behavior.

### Key Entities *(include if feature involves data)*

- **Shared Configuration Repository**: The cross-device source of managed files, tool
  declarations, shared manifest values, templates, optional encrypted content, and repository
  history.
- **Device-Local Configuration**: Settings unique to one device, including source mode,
  repository location, proxy values, tags, and user identity used to render or commit changes.
- **Deployed Environment**: The files, shell settings, installed tools, and system prerequisites
  produced on a device from the shared and local configuration.
- **Configuration Manifest**: The shared declaration of repository metadata, tools, shell choices,
  enabled prerequisites, optional secret recipients, and template data.
- **Synchronization State**: The observable relationship among shared repository history,
  deployed files, local edits, installed tools, and pending prerequisites.
- **Host Setup Plan**: The ordered set of host and environment actions, each with completion,
  pending, manual, permission, and recovery information.
- **Release Artifact**: An installable tool update whose identity and integrity can be verified
  before replacement.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user starting from a clean supported device can complete the documented setup
  flow with one top-level setup command and no more than one rerun after an interruption, when
  required network access and permissions are available.
- **SC-002**: Running setup or synchronization twice against unchanged inputs produces zero
  additional configuration drift, zero missing declared tools, and zero pending enabled
  prerequisites on the second run.
- **SC-003**: For every supported inspection or planning command, structured output contains
  the documented fields, uses empty collections rather than missing or null collections for
  empty results, and returns a non-success status when the command detects a documented failure.
- **SC-004**: In fixture tests covering successful and failed synchronization, no step after the
  first failed step is executed, and every failure includes a human-readable corrective message.
- **SC-005**: In fixture tests for ordinary files, rendered templates, and unmanaged files, 100%
  of unsafe or ambiguous capture attempts are rejected with a next-step explanation, while
  accepted captures produce an intentional source change.
- **SC-006**: In supported host setup tests, every host configuration mutation has a recoverable
  backup available before mutation, and rerunning after a restart or first-use pause completes
  without repeating completed destructive work.
- **SC-007**: In supported environment variants, validation reports every invalid manifest or
  template combination with its affected context and reports success when all combinations are
  valid.
- **SC-008**: In installation and update tests, 100% of invalid or incomplete integrity checks
  prevent the affected executable, dependency, or configuration artifact from being accepted.
- **SC-009**: In usability checks with representative users, at least 90% can identify the next
  corrective command from status or diagnostic output without consulting source code.
- **SC-010**: Top-level and subcommand help return in under 100 milliseconds in the supported
  execution environments, excluding first-time installation and network operations.

## Assumptions

- The primary users are individual developers managing their own development environments across
  multiple personal devices.
- A shared configuration repository is the source of cross-device state; device-local settings
  are intentionally separate and are not automatically shared.
- Users provide the credentials and permissions needed for private repositories, system changes,
  host administration, and decryption; the tool does not invent or transport those credentials.
- The supported environment set is the one documented by the project: Linux, macOS, and Windows
  hosts using a Linux environment where applicable. Unsupported environments are out of scope.
- The documented external components remain user-visible dependencies, but this specification does
  not prescribe their implementation or storage mechanism.
- Existing v1 repository layouts remain supported only where the current compatibility behavior and
  migration rules document them; new shared repositories use the current layout.
- The default source mode is the project's documented default when the user has not explicitly
  selected one.
- System prerequisite lists are opt-in through the shared manifest; omitted prerequisites are not
  executed automatically.
- Self-update and dependency installation require network access unless the user supplies an
  appropriate local source supported by the command.
- Human-readable output is the default; structured output is available only for documented
  inspection and planning commands.
- This specification describes the current product capability and its user-facing contract; detailed
  implementation choices, dependency versions, and internal module boundaries are deferred to planning.
