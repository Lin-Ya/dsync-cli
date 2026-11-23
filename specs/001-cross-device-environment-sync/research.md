# Research: dsync 技术栈与架构改进

## 调查范围

本次评估基于 `README.md`、`docs/usage-guide.md`、`docs/testing-guide.md`、源码、单元/契约测试、
CI 工作流和 E2E 脚本。当前技术栈为：单一静态 Go CLI；Cobra 负责命令解析；TOML 负责本机与共享
配置；Git、chezmoi、mise 以及系统工具负责仓库、配置部署、工具安装和系统准备；Windows 主机
通过 WSL、PowerShell、winget 和 Docker Desktop 集成；CI 使用 Linux/macOS/Windows 矩阵与容器
E2E。

## Decision: 保留 Go + 单二进制 CLI，优先加深现有模块而不是更换框架

**Rationale**: Go 的交叉编译、单文件发布、标准库 HTTP/文件/进程能力与当前跨平台目标匹配。
Cobra 和 TOML 的接口已经稳定，替换它们不会直接解决当前主要风险。当前 `workflow.Env`、
`exec.Runner`、`fs.FS` 和平台包提供了可测试的 seam；应继续通过这些接口集中复杂性。

**Alternatives considered:**

- 改用脚本集合：会削弱退出码、错误处理、跨平台和原子更新能力。
- 改用更重的应用框架：会增加启动与发布复杂度，不改善外部工具和文件安全问题。
- 立即拆成多个二进制：当前用户界面和发布模型不需要，且会增加版本与安装负担。

## Decision: 把外部命令调用保持在单一 adapter seam，并补充结构化能力

**Rationale**: `internal/exec.Runner` 已经是很好的深模块 seam，真实执行与录制测试通过同一接口。
但 `internal/provision` 仍直接编排 `curl`、`unzip`、`sed`、`rm`、`mkdir` 等命令，导致完整性、
超时、日志和文件变更语义分散。下一阶段应保留对 Git/chezmoi/mise/平台工具的外部调用，
同时把下载、解包、原子文件变更、备份和恢复集中到少数内部 adapter。

**Alternatives considered:**

- 全部重写外部工具：超出范围且会重复成熟工具能力。
- 每个 workflow 各自实现安全下载和文件写入：接口浅、重复多，无法形成一致门禁。
- 只增强 `exec.Runner`：不能覆盖 HTTP 下载和直接 `os.WriteFile` 的安全语义。

## Decision: 统一下载/更新为“校验、限长、临时文件、原子替换”的安全管线

**Finding**: `internal/deps` 对 mise/chezmoi 与 Release 资产已有 SHA-256、临时文件和原子写入，
但 `internal/provision/steps.go` 中的 `curl` 下载（npiperelay、oh-my-zsh、Homebrew）没有统一的
完整性校验；其中还存在下载后通过 shell 执行远程脚本的路径。`deps.Fetch` 和 tar 成员读取也没有
明确的响应大小上限。

**Rationale**: 这是对宪法 A（秘密安全）、D（安全优先）和 CLI 失败契约的直接改进。不能仅要求
用户信任远端 URL；每个可执行外部资产都必须有可验证身份，或者明确降级为用户手动安装。

**Alternatives considered:**

- 继续使用固定 URL 加 TLS：不能检测被替换的内容。
- 只记录警告：与 fail-loudly 和完整性要求冲突。
- 为每个组件继续维护独立 shell 下载逻辑：重复且容易遗漏校验。

## Decision: 文件变更采用统一 checkpoint adapter，默认备份并支持恢复

**Finding**: `internal/workflow/env.go` 的 `writeFile`、`copyFile` 和 `internal/workflow/chezmoiconfig.go`
生成配置时直接写文件；`SaveLocal`、模板 capture、工具 lockfile 回写也依赖这些路径。部分 Windows
Docker 配置和 WSL 迁移已有备份，但覆盖范围不一致，且没有统一恢复记录。

**Rationale**: 宪法 B 要求可能覆盖/删除本地文件的操作默认可恢复，宪法 D 要求预览/确认优先。
一个集中 adapter 可以统一临时文件、权限、备份命名、恢复元数据、失败清理和 dry-run 语义，
避免每个 workflow 自己判断是否安全。

**Alternatives considered:**

- 仅在高风险命令增加备份：容易漏掉配置生成、capture 和 lockfile 等路径。
- 让用户自行备份：不能满足工具默认安全与可验证性。
- 只使用临时文件而不保留备份：可防止半写入，但不能恢复已完成的覆盖。

## Decision: 把冲突提升为显式领域结果，而不依赖底层工具交互提示

**Finding**: `sync` 通过 `git pull --rebase --autostash` 和交互式 `chezmoi apply` 处理变化；
`capture` 对模板变量会拒绝。但冲突没有统一的结构化模型、resolution strategy 或稳定退出分类，
脚本无法可靠区分“需要用户决策”和“一般执行失败”。

**Rationale**: 宪法 C 要求 divergent local/remote 内容必须显式暴露并要求决策。将冲突建模为结果，
可同时服务人类输出、JSON 输出、预览模式和后续恢复。

**Alternatives considered:**

- 完全交给 chezmoi/git：无法提供统一 CLI 契约和 JSON 结果。
- 自动选择本地或远端：直接违反冲突原则。
- 只增加文本提示：机器调用仍无法可靠判断状态。

## Decision: 采用能力探测矩阵，明确平台支持边界

**Finding**: `platform` 已注入 `fs.FS` 并区分 WSL；host 包通过稳定退出码和 PowerShell 枚举值
避免本地化文本。另一方面，provision 仍通过 POSIX 命令和路径直接操作，跨平台支持主要靠步骤
`Applicable` 分流；行尾、权限、符号链接、大小写路径和文件替换语义没有统一的契约测试矩阵。

**Rationale**: 宪法 E 要求路径、权限、行尾和符号链接行为有意设计并测试。能力矩阵比散落的
`runtime.GOOS` 分支更容易审查，也能明确哪些步骤在 Windows 主机、WSL、Linux 和 macOS 中执行。

**Alternatives considered:**

- 继续依赖运行时分支：短期代码少，但隐含假设会继续扩散。
- 只增加更多平台 CI：没有明确行为契约时，测试不能说明应该是什么。
- 强行统一所有平台行为：会掩盖各平台文件系统和权限的真实差异。

## Decision: 保留现有测试分层，增加安全管线和跨平台契约测试

**Rationale**: 当前已有 parser/unit、Recording Runner 编排测试、真实 git/chezmoi 契约测试、
Windows host/install 测试、容器 E2E 和真实 WSL E2E，分层方向正确。改进重点应是补充缺口，而
不是把全部测试改成端到端：下载校验、checkpoint、冲突状态和平台文件语义应在较快的内部契约
测试中覆盖；容器/WSL 继续验证真实集成。

**Alternatives considered:**

- 只依赖 E2E：慢、网络敏感，难以精确定位安全回归。
- 只依赖 fake Runner：会漏掉真实 git/chezmoi/权限/行尾行为。
- 引入新的测试框架：当前标准测试库已足够，增加框架不是主要收益点。

## Decision: 先修复高风险一致性，再考虑性能和体验优化

优先级为：

1. 下载/远程脚本完整性与秘密暴露风险。
2. 文件覆盖、删除、恢复和冲突结果的一致性。
3. 跨平台行为契约和 CI 覆盖。
4. 外部命令 observability、错误分类、帮助启动性能与缓存。
5. 依赖升级和更大范围的架构重构。

这样符合项目宪法中“秘密安全和防止数据丢失”高于 CLI 便利性与启动速度的优先级。
