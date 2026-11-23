# Implementation Plan: Cross-Device Development Environment Sync

**Branch**: `spec` | **Date**: 2026-11-22 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-cross-device-environment-sync/spec.md`

## Summary

本计划不是更换 dsync 的核心技术栈，而是对现有 Go 单二进制 CLI 做安全性、可恢复性、跨平台
一致性和可观测性加固。保留当前的命令行、配置、Git、配置部署和工具管理适配器，优先加深
内部 seam：统一外部资源下载与完整性验证、统一文件 checkpoint 与原子写入、把冲突和能力
结果建模为稳定的 CLI 报告，并补齐 Linux/macOS/Windows/WSL 的契约测试。

优先级顺序遵循宪法：秘密安全和防止数据丢失 > CLI 契约/显式依赖/失败可见/确定性 > 可组合性/
启动速度/可发现性 > 简单和个人使用便利性。

## Technical Context

**Language/Version**: Go 1.25；POSIX shell 与 PowerShell 仅用于安装、CI 和平台适配脚本

**Primary Dependencies**: 标准库；Cobra 负责 CLI；pelletier/go-toml/v2 负责 TOML；外部适配器
包括 Git、chezmoi、mise、系统包管理器、WSL/PowerShell/winget 和 Docker Desktop

**Storage**: 用户文件系统、本机 TOML 配置、共享配置仓库、工具锁定文件、平台配置文件和
临时 checkpoint/下载文件；无中心数据库

**Testing**: Go 标准测试库、race detector、gofmt、go vet、shellcheck；Recording Runner
单元/编排测试；真实 Git/chezmoi 契约测试；Linux/macOS/Windows CI；Ubuntu 容器 E2E；可选真实
WSL E2E

**Target Platform**: Linux、macOS、Windows 主机及其 WSL Linux 环境；单一静态 CLI 可交叉编译
到当前发布矩阵

**Project Type**: 跨平台命令行工具

**Performance Goals**: 顶层和子命令帮助在支持环境中低于 100ms；同步和安装不设固定总时长，
但网络连接、响应头和下载停滞必须有明确超时；不得在启动时访问网络

**Constraints**: 单二进制、技术栈技术无关的用户契约、外部命令可用性差异、网络代理、交互式
确认、权限差异、文件权限/行尾/符号链接差异；敏感数据不得明文传输或存储；危险写入默认
可恢复；当前 CI 总覆盖率门槛为 80%

**Scale/Scope**: 个人用户、少量跨设备配置仓库、数百个配置文件和有限的工具清单；本阶段
关注现有功能和安全/可靠性缺口，不引入多用户服务、中心化同步服务或新的 GUI

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Research Gate

- **Secrets safety**: PASS。研究优先处理远程下载、认证信息、加密配置和日志泄露；不引入
  明文秘密存储或传输。
- **Recoverability**: PASS。设计统一 checkpoint、临时文件和原子替换；checkpoint 失败时停止。
- **Explicit conflicts**: PASS。设计 `conflict` 结果和显式 resolution；不静默偏向任一侧。
- **Safety over convenience**: PASS。保留 dry-run/confirmation 方向，并将危险操作设为可审计。
- **Cross-platform intent**: PASS。设计能力矩阵和 Linux/macOS/Windows/WSL 契约测试。
- **CLI contract and fail-loudly**: PASS。保留稳定 0/1/2 兼容基线，以结构化错误代码补充状态。
- **Determinism**: PASS。稳定字段、空数组、排序和无隐藏网络启动行为纳入设计。
- **Simplicity**: PASS。保留 Go + 现有 adapter，拒绝无需求的框架替换和服务化。

**Gate result**: PASS。研究可以开始。

## Research Summary

研究结论已写入 [research.md](./research.md)，主要决策如下：

1. 保留 Go、Cobra、TOML 和现有单二进制发布形态。
2. 保留 Git/chezmoi/mise 等成熟外部工具，但统一它们与 HTTP/文件操作的安全 seam。
3. 将未经校验的 shell 下载、缺少大小上限的下载、直接文件覆盖和隐式冲突处理列为优先风险。
4. 用 checkpoint、冲突结果、能力报告和稳定结构化错误增强现有接口，而不是复制新的 workflow 层。
5. 先做安全与数据完整性，再做启动速度、缓存和更广泛的依赖升级。

## Phase 1 Design

### Data Model

见 [data-model.md](./data-model.md)。核心实体为 Device Context、Shared Configuration Repository、
Local Configuration、Deployment Plan、Checkpoint、Configuration Conflict、External Artifact
和 Capability Report。

关键状态约束：

- Deployment Plan 的危险写入必须经过 checkpoint；失败后停止后续步骤。
- Configuration Conflict 在没有显式 resolution 时进入 blocked，不得自动 apply。
- External Artifact 必须有来源、版本、摘要/证明、大小限制和目标；完整性失败不得执行。
- Capability Report 复用于 status、doctor、plan 和结构化输出，减少平台判断分散。

### Contracts

CLI 及结构化报告契约见 [contracts/cli.md](./contracts/cli.md)。它定义：

- stdout/stderr 分离、dry-run、checkpoint、冲突和失败后停止规则。
- 现有 exit 0/1/2 兼容基线与结构化 `status`、`code`、`step`、`retryable` 字段。
- init、sync、capture、save、provision/host setup、verify/status/doctor、self-update 的可观察行为。

### Quickstart

验证指南见 [quickstart.md](./quickstart.md)，覆盖：

- 现有单元/契约/E2E/跨平台回归。
- 下载与更新完整性、超时、大小限制和秘密脱敏。
- checkpoint/恢复、dry-run、冲突 resolution 和失败停止。
- Linux/macOS/Windows/WSL 的文件语义和主机设置备份。

## Implementation Shape

### Existing seams to preserve

- `internal/cli`: 参数解析、输出格式、退出码映射。
- `internal/workflow`: 用户操作编排；不直接扩散新的外部资源逻辑。
- `internal/exec`: 外部命令 adapter seam，保留 Real、DryRun、Recording 三种适配器。
- `internal/config`: 本机与共享 manifest 解析、校验、来源优先级。
- `internal/platform`: 平台/WSL/发行版能力探测。
- `internal/{gitrepo,chezmoi,mise}`: 外部工具适配器。
- `internal/deps` 与 `internal/release`: 下载、摘要校验、原子安装；扩展为所有受支持外部资产
  的统一安全管线。
- `internal/provision` 与 `internal/host`: 平台步骤实现；通过统一文件/checkpoint seam 执行危险
  变更。

### Planned design changes

1. 引入内部 download/artifact seam：统一请求超时、响应大小、临时文件、摘要/证明校验、解包
   限制、失败清理和安全日志；禁止未校验远程脚本直接执行。
2. 引入内部 filesystem/checkpoint seam：集中权限、临时写、原子替换、备份、恢复元数据、dry-run
   和失败回滚；迁移 `writeFile`、配置生成、capture、lockfile、主机配置等调用点。
3. 引入 conflict/report seam：将本地漂移、共享变更、模板不可 capture 和仓库合并状态映射为
   稳定冲突对象；人类输出和 JSON 输出共享同一结果。
4. 引入 capability matrix：明确各平台对步骤、权限、行尾、权限位、符号链接和路径规则的支持；
   将手写的隐含平台分支收敛到能力判断。
5. 扩展 CLI contract tests 和 E2E：验证失败步骤停止、checkpoint 先行、空数组、秘密脱敏、
   结构化错误和跨平台文件语义。

## Project Structure

### Documentation (this feature)

```text
specs/001-cross-device-environment-sync/
├── plan.md
├── research.md
├── data-model.md
├── contracts/
│   └── cli.md
├── quickstart.md
└── tasks.md              # /speckit.tasks 生成
```

### Source Code (repository root)

```text
cmd/dsync/main.go
internal/
├── cli/                  # CLI interface, output and exit mapping
├── config/               # local.toml and shared manifest parsing/validation
├── exec/                 # external command seam: real/dry-run/recording adapters
├── deps/                 # fixed dependencies and unified artifact verification
├── release/              # release metadata and verified update assets
├── filesystem/           # planned checkpoint, atomic write, restore seam (new)
├── conflict/             # conflict/result model and resolution reporting (new)
├── platform/             # capability detection and platform contract
├── gitrepo/              # Git adapter
├── chezmoi/              # configuration deployment adapter
├── mise/                 # tool manager adapter
├── mirrors/              # source/mirror registry
├── provision/            # Unix/system prerequisite steps
├── host/                 # Windows/WSL host steps
├── starter/              # starter repository content
└── workflow/             # orchestration using the seams above
install/
e2e/
docs/
```

**Structure Decision**: This remains a single Go project and single binary. New `filesystem` and
`conflict` modules are justified only as deep modules with small interfaces used by multiple workflows;
they are not general-purpose framework layers. Existing adapters remain the only seams for external
commands and platform operations. Tests stay next to package implementations, with contract tests in
`internal/workflow` and E2E scripts under `e2e/`.

## Post-Design Constitution Check

- **Secrets and data loss**: PASS。The design makes integrity verification and checkpoint creation
  reusable and mandatory for relevant operations.
- **CLI contract**: PASS。The design keeps stable command names and current exit compatibility while
  adding structured status/error fields.
- **Explicit dependencies**: PASS。The artifact and capability models require resource declarations
  and preflight checks.
- **Fail loudly and deterministically**: PASS。Failed steps stop execution; stable error codes and empty
  arrays are part of the contract.
- **Composability and speed**: PASS。No new hidden startup network work; reports remain pipe-friendly.
- **Simplicity**: PASS with a bounded extension. Two new internal seams are introduced because several
  existing workflows independently perform file writes, downloads, conflict handling, and platform checks.
  No plugin framework, service, database, or second binary is introduced.

**Final Gate Result**: PASS

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|---|---|---|
| New `filesystem` checkpoint module | Multiple workflows write or replace personal files and host settings with different safety behavior | Per-workflow backups would duplicate policy and leave gaps; direct writes violate the constitution |
| New `conflict` result module | Git/chezmoi/template capture cases need one machine-readable resolution model | Text-only errors cannot support scripts, JSON output, or explicit resolution consistently |
| Unified artifact download adapter | Dependencies, releases, and provision assets currently have different integrity behavior | Keeping shell downloads would preserve unverified remote execution and inconsistent timeouts |
