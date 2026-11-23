---

description: "Implementation tasks for dsync technical-stack safety, reliability, and cross-platform improvements"
---

# Tasks: Cross-Device Development Environment Sync

**Input**: Design documents from `/specs/001-cross-device-environment-sync/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, and
`quickstart.md`

**Tests**: Test tasks are included because the specification defines independent acceptance
scenarios, measurable test outcomes, contract stability, and cross-platform E2E validation.

**Organization**: Tasks are grouped by user story. Foundational safety seams must be completed
before story-specific workflow changes.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish the implementation baseline without changing user-visible behavior.

- [ ] T001 Record the current command, exit-code, output-channel, dependency, and supported-platform baseline in `specs/001-cross-device-environment-sync/contracts/cli.md` and `docs/testing-guide.md`
- [ ] T002 [P] Add a deterministic local toolchain preflight section for the declared Go version, formatting, static analysis, race tests, and required external tools in `docs/testing-guide.md`
- [ ] T003 [P] Add CI preflight diagnostics that print the selected Go version and dependency versions before tests in `.github/workflows/ci.yml`
- [ ] T004 [P] Add isolated fixtures for artifact downloads, checkpoints, conflicts, permissions, line endings, and symbolic links under `internal/testdata/` without including real secrets
- [ ] T005 Add a traceability table linking FR-001 through FR-021 and SC-001 through SC-010 to implementation and test locations in `specs/001-cross-device-environment-sync/plan.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement reusable safety and reporting seams before changing any user workflow.

**⚠️ CRITICAL**: No user story implementation may begin until this phase is complete.

