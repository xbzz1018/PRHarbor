# PRHarbor

[English](README.md) · **简体中文**

**从 Issue 到 PR，集中管理任务、代码验证与评审进展。**

PRHarbor 是面向个人维护者和小团队的本地协作工作台。它连接 GitHub、编码 Agent 与隔离验证环境，
把需求、实现进度、验证证据和评审反馈保存在持续可查的任务记录中。

## 核心能力

| 环节 | 能力 |
| --- | --- |
| 任务入口 | 发现候选 Issue，审阅提案并记录任务要求 |
| 代码理解 | 扫描本地仓库，按符号、路径与关键词查询实现和测试来源 |
| 实现与验证 | 接入编码 Agent，在隔离环境执行允许的验证命令 |
| PR 跟进 | 汇总 CI 与评审事件，准备后续修复，检查发布与合并条件 |
| 多项目管理 | 关联已有 clone/worktree，查看任务、依赖、阻塞和工作量 |
| 会话接续 | 保存决定、未完成事项和检查点，在新会话恢复上下文 |

CLI、FastAPI 接口、React 工作台、MCP 与可导出的 Codex 插件共用应用服务和本地状态。
可选 A2A 接口用于项目理解报告。公开写入采用独立确认步骤，默认关闭。

## 快速开始

需要 **Python 3.12+、uv、Git、Node 22.12+ 和 npm**。在源码目录执行：

```bash
uv sync --locked --python 3.12
uv run prharbor --help
uv run prharbor version
uv run prharbor understand scan /absolute/path/to/project
uv run prharbor understand guide /absolute/path/to/project
uv run prharbor web --port 8787
```

代码导览可以先在本地体验。完整的 Issue/PR 流程还需要配置 GitHub 身份、编码 Agent、Docker
与仓库验证策略，具体步骤见[操作指南](docs/operator-guide.zh-CN.md)。

## Agent 接入与配置

```bash
uv sync --locked --extra mcp
uv run prharbor mcp --help
uv run prharbor plugin --help
```

- Python 包、发行包与命令：`prharbor`。
- 项目配置：`.prharbor.toml`；配置示例：[prharbor.example.toml](prharbor.example.toml)。
- 环境变量：`PRHARBOR_*`；每项公开写入继续使用各自的显式开关。
- 本地工作台：React + TypeScript；后端：Python + FastAPI；任务状态：SQLite。

PRHarbor 使用独立的配置、状态目录和 `urn:prharbor:schema:*` 协议命名空间。
已有配置、数据库、插件导出和交接包应逐项检查后再使用，不自动接管其他工具的运行数据。

## 开发与验证

```bash
uv run python -m unittest discover -s tests -v
uvx ruff check .
uvx ruff format --check .
uv build
uv run python scripts/check_release.py --root . --dist-dir dist
```

前端在 `frontend/` 下运行 `npm ci --ignore-scripts`、`npm run check` 和 `npm run build`。
Linux 环境用于完整验证；部分文件隔离与进程测试依赖 POSIX 接口。发行 wheel 包含前端静态资源，
运行时无需 Node。

## 文档

- [源码目录](docs/source-layout.zh-CN.md)与[架构](docs/architecture.md)
- [本地工作台](docs/local-workbench.zh-CN.md)与[独立安装](docs/local-installation.zh-CN.md)
- [插件接入](docs/agent-plugin.zh-CN.md)与[Agent 接入](docs/coding-agent-assistance.zh-CN.md)
- [协议与兼容性](docs/protocol-map.zh-CN.md)与[任务接续验收](docs/handoff-walkthrough.zh-CN.md)
- [安全问题报告](SECURITY.md)
