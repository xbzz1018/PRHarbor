# 用 PRHarbor 辅助已有 Coding Agent

PRHarbor 负责把项目、任务目标、未完成事项、决定与验证证据连接起来。日常编码继续使用自己的 Codex、Claude Code 或 Copilot；完成一段工作后留下检查点，换客户端时重新读取当前任务。

## 关联已有项目

先按项目自己的方式 clone，再在 PRHarbor 的用户配置添加对应仓库的 maintainer 策略。`project link` 只建立本地关联，不 clone、不改动目标代码。相同 remote 的多个 worktree 属于同一个项目，但各有独立的工作区绑定。

```sh
prharbor repo add owner/project --mode maintainer
prharbor project link /absolute/path/project
prharbor project inspect /absolute/path/project
prharbor project list
```

开发任务必须来自已审阅的开放 Issue，并在 feature branch 上开始。`task start` 会重新检查 Issue、贡献策略及本地 origin 基线；需要在开始前按项目方式 fetch。

```sh
prharbor task start /absolute/path/project --issue 123 --reviewed-by YOUR_GITHUB_LOGIN
prharbor task current /absolute/path/project
prharbor task inspect RUN_ID --live
prharbor task context RUN_ID --budget 24000 --scope-path src/module.py
```

上下文中的 contract 保留完整源要求，或使用显式审阅的精简契约；超出预算的强制要求会报错。未完成事项和当前决定来自台账。可选描述、经验和偏好被裁减时，coverage 给出遗漏及取回线索。Agent 所称“已完成”和“测试通过”始终是待核验声明。

## 文件与 MCP 接入

Codex 用户也可用 `plugin plan/export` 导出绑定工作区的本机插件及四类用户 skills，
参见[本机插件指南](agent-plugin.zh-CN.md)。导出与客户端安装、真实任务验证分别记录。

`integration plan` 先生成可审阅 diff 和摘要，`apply` 必须使用该摘要。接入保留原有 AGENTS.md、CLAUDE.md 与 Copilot 指令；撤销只移除自己管理的片段。普通文件不会保存机器路径或认证信息。

MCP 是可选依赖：在运行 PRHarbor 的 Python 环境安装 `prharbor[mcp]`。`mcp config PATH --client codex|claude-code|copilot-vscode` 输出本机配置预览，不自动写客户端配置。服务每次只绑定一个具体工作区，提供 project、context、evidence、understanding、checkpoint、verification 六类工具。MCP 服务启动后持有当时的用户配置；修改策略或验证 profile 后应重启服务。

Codex 可以通过用户 `config.toml` 配置 STDIO MCP；Claude Code 可使用临时配置文件及 `--mcp-config`；VS Code 使用用户 MCP 设置。命令路径和本地配置保存在用户目录。[Codex MCP 配置](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)、[Claude Code MCP](https://code.claude.com/docs/en/mcp)。

如果客户端没有 MCP，使用 `task current` 的 CLI 输出和受管理指令文件继续工作；切换前保存 checkpoint。不要将旧会话文字当成当前验证结果。旧包晚导入不会覆盖较新的本地外部任务检查点。

## 验证、知识与多项目视图

在用户拥有的配置中设置 `[[verification_profiles]]`，列出 repository、name、commands 和 bootstrap_commands。Agent 只能选择已有 profile；不能通过仓库文件临时指定任意验证命令。验证在隔离副本和加固容器中执行；开发目录有未提交代码也可验证，但结果只对应当时 revision、代码快照、基线和策略。编辑代码后，旧结果作为历史保留，并明确不再适用于当前快照。

通过验证的开发任务仍需整理为干净提交，再走 adopt、精确本地审阅和独立 submit。MCP 不提供发布与合并工具。

可复用经验先 propose 为 candidate，再由维护者 promote；记录适用路径、来源和审阅理由。即使有测试证据，也不把任意经验断言当成已被测试证明。只有调用 context 时显式指定路径，才选取适用经验；代码或证据变化时过期条目不进入建议。

```sh
prharbor overview show --format text
prharbor overview refresh --format text
```

show 默认仅查看本地事实。refresh 显式拉取 GitHub，缓存有时间与错误状态；一个项目刷新失败不妨碍查看其他项目。未处理反馈、未知验证与新增阻塞持续可见。

## 评测与适用范围

现有 `benchmark run` 增加七个固定 golden 场景：长正文末尾要求、超预算反馈、决定替代、旧包晚导入、dirty 快照、过期证据和中断重试。预期事实位于 `handoff-gold-v1.json`，报告标明这是离线控制面评测。注入的 verifier 仅测试证据失效语义，不是实际测试通过的证明。

在加固验证容器内运行 benchmark，输出 JSON 可沿用 #90 的独立 CI 归档流程。本变更不修改 workflow，不启动模型、联网或发布。报告 schema 继续为 v1，benchmark_version 为 0.2.0，原有场景 ID 保持兼容。

真实客户端试点单独记录版本、同一任务 ID、读取事实、检查点与实际验证。人工接续分钟、重复解释和返工若没有人工观测，标为未知。一次任务不能支持百分比效率提升结论。

## 客户端能力与验收

| 入口 | 提供的能力 | 验收方式 |
| --- | --- | --- |
| 项目与任务 CLI | 项目关联、来源读取、检查点与状态查询 | 运行 CLI 与任务生命周期测试 |
| AGENTS / CLAUDE / Copilot 文件 | 管理上下文片段、冲突处理与撤销 | 检查目标客户端实际加载行为 |
| MCP | 工作区范围内的项目、理解、上下文、证据、检查点、验证和操作工具 | 运行桥接契约测试并检查实际客户端连接 |
| Codex CLI/SDK Harness | 独立工作区内的编码与规范化结果 | 运行适配器契约测试，再按当前账号配置做实际验收 |
| Claude / Copilot | 接入文件与 MCP 配置预览 | 具体客户端版本和服务状态需逐次确认 |

单元测试、真实模型会话和隔离代码验证分别报告。客户端版本、配额和配置会影响实际连接，
任何未运行的路径都标为“未验证”。跨客户端恢复按[任务接续验收流程](handoff-walkthrough.zh-CN.md)执行。

## 全仓理解与新人上手

先用 `understand scan` 建立本地索引，再由 `understand guide/query/evidence` 或 MCP 的
`understanding` 工具读取全貌、任务相关实现、静态使用方与测试线索。项目阅读可以先于任务关联；
上下文按来源分段读取，改动后的旧导览会失效。参见[项目理解与上手指南](project-understanding.zh-CN.md)。