- [ ] T006 Define the external artifact interface and verification result types in `internal/artifact/artifact.go`, including source, version, expected digest or attestation, size limit, destination, and execution mode from `data-model.md` (`External Artifact.source`, `External Artifact.version_or_revision`, `External Artifact.expected_digest_or_attestation`, `External Artifact.size_limit`, `External Artifact.destination`, `External Artifact.execution_mode`)
- [ ] T007 Implement bounded, timeout-aware downloads with temporary files, response-size limits, digest verification, cleanup, and safe error messages in `internal/artifact/download.go`; cover `External Artifact.source`, `External Artifact.size_limit`, and `External Artifact.expected_digest_or_attestation` from `data-model.md`
- [ ] T008 [P] Add artifact verification unit tests for digest mismatch, oversized responses, stalled responses, interrupted downloads, malformed archives, and cleanup in `internal/artifact/download_test.go`
- [ ] T009 Define the filesystem checkpoint interface and operation types in `internal/filesystem/checkpoint.go`, including operation, targets, backup location, permissions, restore status, and retention policy from `data-model.md` (`Checkpoint.operation`, `Checkpoint.targets`, `Checkpoint.backup_location`, `Checkpoint.original_permissions`, `Checkpoint.restore_status`, `Checkpoint.retention_or_cleanup_policy`)
- [ ] T010 Implement checkpoint creation, restore, retention, and failure-stop behavior in `internal/filesystem/checkpoint.go`; enforce `Checkpoint.created_at` and `Checkpoint.id` generation without exposing sensitive paths or contents in normal output
- [ ] T011 [P] Implement permission-preserving temporary writes and atomic replacement in `internal/filesystem/atomic.go`, covering `Checkpoint.original_permissions` and platform-specific replacement behavior from `data-model.md`
- [ ] T012 [P] Add filesystem tests for checkpoint-before-write, checkpoint failure, restore after partial failure, existing-backup preservation, dry-run, permissions, line endings, and symbolic links in `internal/filesystem/checkpoint_test.go` and `internal/filesystem/atomic_test.go`
- [ ] T013 Define deployment-plan types and transitions in `internal/filesystem/plan.go`, covering `Deployment Plan.operation`, `Deployment Plan.preconditions`, `Deployment Plan.read_actions`, `Deployment Plan.write_actions`, `Deployment Plan.external_actions`, `Deployment Plan.preview`, `Deployment Plan.confirmation_required`, `Deployment Plan.checkpoint_id`, and `Deployment Plan.ordered_steps` from `data-model.md`
- [ ] T014 [P] Define configuration conflict types, resolution strategies, and transitions in `internal/conflict/conflict.go`, covering `Configuration Conflict.id`, `Configuration Conflict.target_path`, `Configuration Conflict.local_snapshot`, `Configuration Conflict.shared_snapshot`, `Configuration Conflict.base_snapshot`, `Configuration Conflict.conflict_kind`, `Configuration Conflict.allowed_resolution_strategies`, and `Configuration Conflict.selected_resolution` from `data-model.md`
- [ ] T015 [P] Add conflict detection and serialization tests for detected, reported, blocked, resolved, and applied states in `internal/conflict/conflict_test.go`
- [ ] T016 Define capability-report types in `internal/platform/capability.go`, covering `Capability Report.platform`, `Capability Report.available_commands`, `Capability Report.network_mode`, `Capability Report.interactive`, `Capability Report.administrator`, `Capability Report.filesystem_features`, and `Capability Report.supported_operations` from `data-model.md`
- [ ] T017 [P] Add capability detection tests for Linux, macOS, Windows, WSL, missing commands, non-interactive execution, permissions, line endings, and symbolic-link support in `internal/platform/capability_test.go`
- [ ] T018 Define stable structured error and report envelopes in `internal/cli/report.go`, including status, operation, items, warnings, errors, conflicts, checkpoint summary, next actions, and error fields `code`, `message`, `step`, `path`/`target`, and `retryable` from `contracts/cli.md`
- [ ] T019 Implement secret redaction for environment values, command arguments, authorization headers, paths containing sensitive values, and nested structured reports in `internal/cli/redact.go`
- [ ] T020 [P] Add CLI contract tests for stdout/stderr separation, exit classes, stable error codes, empty arrays, redaction, non-interactive output, and unsupported `--json` handling in `internal/cli/report_test.go` and `internal/cli/cli_test.go`
- [ ] T021 Extend `internal/workflow/env.go` so workflow operations receive artifact, filesystem, conflict, capability, clock, and confirmation dependencies rather than constructing them internally; preserve `exec.Real`, `exec.DryRun`, and `exec.Recording` adapters
- [ ] T022 Add foundational integration tests proving a failed step prevents later steps and that dry-run performs no writes, downloads, commits, pushes, installs, or host mutations in `internal/workflow/safety_test.go`

**Checkpoint**: Artifact, checkpoint, conflict, capability, and CLI-report seams are available and
independently tested. Existing workflows still pass their baseline tests.

---

## Phase 3: User Story 1 - Set Up a New Device (Priority: P1) 🎯 MVP

**Goal**: Make initial and repeated setup safe, verifiable, resumable, and non-destructive.

**Independent Test**: Run setup in isolated clone and starter-repository fixtures twice, including
an interrupted run and a destination containing unrelated content; verify convergence, checkpoint
creation, and refusal to overwrite unrelated data.

- [ ] T023 [P] [US1] Add setup-plan tests for repository address, local source, starter source, and mutually exclusive inputs in `internal/workflow/init_test.go`
- [ ] T024 [P] [US1] Add setup tests proving an unrelated existing clone destination is unchanged and no clone starts in `internal/workflow/init_test.go`
- [ ] T025 [US1] Refactor `internal/workflow/init.go` to build a `Deployment Plan` with explicit preconditions, ordered steps, and checkpoint requirements before installing tools or writing local configuration; cite `data-model.md` `Deployment Plan.preconditions`, `Deployment Plan.ordered_steps`, and `Deployment Plan.checkpoint_id`
- [ ] T026 [US1] Route mise/chezmoi dependency installation in `internal/workflow/init.go` through `internal/artifact/` and preserve `External Artifact.expected_digest_or_attestation` and atomic destination replacement from `data-model.md`
- [ ] T027 [US1] Route local configuration and generated chezmoi configuration writes through `internal/filesystem/` in `internal/workflow/init.go` and `internal/workflow/chezmoiconfig.go`; preserve `Local Configuration.repo_path`, `Local Configuration.geo`, and `Local Configuration.proxy_settings` constraints from `data-model.md`
- [ ] T028 [US1] Add setup failure and rerun integration coverage for dependency failure, repository failure, configuration-write failure, and partial completion in `internal/workflow/init_test.go`
- [ ] T029 [US1] Update setup output and documentation to report checkpoint creation, blocked/manual actions, safe rerun instructions, and the exact next action in `internal/workflow/init.go` and `docs/usage-guide.md`
- [ ] T030 [US1] Run the clone and create setup scenarios twice and verify zero drift, zero missing tools, and zero pending prerequisites in `e2e/init.sh`

