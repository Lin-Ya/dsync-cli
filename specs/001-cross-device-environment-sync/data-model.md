# Data Model: dsync 技术栈与架构改进

本模型描述需要稳定、可测试的领域结果。它不规定具体实现方式；现有 TOML、Git、chezmoi、mise
和平台命令仍可作为适配器，但不应成为 workflow 调用方必须理解的内部状态模型。

## Device Context

表示一次命令执行所使用的本机环境。

- **Identity**: 稳定的命令执行上下文
- **Fields**:
  - `home_path`: 用户主目录
  - `config_path`: 本机配置目录
  - `platform`: 操作系统、架构、Linux 发行版和 WSL 状态
  - `environment`: 允许命令使用的环境变量集合
  - `capabilities`: 可用外部命令、权限、网络和交互能力
- **Validation**:
  - 路径必须在命令开始时解析并记录；不得在同一次操作中隐式改变根目录。
  - 外部资源能力必须在使用前探测，缺失能力必须产生明确结果。
  - 敏感环境变量不得进入普通诊断、预览或错误输出。

## Shared Configuration Repository

表示跨设备共享的配置源及其版本状态。

- **Identity**: 仓库根目录的规范路径和当前版本状态
- **Fields**:
  - `root_path`
  - `layout`（当前布局或受支持的旧布局）
  - `manifest`
  - `source_path`
  - `branch` / `upstream`
  - `ahead` / `behind` / `dirty`
  - `remote_targets`
- **Validation**:
  - 根目录必须能被识别为受支持的配置仓库。
  - 当前布局必须与允许的命令匹配；不支持的布局必须拒绝而不是猜测。
  - 远端地址、镜像地址和提交目标必须在执行前显式确定。

## Local Configuration

表示仅属于当前设备的配置。

- **Fields**:
  - `geo`
  - `tags`
  - `repo_path`
  - `user_identity`
  - `proxy_settings`
- **Validation**:
  - 未知字段、非法值和损坏文件必须在任何重写之前报告。
  - 本机配置不得自动写入共享仓库。
  - 读写权限必须限制为用户可读写；写入失败不得留下半份文件。

## Deployment Plan

表示一次可能改变文件、工具或系统状态的计划。

- **Fields**:
  - `operation`（setup、sync、capture、save、provision、host setup、update）
  - `preconditions`
  - `read_actions`
  - `write_actions`
  - `external_actions`
  - `preview`
  - `confirmation_required`
  - `checkpoint_id`
  - `ordered_steps`
- **State transitions**:
  - `planned` → `previewed` → `confirmed` → `executing` → `succeeded`
  - `executing` → `blocked`（缺少能力、冲突、需手动操作）
  - `executing` → `failed`（已停止后续步骤）
  - `executing` → `recoverable_failure`（已创建 checkpoint，可恢复）
- **Validation**:
  - 所有覆盖、删除和远程执行动作必须列入计划。
  - 预览不得产生写入、下载安装、提交、推送或主机修改。
  - 失败步骤之后的步骤不得继续执行。

## Checkpoint

表示对即将被覆盖或删除的本地状态所做的可恢复快照。

- **Fields**:
  - `id`
  - `operation`
  - `created_at`
  - `targets`
  - `backup_location`
  - `original_permissions`
  - `restore_status`
  - `retention_or_cleanup_policy`
- **Validation**:
  - checkpoint 必须在第一次危险写入前成功创建。
  - 备份自身不得与被保护数据共用会被覆盖的目标。
  - checkpoint 创建失败时，默认操作必须停止。
  - 清理 checkpoint 必须是明确且可审计的行为。

## Configuration Conflict

表示本地部署结果、共享源和/或仓库历史存在不一致，且工具无法安全替用户选择的一组状态。

- **Fields**:
  - `id`
  - `target_path`
  - `local_snapshot`
  - `shared_snapshot`
  - `base_snapshot`（若可得）
  - `conflict_kind`
  - `allowed_resolution_strategies`
  - `selected_resolution`
- **State transitions**:
  - `detected` → `reported` → `resolved` → `applied`
  - `detected` → `blocked`（没有显式 resolution）
- **Validation**:
  - divergent 内容必须在写入前被报告。
  - 未选择 resolution 时不得静默优先本地或共享状态。
  - 文本输出和结构化输出必须表达同一冲突事实。

## External Artifact

表示下载、安装或执行的外部内容。

- **Fields**:
  - `name`
  - `source`
  - `version_or_revision`
  - `expected_digest_or_attestation`
  - `size_limit`
  - `destination`
  - `execution_mode`
- **Validation**:
  - 下载必须有超时、响应大小上限和失败清理。
  - 可执行内容在使用前必须完成完整性校验。
  - 远程脚本不得在未验证身份/完整性的情况下直接执行。
  - 错误信息、命令展示和诊断不得泄露 token、密钥或凭据。

## Capability Report

表示目标环境能够安全执行哪些步骤。

- **Fields**:
  - `platform`
  - `available_commands`
  - `network_mode`
  - `interactive`
  - `administrator`
  - `filesystem_features`
  - `supported_operations`
- **Validation**:
  - 能力判断必须使用稳定信号（退出码、结构化输出、文件属性），不依赖本地化提示文本。
  - 未支持的组合必须显示为 blocked/manual，而非 pending 后无限重试。
  - 能力报告可被 status、doctor、plan 和 JSON 输出复用。
