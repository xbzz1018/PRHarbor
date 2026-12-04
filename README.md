# PRHarbor

**English** · [简体中文](README.zh-CN.md)

**Manage the path from an Issue to a reviewed, verified pull request.**

PRHarbor is a local workbench for individual maintainers and small teams. It connects GitHub,
coding agents and isolated verification, keeping requirements, progress, decisions, test evidence
and review feedback in persistent task records.

## Capabilities

| Stage | Support |
| --- | --- |
| Intake | Discover candidate Issues, review proposals and preserve task requirements |
| Understanding | Scan local code and retrieve implementation and test references |
| Implementation | Connect a coding agent and verify changes with allowed commands in isolation |
| PR follow-up | Inspect CI and review events, prepare fixes and evaluate publication and merge gates |
| Multiple projects | Link existing clones/worktrees and inspect tasks, dependencies and blockers |
| Handoff | Save decisions, remaining work and checkpoints across sessions |

The CLI, FastAPI service, React workbench, MCP server and exported Codex plugin share application
services and local state. An optional A2A endpoint serves project-understanding reports.
Public writes require separate, explicit confirmation steps and are disabled by default.

## Quick start

Install **Python 3.12+, uv, Git, Node 22.12+ and npm**. From the source directory:

```bash
uv sync --locked --python 3.12
uv run prharbor --help
uv run prharbor version
uv run prharbor understand scan /absolute/path/to/project
uv run prharbor understand guide /absolute/path/to/project
uv run prharbor web --port 8787
```

Local code guides can be tried first. The complete Issue-to-PR workflow also needs a GitHub
identity, a coding agent, Docker and repository verification policy. See the
[operator guide](docs/operator-guide.zh-CN.md).

## Integrations and configuration

```bash
uv sync --locked --extra mcp
uv run prharbor mcp --help
uv run prharbor plugin --help
```

- Python distribution, import package and command: `prharbor`.
- Project configuration: `.prharbor.toml`; see [the example](prharbor.example.toml).
- Environment variables: `PRHARBOR_*`, with separate gates for each public write operation.
- Stack: Python, FastAPI and SQLite with a React/TypeScript frontend.

PRHarbor uses dedicated configuration/state directories and the `urn:prharbor:schema:*`
namespace. Review existing configuration, databases, plugin exports and handoff bundles before
using them; other tools' runtime data is not adopted automatically.

## Development

```bash
uv run python -m unittest discover -s tests -v
uvx ruff check .
uvx ruff format --check .
uv build
uv run python scripts/check_release.py --root . --dist-dir dist
```

In `frontend/`, run `npm ci --ignore-scripts`, `npm run check` and `npm run build`.
Use Linux for full verification: some isolation and process tests require POSIX interfaces.
Release wheels include frontend assets and do not require Node at runtime.

## Documentation

- [Source layout](docs/source-layout.zh-CN.md) and [architecture](docs/architecture.md)
- [Workbench](docs/local-workbench.zh-CN.md) and [installation](docs/local-installation.zh-CN.md)
- [Plugin](docs/agent-plugin.zh-CN.md), [agent integration](docs/coding-agent-assistance.zh-CN.md) and [A2A](docs/a2a.zh-CN.md)
- [Protocols](docs/protocol-map.zh-CN.md) and [handoff checklist](docs/handoff-walkthrough.zh-CN.md)
- [Security reporting](SECURITY.md)