**Checkpoint**: User Story 1 is independently testable as the MVP with safe repeated setup.

---

## Phase 4: User Story 2 - Synchronize Shared Configuration Safely (Priority: P1)

**Goal**: Make synchronization explicit about conflicts, recoverable before writes, and fail-stop.

**Independent Test**: Use two repository/device fixtures with clean, remote-changed, local-changed,
and divergent states; verify safe convergence, conflict blocking, checkpoint recovery, and failure
ordering.

- [ ] T031 [P] [US2] Add sync conflict fixtures and tests for local drift, shared changes, base snapshots, and unresolved resolution in `internal/workflow/sync_test.go` and `internal/conflict/conflict_test.go`
- [ ] T032 [P] [US2] Add sync checkpoint tests proving a backup exists before deployment and that failed apply does not run provision or tool installation in `internal/workflow/safety_test.go`
- [ ] T033 [US2] Refactor `internal/workflow/sync.go` to produce a deployment plan, detect `Configuration Conflict.local_snapshot`, `Configuration Conflict.shared_snapshot`, and `Configuration Conflict.base_snapshot`, and block without explicit resolution
- [ ] T034 [US2] Integrate checkpoint creation and recovery into `internal/workflow/sync.go` and `internal/workflow/chezmoiconfig.go` for generated configuration and deployment targets; cite `data-model.md` `Checkpoint.targets`, `Checkpoint.backup_location`, and `Checkpoint.restore_status`
- [ ] T035 [US2] Replace direct interactive-only conflict handling with stable human and structured conflict output using `internal/cli/report.go` and `contracts/cli.md`
- [ ] T036 [US2] Preserve locked tool installation and explicit failure-stop behavior in `internal/workflow/sync.go`, with regression coverage for missing or inconsistent lock state in `internal/workflow/sync_test.go`
- [ ] T037 [US2] Extend `docs/usage-guide.md` with sync conflict resolution, checkpoint recovery, and retry semantics
- [ ] T038 [US2] Extend `e2e/init.sh` or add `e2e/sync.sh` to verify clean sync, local drift, remote changes, unresolved conflicts, and second-run convergence

**Checkpoint**: User Story 2 is independently testable without silently overwriting local or shared state.

---

## Phase 5: User Story 3 - Manage Tools and Local Configuration (Priority: P1)

**Goal**: Make tool and device-local changes transactional, validated, and safe from plaintext or
partial configuration writes.

**Independent Test**: Add/remove tools and update identity, tags, proxy, and repository settings in
isolated fixtures; verify shared/local separation, lockfile safety, rollback behavior, and no partial
writes.

