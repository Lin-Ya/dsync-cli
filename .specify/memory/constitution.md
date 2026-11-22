# dsync Constitution

## Core Principles

### 1. A CLI is a contract with humans and scripts

**Rationale**: A stable interface lets people and automation rely on the tool without
guessing how commands behave.

**Rule**:
Every command has a stable, versioned interface. Flags are documented.
Exit codes are meaningful (0 success, non-zero failure, distinct codes for
distinct failure classes). Breaking flag changes require a major version bump.

**How To Apply**: Define command behavior, arguments, flags, output, and exit codes
before implementation. Document every supported interface and treat breaking changes
as major-version work.

### 2. Optimize for deletion, not extension

**Rationale**: Small, replaceable commands keep personal tooling understandable and
limit the cost of removing a poor design.

**Rule**:
A subcommand must be small enough that one engineer can delete and rewrite
it in a day. Reject plugin frameworks, speculative abstraction layers, and
"configurable everything" designs until two concrete consumers demand them.

**How To Apply**: Prefer the smallest complete command design. Add an abstraction,
extension point, or configuration option only after two concrete consumers require it.

### 3. Make dependencies explicit

**Rationale**: Explicit dependencies make behavior auditable, reproducible, and
predictable across machines.

**Rule**:
No implicit global state. No magic config file lookups across parent dirs
without the user asking. No import-time side effects. Every external
resource (network, filesystem, env var) the command touches is listed in
`--help`.

**How To Apply**: Declare every external input and resource in command documentation.
Require explicit user intent for non-local configuration discovery and avoid hidden
work during command initialization.

### 4. Fail loudly, exit predictably

**Rationale**: Clear failures prevent users and scripts from mistaking partial or
failed synchronization for success.

**Rule**:
Errors print to stderr, results print to stdout. No colored error banners
when stdout is not a TTY. Never swallow errors into "operation completed"
messages. A non-zero exit code is always paired with a human-readable
stderr message and, where relevant, a machine-readable error code.

**How To Apply**: Test failure output and exit codes as part of every command contract.
Keep errors visible, preserve the distinction between results and diagnostics, and
report partial work explicitly.

### 5. Test the transformation, not the process runner

**Rationale**: Correctness resides in the transformation of configuration and state,
not merely in whether a process started successfully.

**Rule**:
Unit tests cover the pure logic (parsing, transformation, formatting).
Integration tests drive the binary with a fixture filesystem and env.
"It compiles" is not a test. A green CI without a failing test for the
bug you just fixed is not green.

**How To Apply**: Test parsing, transformation, and formatting independently, then
exercise command boundaries with controlled files and environment. For every fixed
bug, retain a test that fails under the old behavior.

### 6. Composability over features

**Rationale**: Composable commands solve more user needs with fewer special cases
and remain useful in scripts and pipelines.

**Rule**:
New behavior should compose with existing Unix tools (pipes, stdin, stdout,
exit codes) before becoming a new flag. If `mytool list | grep foo` works,
do not add `mytool list --filter foo`. Flags that duplicate pipe behavior
require a written justification.

**How To Apply**: Prefer standard input, standard output, and exit-code composition
before adding command-specific filtering or convenience flags. Record a justification
for any flag that duplicates an existing composition mechanism.

### 7. Determinism by default

**Rationale**: Repeatable results make synchronization trustworthy, reviewable, and
safe to automate.

**Rule**:
Same inputs produce same outputs. No timestamps in output unless requested.
No non-deterministic ordering. If randomness is needed, accept a `--seed`
flag.

**How To Apply**: Define stable ordering and output for every operation. Exclude
incidental time and randomness unless explicitly requested, and make required
randomness reproducible through an explicit input.

### 8. Startup is fast, help is instant

**Rationale**: A personal CLI must be cheap to invoke interactively and predictable
when users are learning or checking a command.

**Rule**:
`mytool --help` and `mytool <subcommand> --help` must return in under 100ms.
Lazy-load heavy dependencies. No network calls on startup. No "updating
metadata" banners without an explicit opt-in.

**How To Apply**: Measure both top-level and subcommand help paths. Defer expensive
work until it is needed, prohibit startup network access, and require explicit
opt-in for metadata updates.

### 9. Commands are discoverable; local dev matches CI

**Rationale**: One visible command vocabulary reduces onboarding time and prevents
local checks from diverging from automated checks.

**Rule**:
Every repeatable action (build, test, lint, release) is a single named
command listed in one place. The command a developer runs locally is the
same command CI runs. If a new contributor cannot list every command in
30 seconds, the interface is broken.

**How To Apply**: Maintain one authoritative list of repeatable actions. Use the same
named commands for local and automated validation, and verify discoverability during
contributor onboarding.

