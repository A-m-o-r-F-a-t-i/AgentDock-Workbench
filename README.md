<div align="center">

English | [简体中文](./README.zh-CN.md)

<img src="./docs/assets/agentdock-logo.png" alt="AgentDock Workbench logo" width="128" />

# AgentDock Workbench

**A task, execution, and permission workbench for AI agents operating real devices.**

AgentDock Workbench connects ChatGPT, Claude, Codex, and other MCP clients to local computers, remote servers, and mobile nodes. It combines the AgentDock runtime with a conversation-centered control plane for tasks, tool calls, approvals, permissions, mid-task instructions, plugins, and multi-device operations.

[Download releases](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/releases) · [Latest stable release](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/releases/latest) · [Report an issue](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/issues)

[![CI](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/actions/workflows/ci.yml/badge.svg)](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/actions/workflows/ci.yml)
[![GitHub Release](https://img.shields.io/github/v/release/A-m-o-r-F-a-t-i/AgentDock-Workbench?display_name=tag&logo=github)](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/releases)
[![License](https://img.shields.io/github/license/A-m-o-r-F-a-t-i/AgentDock-Workbench)](./LICENSE)

</div>

> **[ACTOVO v0.0.1 prerelease](https://github.com/A-m-o-r-F-a-t-i/actovo/releases/tag/v0.0.1)** is available from the [independent ACTOVO repository](https://github.com/A-m-o-r-F-a-t-i/actovo). ACTOVO installs alongside AgentDock Workbench. Windows, macOS, and Linux can import selected data. Android starts with a fresh setup. [Migration instructions](https://github.com/A-m-o-r-F-a-t-i/actovo/blob/main/README.md#import-selected-data) · [AgentDock Workbench 1.x releases](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/releases)

<p align="center">
  <img
    src="./docs/assets/agentdock-multi-device.png"
    alt="AgentDock Workbench managing multiple devices from one AI conversation"
    width="100%"
  />
</p>

## Project purpose

AgentDock Workbench is an independently maintained extension of [AgentDock](https://github.com/uvwt/agentdock). The runtime exposes files, commands, Git, Skills, dynamic MCP servers, browser automation, and other host capabilities through MCP. The Workbench adds the management layer needed to operate those capabilities as a durable product rather than a collection of isolated tool calls.

The project does not provide a chat interface or perform model inference. Your AI client supplies the model and conversation; AgentDock Workbench runs authorized operations in the connected environment and records what happened.

## Workbench capabilities

| Area | What the Workbench provides |
| --- | --- |
| Conversation-first navigation | Organizes active and historical conversations by workspace, with search, pinning, archiving, recovery, and explicit selection state. |
| Recoverable tasks | Persists goals, steps, threads, checkpoints, blockers, and final review so long-running work can continue after interruption. |
| Execution activity center | Tracks root calls and child calls, parameters, output, duration, files changed, errors, approvals, and terminal state without treating background probes as user work. |
| Mid-task insertion and stop | Sends new user instructions into an active conversation, records delivery and acknowledgement state, and supports stopping a conversation or a specific call. |
| Layered permissions | Separates the permission profile, approval policy, and approval reviewer; global and workspace settings remain visible and auditable. |
| Skills, plugins, and MCP | Discovers, installs, enables, disables, and inspects Skills, self-contained plugins, and dynamic MCP servers through one management surface. |
| Multi-device operation | Connects local machines, servers, containers, and mobile nodes while preserving the target workspace and execution identity. |
| Installation and recovery | Uses explicit installation, update, rollback, retention, and health states instead of reporting an operation complete before it is verified. |

## Architecture

```text
 ChatGPT / Claude / Codex / other MCP client
                       │
              MCP + Bearer/OAuth
                       │
              AgentDock Core runtime
       ┌───────────────┼────────────────┐
       │               │                │
 Workbench UI      Management CLI   Tool runtime
       │               │                │
 Conversations     Tasks / calls     Files / shell / Git
 Permissions       Approvals         Skills / plugins / MCP
 Insert / stop     Logs / export     Browser / deployment
                       │
       Local computer · Server · Container · Mobile node
```

A conversation is resolved from trusted host metadata. Tasks and calls inherit that binding, and approvals attach to the concrete call being reviewed. This prevents the management interface from guessing identity from the currently selected window or the most recently active task.

## Platform status

| Platform | Experience | Release status |
| --- | --- | --- |
| Windows | Native WPF Workbench, graphical installer, task and activity center, permission management, insertion, updates, and recovery. | Main stable desktop experience. |
| macOS | Native Swift/AppKit Workbench using the shared Core management contract. | Included in the stable cross-platform release. |
| Android | Kotlin/Jetpack Compose Workbench connected to an external Termux/PRoot Core, with deployment and keep-alive controls. | Included in the stable cross-platform release. |
| Linux | Headless Core and management CLI for local, server, and scripted operation. | Available through release packages and source builds. |
| Containers / VPS | Headless runtime with MCP, CLI, authentication, and remote access options. | Deployment depends on the selected release asset and environment. |

Release assets vary by version and CPU architecture. Check the asset list and release notes before installing. The current stable version is available from [Latest release](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/releases/latest).

## Typical workflows

- Let an AI agent modify a real project, run its tests, inspect failures, and commit the verified result on the target machine.
- Continue a multi-hour task after a disconnected browser session by restoring its persisted steps and checkpoints.
- Inspect exactly which tool calls belong to a conversation, including child calls, output, errors, and file changes.
- Insert a requirement while work is running without starting a second task or losing the current execution context.
- Require user approval for selected operations while keeping hard filesystem, network, and sandbox limits in force.
- Manage several AgentDock nodes from one conversation and direct each operation to the correct workspace and device.

## Quick start

1. Open [Releases](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/releases) and choose the latest stable release.
2. Download the package matching your operating system and CPU architecture.
3. Start AgentDock Core and, where available, the native Workbench client.
4. Obtain the MCP endpoint and Bearer Token or complete the OAuth connection flow.
5. Add the endpoint to the MCP, Tools, or Connectors settings of your AI client.

A typical local MCP configuration is:

```json
{
  "mcpServers": {
    "agentdock": {
      "url": "http://127.0.0.1:8765/mcp",
      "headers": {
        "Authorization": "Bearer <AGENTDOCK_AUTH_TOKEN>"
      }
    }
  }
}
```

Keep authentication enabled for every non-local connection. Do not publish tokens, OAuth credentials, private origins, approval payloads, or execution logs containing secrets.

### MCP Server catalog description

Paste the following text into the AgentDock MCP Server's `description` field in your AI client's server catalog. It describes the device-side delegation boundary and when to initialize or reuse context. This is the server catalog description, not a tool description or an authentication setting.

```text
AgentDock 连接一个已绑定的用户设备，内部运行设备侧受托执行 Agent。调用方 ChatGPT 是全局任务负责人，负责理解用户意图、保存约束、控制授权范围、协调多个设备并完成最终验收；AgentDock 仅在明确委派的设备内范围中，自主选择和编排本地 Skill、MCP 与工具，执行观察、修改和验证。

首次进入某个设备或上下文失效时调用 agentdock_context；context_diagnostics.complete=true 后复用当前上下文并直接调用已解析工具。不得无新证据地重复初始化、搜索、inspect、加载或执行相同请求。
```

## Project documentation

| Topic | Document |
| --- | --- |
| Task and execution center | [Execution center](./docs/execution-center.md) |
| Core management interface | [Execution center API](./docs/execution-center-api.md) |
| Permission model | [Permission profiles](./docs/permission-profiles.md) |
| Custom permission settings | [Custom permission settings](./docs/permissions-custom-settings.md) |
| Mid-task instruction delivery | [Insertion delivery](./docs/insertion-delivery-1.1.7.md) |
| AGENTS.md context injection | [Agent context](./docs/agents-context.md) |
| Skills and self-contained plugins | [Agent plugins](./docs/agent-plugins.md) |
| Tailscale Funnel access | [Tailscale Funnel](./docs/tailscale-funnel.md) |
| Differences from upstream and migration | [Version differences and migration](./docs/official-version-differences-and-migration.md) |
| v1.1.9 changes | [v1.1.9 release notes](./docs/releases/v1.1.9.md) |

## Repository layout

| Path | Responsibility |
| --- | --- |
| `cmd/` | AgentDock command-line entrypoints. |
| `internal/` | Core runtime, state, permissions, tasks, calls, installation, and platform services. |
| `api/` | Public and management API definitions. |
| `desktop/` | Native desktop clients and desktop-specific integration. |
| `mobile/` | Android Workbench and mobile integration. |
| `core-skills/` | Skills that ship with the runtime. |
| `packaging/` | Installers, release packaging, and platform delivery files. |
| `docs/` | Architecture, behavior, release, migration, and validation documentation. |

## Development and verification

Read [AGENTS.md](./AGENTS.md) before changing the repository. Run the complete repository check before submitting changes:

```bash
make check
```

GitHub Actions performs continuous integration, static checks, platform builds, package construction, and release validation. Platform-specific packaging and installation tests are separate delivery states; a successful source build does not by itself prove that an installer or upgrade path has been validated.

Submit reproducible bugs and feature requests through [GitHub Issues](https://github.com/A-m-o-r-F-a-t-i/AgentDock-Workbench/issues). Include the Workbench version, operating system, relevant call or task state, and redacted logs when they affect the failure.

## Relationship to upstream

AgentDock Workbench is based on the Apache-2.0-licensed [upstream AgentDock project](https://github.com/uvwt/agentdock) and retains the required license and attribution. Workbench-specific features, releases, documentation, installation behavior, and support are maintained in this repository. Review the [migration guide](./docs/official-version-differences-and-migration.md) before switching between the upstream distribution and AgentDock Workbench because their state and installation boundaries are not interchangeable.

## License

Apache License 2.0. See [LICENSE](./LICENSE).