- [ ] T039 [P] [US3] Add local configuration validation tests for unknown keys, invalid source modes, malformed TOML, invalid repository paths, and partial-write prevention in `internal/workflow/localconfig_test.go` and `internal/config/config_test.go`
- [ ] T040 [P] [US3] Add tool-management tests for lockfile write failure, artifact verification failure, no-op removal, and already-installed tool preservation in `internal/workflow/tool_test.go`
- [ ] T041 [US3] Route `config set`, `config unset`, and `SaveLocal` writes through `internal/filesystem/` with checkpoint and atomic replacement; cite `data-model.md` `Local Configuration.geo`, `Local Configuration.tags`, `Local Configuration.repo_path`, `Local Configuration.user_identity`, and `Local Configuration.proxy_settings`
- [ ] T042 [US3] Refactor `internal/workflow/tool.go` to stage configuration and lockfile changes through checkpoint-aware writes and to report `Deployment Plan.write_actions` and `Deployment Plan.external_actions` from `data-model.md`
- [ ] T043 [US3] Ensure tool installation and lock refresh use the unified artifact/integrity path where downloads are initiated by dsync, without leaking credentials in `internal/mise/` and `internal/workflow/tool.go`
- [ ] T044 [US3] Add structured tool and local-configuration errors with stable codes and next actions in `internal/cli/report.go` and `internal/workflow/localconfig.go`
- [ ] T045 [US3] Update `docs/usage-guide.md` with transactional local settings, lockfile recovery, secret handling, and explicit shared/local boundaries

**Checkpoint**: User Story 3 is independently testable with no partial local configuration or tool-state writes.

---

## Phase 6: User Story 4 - Capture Deliberate Local Changes (Priority: P1)

**Goal**: Capture safe local changes explicitly while blocking ambiguous template and unmanaged-file
operations.

**Independent Test**: Capture an ordinary managed file, a rendered template, an unmanaged file, a
newly managed file, and an unchanged file; verify accepted, blocked, and no-op results.

- [ ] T046 [P] [US4] Add capture tests for ordinary files, variable-bearing templates, unmanaged files, unchanged files, checkpoint failure, and source-write failure in `internal/workflow/sync_test.go`
- [ ] T047 [US4] Refactor `internal/workflow/sync.go` capture logic to create a `Deployment Plan` and checkpoint before source modification; cite `data-model.md` `Deployment Plan.write_actions`, `Deployment Plan.checkpoint_id`, and `Checkpoint.targets`
- [ ] T048 [US4] Map template-variable and unmanaged-file cases to `Configuration Conflict.conflict_kind`, `Configuration Conflict.allowed_resolution_strategies`, and `Configuration Conflict.selected_resolution` from `data-model.md` instead of only returning free-form errors
- [ ] T049 [US4] Ensure capture does not create an empty commit and does not include unrequested files in `internal/workflow/sync.go` and `internal/gitrepo/gitrepo.go`
- [ ] T050 [US4] Update `contracts/cli.md` and `docs/usage-guide.md` with capture resolution strategies, blocked states, and safe next commands

**Checkpoint**: User Story 4 is independently testable and cannot freeze rendered device values into shared templates silently.

---

## Phase 7: User Story 5 - Switch Sources and Validate Configuration (Priority: P2)

**Goal**: Make source-mode changes deterministic and validate every supported configuration variant
without unsafe writes or secret loss.

**Independent Test**: Switch source modes in v1 and current-layout fixtures, validate all supported
operating-system/source combinations, and verify encrypted configuration preservation.

- [ ] T051 [P] [US5] Add source-mode precedence and rendered-output regression tests for environment, local settings, legacy state, and default values in `internal/config/config_test.go`, `internal/workflow/contract_test.go`, and `internal/workflow/chezmoiconfig_test.go`
- [ ] T052 [P] [US5] Add validation matrix tests for invalid manifest values, missing template data, unsupported platform combinations, and deterministic ordering in `internal/workflow/verify_test.go`
- [ ] T053 [US5] Route `internal/workflow/geo.go` and `internal/workflow/chezmoiconfig.go` through checkpoint-aware atomic writes and preserve encryption recipient state before reconfiguration; cite `data-model.md` `Local Configuration.geo`, `Checkpoint.original_permissions`, and `Checkpoint.restore_status`
- [ ] T054 [US5] Extend `internal/workflow/verify.go` to use capability reports and stable structured errors for platform/source cells; cite `data-model.md` `Capability Report.platform`, `Capability Report.filesystem_features`, and `Capability Report.supported_operations`
- [ ] T055 [US5] Add secrets-preservation tests proving private decryption material is never copied to shared output or diagnostic output in `internal/workflow/safety_test.go` and `internal/cli/report_test.go`
- [ ] T056 [US5] Update `docs/usage-guide.md` with source-mode precedence, validation matrix semantics, encryption preservation, and failure recovery