### A. Secrets never travel in plaintext

**Rationale**: Personal configuration may contain material whose disclosure causes
irreversible harm. Synchronization must not turn convenience into exposure.

**Rule**:
Sensitive material (keys, tokens, credentials, private configuration) must never be stored or transmitted in plaintext by the tool. Encryption or strong isolation is required, and the means of decryption must not travel with the encrypted data.

**How To Apply**: Classify sensitive material before an operation reads or emits it.
Use encryption or strong isolation for storage and transport, keep decryption means
separate, and make plaintext exposure a failing condition rather than a warning.

### B. Destructive actions are recoverable by default

**Rationale**: A synchronization error must not permanently destroy a user's local
configuration or data.

**Rule**:
Any operation that may overwrite or delete local files must first create a recoverable backup (or equivalent safe checkpoint) unless the user has explicitly opted into a destructive mode. Silent data loss is forbidden.

**How To Apply**: Identify overwrite and delete effects before execution, create and
retain a recoverable checkpoint, and require an explicit, clearly named destructive
opt-in to bypass it. Report checkpoint creation and any recovery limitation.

### C. Conflicts are explicit, never silent

**Rationale**: Divergent local and remote configuration represents a decision for the
user, not an implementation detail for the tool to hide.

**Rule**:
When the same configuration exists in both local and remote/source with divergent content, the tool must surface the conflict clearly and require an explicit resolution strategy. Never silently prefer one side.

**How To Apply**: Detect divergent copies before applying changes, identify both sides
in the diagnostic, and stop until the user selects a documented resolution strategy.
Do not infer preference from ordering, timestamps, or convenience.

### D. Safety over convenience for personal data

**Rationale**: Personal configuration is valuable even when the operation appears
routine, so safe review must be the default interaction.

**Rule**:
Default behavior prefers preview / dry-run / confirmation for operations that change the filesystem. Convenience flags that skip safety checks require clear naming and documentation of the risk.

**How To Apply**: Provide a preview, dry-run, or confirmation before filesystem changes.
Name bypasses to make their risk apparent and document the data-safety consequences
where the bypass is offered.

### E. Cross-platform behavior is intentional

**Rationale**: The same configuration must remain understandable and safe when used
across environments with different filesystem semantics.

**Rule**:
Path handling, permissions, line endings, and symlink behavior must be explicitly designed and tested. Do not rely on implicit platform assumptions.

**How To Apply**: Specify expected behavior for paths, permissions, line endings, and
symbolic links. Test each supported environment and reject behavior that depends on
an undocumented environmental assumption.

## Additional Constraints

The safety principles in this constitution govern personal configuration data and
filesystem-changing operations. When principles conflict, apply this priority order:

1. Secrets safety and prevention of data loss (Principles A–D).
2. CLI contract, explicit dependencies, fail-loudly behavior, and determinism
   (Principles 1, 3, 4, and 7).
3. Composability, startup speed, and discoverability (Principles 6, 8, and 9).
4. Simplicity and ease of personal use (Principle 2 and other convenience concerns).

Principle E is an independent cross-platform integrity constraint. When a conflict
with a base principle could affect secrets, recovery, conflict handling, or data
integrity, Principle E is applied with the higher-priority safety principles.

These priorities do not authorize weakening a higher-priority safety rule for
convenience. Any exception must be explicit, reviewable, and documented with its
risk and recovery behavior.

## Development Workflow, Review Process, Quality Gates

Every change must be reviewed against all applicable principles before acceptance.
Reviews must verify command contracts, explicit dependencies, failure behavior,
determinism, test coverage, secret handling, recoverability, conflict reporting,
safety prompts, and cross-platform behavior.

A change that handles sensitive material, overwrites or deletes local files, resolves
configuration conflicts, or changes platform-dependent behavior must include tests
for the relevant safety and integrity conditions. A change that cannot meet a
principle must document the conflict, the reason, the risk, and the approved
resolution before implementation.

## Governance

This constitution is the governing standard for the project and supersedes practices
that conflict with it. Amendments require a written rationale, an updated Sync Impact
Report, a version decision, and review of affected commands, tests, documentation,
and user data-safety implications. Amendments that add or materially expand a
principle increment the MINOR version; amendments that remove or redefine a principle
in a backward-incompatible way increment the MAJOR version; clarifications and other
non-semantic wording fixes increment the PATCH version.

Compliance is reviewed for every feature specification, implementation plan, code
review, and release. Reviewers must verify the applicable principles and record any
approved exception. The constitution and its version metadata must be updated in the
same change as an amendment; dependent templates and commands consume this document
at runtime and are not changed by a constitution-only amendment.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date is unknown | **Last Amended**: 2026-11-22
