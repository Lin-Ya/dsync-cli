# Quickstart: dsync 技术栈改进验证

本指南用于验证规划中的安全、可靠性和跨平台改进。它不替代完整测试套件，也不要求
用户使用特定的编辑器或存储服务。

## 1. 准备

在仓库根目录执行：

```bash
# 使用项目声明的 Go 版本
mise install

# 确认依赖和代码质量工具可用
gofmt -l .
go vet ./...
```

如果本机没有可用的项目 Go 版本，先完成本机工具链配置；不要把 mise shim 报错当成代码
测试结果。本次规划检查中，当前环境因没有配置 Go 1.25 而无法启动 `go test ./...`。

## 2. 快速回归

```bash
go test -race -count=1 -coverpkg=./... -coverprofile=coverage.out ./...
go tool cover -func=coverage.out
bash e2e/provision.sh
bash e2e/init.sh
```

在 Windows 上执行：

```powershell
go test -count=1 -v ./internal/host/ ./install/
```

需要真实 WSL 验证时，在临时发行版中执行：

```bash
bash e2e/wsl-host.sh
```

## 3. 安全管线验证

使用隔离的临时目录和本地 HTTP 测试源验证以下场景：

1. 下载内容摘要不匹配：目标文件保持原版本，临时文件被清理。
2. 响应超过大小限制：操作停止，不执行不完整或超限内容。
3. 下载停滞或超时：返回稳定错误代码，已有安装保持可用。
4. 外部资源需要认证：日志和结构化错误不包含 token、密钥或认证头。
5. 远程脚本内容未通过完整性验证：不得执行脚本。
6. 更新过程中进程被中断：目标文件是旧文件或完整的新文件，不是半写入文件。

## 4. Checkpoint 与恢复验证

在临时 HOME、临时共享仓库和临时主机配置中验证：

1. 普通覆盖操作先创建 checkpoint，再写入目标。
2. checkpoint 创建失败时，目标文件和仓库都不改变。
3. 写入中途失败时，后续步骤停止，并且 checkpoint 可用于恢复。
4. `--dry-run` 不创建、覆盖、删除、提交、推送或安装任何内容。
5. 已有备份不被静默覆盖；备份与目标路径互不冲突。

## 5. 冲突与 CLI 契约验证

构造共享源、基线和本地部署结果存在 divergent content 的 fixture：

```bash
go test ./internal/workflow ./internal/gitrepo ./internal/exec
```

验收以下行为：

- 人类输出明确列出冲突目标和两侧状态。
- 结构化输出包含稳定的 `status=conflict`、冲突列表和下一步动作。
- 未提供 resolution 时不覆盖任一侧。
- 提供显式 resolution 后只应用该策略，并记录结果。
- 失败步骤之后的部署、系统准备和工具安装不会执行。

## 6. 跨平台契约验证

在 Linux、macOS、Windows/WSL 的 CI 或隔离环境中验证：

- 路径分隔符、绝对路径、大小写差异和符号链接的预期行为。
- 文件权限、私有配置权限、可执行位和原有权限保留规则。
- LF/CRLF 输入与输出的处理规则。
- WSL 与普通 Linux 的能力判定不依赖本地化文本。
- Windows 主机设置变更先备份，并在重启/首次启动后可安全重跑。

## 7. 结果门槛

- 单元、契约、集成和 E2E 测试全部通过。
- 总覆盖率不低于 CI 现有的 80% 门槛。
- 所有完整性失败、checkpoint 失败和未解决冲突都有非成功结果。
- 不产生秘密泄露到 stdout、stderr、日志、JSON 或临时文件名的回归。
- 帮助命令在支持环境中保持低于 100ms 的目标；网络和首次安装不计入该目标。