**Checkpoint**: User Story 5 is independently testable across source modes and validation variants.

---

## Phase 8: User Story 6 - Inspect, Diagnose, and Repair the Environment (Priority: P2)

**Goal**: Provide stable, actionable human and structured reports for platform, drift, tools,
prerequisites, conflicts, and recoverable failures.

**Independent Test**: Run status, doctor, verify, and prerequisite planning against healthy, drifted,
missing-dependency, invalid-config, conflict, and blocked fixtures in text and structured modes.

- [ ] T057 [P] [US6] Add report tests for stable field names, empty arrays, severity/status values, next actions, checkpoint summaries, conflict summaries, and secret redaction in `internal/workflow/workflow_test.go` and `internal/cli/report_test.go`
- [ ] T058 [US6] Refactor `internal/workflow/status.go`, `internal/workflow/doctor.go`, and `internal/workflow/provision.go` to consume one `Capability Report` and one structured report envelope; cite `data-model.md` `Device Context.capabilities`, `Capability Report.available_commands`, and `Capability Report.network_mode`
- [ ] T059 [US6] Add explicit blocked/manual status for missing permissions, unsupported platform steps, restart-required actions, and unresolved conflicts in `internal/platform/`, `internal/provision/`, and `internal/workflow/doctor.go`
- [ ] T060 [US6] Ensure read-only commands perform no writes, downloads, commits, pushes, or installations and add regression assertions in `internal/workflow/safety_test.go`
- [ ] T061 [US6] Add status/doctor/verify JSON contract coverage for `status`, `operation`, `items`, `warnings`, `errors`, `conflicts`, `checkpoint`, and `next_actions` in `internal/cli/cli_test.go`
- [ ] T062 [US6] Update `docs/usage-guide.md` and `docs/testing-guide.md` with stable error codes, report fields, and recovery command guidance

**Checkpoint**: User Story 6 is independently testable by scripts and interactive users without parsing localized prose.

---

## Phase 9: User Story 7 - Prepare a Windows Host and Linux Environment (Priority: P2)

**Goal**: Make Windows/WSL host setup capability-driven, backed up before mutation, and safely
repeatable after restarts or first-use boundaries.

**Independent Test**: Run host plan and setup in isolated Windows fixtures, simulate missing admin
rights, Docker settings changes, WSL migration, restart pauses, and reruns; verify backups and final
Linux environment convergence.

- [ ] T063 [P] [US7] Add Windows/WSL capability and filesystem contract tests for path conversion, permissions, line endings, symbolic links, administrator state, and localized command output in `internal/host/host_test.go`, `internal/host/realwsl_test.go`, and `internal/platform/capability_test.go`
- [ ] T064 [P] [US7] Add host checkpoint tests for Docker settings, WSL export/import, interrupted migration, existing backups, and restore guidance in `internal/host/host_test.go`
- [ ] T065 [US7] Refactor `internal/host/steps.go` to use the filesystem checkpoint seam before Docker settings mutation and WSL migration; cite `data-model.md` `Checkpoint.targets`, `Checkpoint.backup_location`, `Checkpoint.restore_status`, and `Deployment Plan.confirmation_required`
- [ ] T066 [US7] Replace direct shell download execution for host-invoked Linux assets with the artifact adapter and explicit `External Artifact.execution_mode` and `External Artifact.expected_digest_or_attestation` from `data-model.md`
- [ ] T067 [US7] Centralize host capability detection and blocked/manual results in `internal/host/host.go`, preserving stable exit behavior and rerun explanations
- [ ] T068 [US7] Extend `e2e/wsl-host.sh` and Windows CI coverage to verify host setup twice, backup-before-mutation, restart pause, and final structured status convergence
- [ ] T069 [US7] Update `docs/ssh-agent.md`, `docs/docker.md`, `docs/testing-guide.md`, and `docs/usage-guide.md` with backup restoration and host rerun procedures

**Checkpoint**: User Story 7 is independently testable on disposable Windows/WSL environments.

---

## Phase 10: User Story 8 - Update and Operate the CLI Predictably (Priority: P3)

**Goal**: Harden self-update, preview, help, command errors, and machine-facing behavior.

**Independent Test**: Exercise help, version, invalid arguments, unsupported JSON, dry-run, verified
updates, interrupted updates, and non-interactive execution against controlled fixtures.

- [ ] T070 [P] [US8] Add self-update tests for digest mismatch, missing asset, interrupted replacement, target permissions, forced reinstall, and secret redaction in `internal/workflow/selfupdate_test.go` and `internal/release/release_test.go`
- [ ] T071 [P] [US8] Add CLI behavior tests for help latency, output channels, usage failures, documented exit classes, dry-run side-effect absence, and unsupported flags in `internal/cli/cli_test.go`
- [ ] T072 [US8] Route `internal/release/release.go` and `internal/workflow/selfupdate.go` through the artifact adapter with response-size limits, digest verification, atomic replacement, and stable error codes
- [ ] T073 [US8] Audit every `internal/provision/steps.go` remote download and shell-script path; replace unverified `curl | sh`, `curl` archive downloads, and direct extraction with verified artifact operations or explicit manual-install states
- [ ] T074 [US8] Add help/startup benchmark coverage and ensure command construction performs no network access in `internal/cli/cli_test.go` and `internal/workflow/`
- [ ] T075 [US8] Update `README.md`, `docs/usage-guide.md`, and `docs/testing-guide.md` with the final CLI contract, preview risks, integrity guarantees, and supported platform matrix

**Checkpoint**: User Story 8 is independently testable for interactive use, scripts, and verified updates.

---

## Phase 11: Polish & Cross-Cutting Concerns

**Purpose**: Close quality gates and validate the complete design against the constitution.

- [ ] T076 [P] Add cross-platform golden fixtures for LF/CRLF, permission modes, executable bits, path separators, and symbolic-link behavior under `internal/filesystem/testdata/`
- [ ] T077 [P] Add a repository-wide secret-leak regression scan for test fixtures, logs, structured reports, temporary names, and command rendering in `scripts/check-secrets.sh`
- [ ] T078 [P] Add shellcheck coverage for new safety and validation scripts in `.github/workflows/ci.yml`
- [ ] T079 Run `gofmt`, `go vet ./...`, race tests, coverage checks, Linux/macOS/Windows CI, container E2E, and WSL E2E according to `specs/001-cross-device-environment-sync/quickstart.md`
- [ ] T080 Compare implementation behavior against every item in `specs/001-cross-device-environment-sync/contracts/cli.md` and record any intentional compatibility exception in `specs/001-cross-device-environment-sync/plan.md`
- [ ] T081 Update `docs/usage-guide.md` and `docs/testing-guide.md` with recovery examples discovered during implementation and remove stale claims about unverified downloads or silent conflict handling
- [ ] T082 Run the complete quickstart validation and confirm the Constitution Check remains passing for secrets safety, data loss prevention, explicit conflicts, fail-loudly behavior, determinism, and cross-platform intent

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No implementation dependency; establishes baseline documentation, fixtures, and traceability.
- **Foundational (Phase 2)**: Depends on Setup; blocks all user-story work because every story uses artifact, filesystem, conflict, capability, or report seams.
- **US1 (Phase 3)**: Depends on Foundational; MVP setup path.
- **US2 (Phase 4)**: Depends on Foundational and reuses US1 setup fixtures, but its conflict/checkpoint tests are independently executable.
- **US3 (Phase 5)**: Depends on Foundational; can proceed in parallel with US1/US2 after shared seams exist.
- **US4 (Phase 6)**: Depends on Foundational and the shared report/checkpoint seams; can proceed in parallel with US3.
- **US5 (Phase 7)**: Depends on Foundational; integrates with setup/configuration generation but remains independently testable.
- **US6 (Phase 8)**: Depends on Foundational and the report/capability seams; should integrate after the first story-specific reports exist.
- **US7 (Phase 9)**: Depends on Foundational and artifact/checkpoint seams; can proceed in parallel with US5/US6.
- **US8 (Phase 10)**: Depends on the artifact/report seams; can proceed in parallel with US7 after foundational work.
- **Polish (Phase 11)**: Depends on all selected stories and must run before release.

### User Story Completion Order

```text
Phase 1 → Phase 2
            ├─→ US1 (MVP)
            ├─→ US2
            ├─→ US3 ─→ US4
            ├─→ US5
            ├─→ US6
            ├─→ US7
            └─→ US8
                    ↓
                 Polish
```

### Data-Model Constraint Coverage

- `Device Context.home_path`, `Device Context.config_path`, `Device Context.platform`, `Device Context.environment`, and `Device Context.capabilities` are implemented through T021 and T058.
- `Shared Configuration Repository.root_path`, `Shared Configuration Repository.layout`, `Shared Configuration Repository.manifest`, `Shared Configuration Repository.source_path`, `Shared Configuration Repository.branch`, `Shared Configuration Repository.upstream`, `Shared Configuration Repository.ahead`, `Shared Configuration Repository.behind`, `Shared Configuration Repository.dirty`, and `Shared Configuration Repository.remote_targets` are covered by T025, T033, T042, and T058.
- `Local Configuration.geo`, `Local Configuration.tags`, `Local Configuration.repo_path`, `Local Configuration.user_identity`, and `Local Configuration.proxy_settings` are explicitly cited in T027, T041, and T053.
- `Deployment Plan.operation`, `Deployment Plan.preconditions`, `Deployment Plan.read_actions`, `Deployment Plan.write_actions`, `Deployment Plan.external_actions`, `Deployment Plan.preview`, `Deployment Plan.confirmation_required`, `Deployment Plan.checkpoint_id`, and `Deployment Plan.ordered_steps` are explicitly cited in T013, T025, T034, T042, T047, and T065.
- `Checkpoint.id`, `Checkpoint.operation`, `Checkpoint.created_at`, `Checkpoint.targets`, `Checkpoint.backup_location`, `Checkpoint.original_permissions`, `Checkpoint.restore_status`, and `Checkpoint.retention_or_cleanup_policy` are covered by T009–T012, T034, T053, and T065.
- `Configuration Conflict.id`, `Configuration Conflict.target_path`, `Configuration Conflict.local_snapshot`, `Configuration Conflict.shared_snapshot`, `Configuration Conflict.base_snapshot`, `Configuration Conflict.conflict_kind`, `Configuration Conflict.allowed_resolution_strategies`, and `Configuration Conflict.selected_resolution` are covered by T014, T033, T035, T046, and T048.
- `External Artifact.name`, `External Artifact.source`, `External Artifact.version_or_revision`, `External Artifact.expected_digest_or_attestation`, `External Artifact.size_limit`, `External Artifact.destination`, and `External Artifact.execution_mode` are covered by T006–T008, T026, T043, T066, and T072–T073.
- `Capability Report.platform`, `Capability Report.available_commands`, `Capability Report.network_mode`, `Capability Report.interactive`, `Capability Report.administrator`, `Capability Report.filesystem_features`, and `Capability Report.supported_operations` are covered by T016–T017, T054, T058–T059, and T063–T067.

### Parallel Opportunities

- Setup: T002–T004 can run in parallel after T001 establishes the baseline.
- Foundational: T008, T011–T012, T014–T017, and T020 can proceed in parallel after their type seams are agreed; T021–T022 follow the shared interfaces.
- US1: T023–T024 can run in parallel; T028 is parallel with T029 after T025–T027.
- US2: T031–T032 can run in parallel; T037 is parallel with T038 after implementation.
- US3: T039–T040 can run in parallel; T045 is independent documentation work after behavior is fixed.
- US4: T046 can run in parallel with documentation preparation T050; implementation follows the foundational seam.
- US5: T051–T052 can run in parallel; T055 can run alongside T054.
- US6: T057 and T061 can run in parallel after the report envelope exists; T062 is documentation work.
- US7: T063–T064 can run in parallel; T068 and T069 can proceed after host behavior is implemented.
- US8: T070–T071 can run in parallel; T074 can run independently from T075.
- Polish: T076–T078 can run in parallel; T079–T082 are final gates.

## Parallel Example: Foundational Phase

```text
Task: T008 artifact verification tests in internal/artifact/download_test.go
Task: T012 checkpoint and atomic-write tests in internal/filesystem/*_test.go
Task: T015 conflict state tests in internal/conflict/conflict_test.go
Task: T017 capability detection tests in internal/platform/capability_test.go
Task: T020 CLI report and redaction tests in internal/cli/report_test.go
```

## Parallel Example: User Story 1

```text
Task: T023 setup input contract tests in internal/workflow/init_test.go
Task: T024 unsafe destination tests in internal/workflow/init_test.go
Task: T029 setup/recovery documentation in docs/usage-guide.md
```

## Parallel Example: User Story 7

```text
Task: T063 Windows/WSL capability tests in internal/host/host_test.go
Task: T064 host checkpoint tests in internal/host/host_test.go
Task: T069 host recovery documentation in docs/ssh-agent.md and docs/docker.md
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 baseline and fixture setup.
2. Complete Phase 2 artifact, checkpoint, report, and capability seams.
3. Complete Phase 3 User Story 1.
4. Run the isolated setup tests and `e2e/init.sh` twice.
5. Stop and validate that setup is safe, repeatable, and non-destructive before expanding sync behavior.

### Incremental Delivery

1. Add US2 to make recurring synchronization conflict-safe and recoverable.
2. Add US3 and US4 for daily tool/local-setting changes and deliberate capture.
3. Add US5 and US6 for source variants, validation, status, and diagnostics.
4. Add US7 for Windows/WSL host setup hardening.
5. Add US8 for update, help, preview, and script-facing contract hardening.
6. Complete Polish and all CI/E2E gates before release.

### Parallel Team Strategy

1. One owner completes Phase 1 and coordinates the interfaces in Phase 2.
2. After Phase 2:
   - Developer A: US1 and US2 setup/sync safety.
   - Developer B: US3 and US4 local configuration/tool/capture flows.
   - Developer C: US5 and US6 validation/reporting.
   - Developer D: US7 and US8 host/update hardening.
3. All contributors run the same quickstart and contract checks before integration.

## Independent Test Criteria by User Story

- **US1**: Clean and starter setup complete; repeated setup converges; unrelated destination remains unchanged; partial setup safely resumes.
- **US2**: Clean, remote-changed, local-changed, and divergent sync fixtures produce the documented apply, checkpoint, conflict, and fail-stop outcomes.
- **US3**: Tool and local-setting changes validate atomically, preserve shared/local separation, and leave no partial configuration or lockfile state.
- **US4**: Ordinary capture succeeds; template-variable and unmanaged cases block with next actions; unchanged capture creates no commit.
- **US5**: Source-mode switching changes local/rendered state consistently; every validation matrix cell is reported deterministically; secret recipients remain protected.
- **US6**: Healthy, drifted, invalid, missing-dependency, blocked, and conflict states are equivalent in human and structured reports with stable fields and next actions.
- **US7**: Host plan and setup distinguish permissions and manual pauses, back up configuration before mutation, and converge after a safe rerun.
- **US8**: Help, version, usage errors, dry-run, self-update integrity failures, and non-interactive output satisfy the CLI contract.

## Notes

- Every task uses the required checklist format: checkbox, sequential task ID, optional `[P]`, required story label in story phases, and at least one concrete file path.
- `[P]` marks only tasks that can work on different files or independent fixtures without waiting on incomplete implementation work.
- Data-model constraints are cited by exact `Entity.field` names in implementing tasks and summarized in the coverage section.
- No feature code is changed by task generation; `/speckit.implement` should execute these tasks later.
