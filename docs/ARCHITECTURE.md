# 系统架构

Agent Kernel 1.0.1 采用本地工作区、Rust 领域内核及分权常驻服务，原生 Qt 前端通过 Unix Socket 连接服务。以下为源码目录与职责的概览，具体接口以包内源码为准。

```mermaid
flowchart TD
    UI["Python / Qt 原生桌面"] --> API["Unix Socket API"]
    CLI["CLI / 工作区 MCP stdio"] --> API
    API --> S["agent-kernel-service"]
    S --> K["agent-kernel-core"]
    S --> P["工作区状态、事件日志、检查点"]
    S --> M["已配置模型"]
    S --> R["已登记运行时 / VM 路线"]
    UI --> E["外部 MCP 连接"]
```

## Rust 工作区

| 组件 | 主要职责 |
| --- | --- |
| `crates/agent-kernel-core` | 领域类型与状态机、任务、上下文编译、知识关系、事件日志、能力与事务边界 |
| `crates/agent-kernel-service` | 本机常驻控制服务、Unix Socket API、模型接入、工作区操作、持久化与执行回执 |
| `crates/agent-kernel-cli` | 本机 API 客户端、流程演示、离线检查及工作区 MCP 入口 |

三个 Rust crate 共享 Cargo 工作区的版本和依赖锁定约定。核心模块与服务边界分离，调用方按角色与已登记能力访问接口。

## 工作区数据与执行

任务由分支、步骤、状态和依赖表示，检查点保留可用于恢复和分支的历史位置。上下文材料可来自对话、知识、黑白板、页面标记等；知识条目及关系支持版本、来源和回读。服务通过修订、事件、投影和回执记录变更，界面可以查看对象详情、时间线和日志完整性。

操作提交后，独立读取目标状态有助于确认实际效果。回执丢失或状态未知时不能把请求已派发等同于成功；保留原对象及请求标识，核对后再决定下一步。

## 原生界面与外部能力

- `ui/native/`：Python / Qt 界面、启动器、字体、图标与玻璃材质资源。
- `infra/go/`、`native/cpp/`：宿主、运行时及原生组件。
- `webassembly/`：Wasm 工具组件。
- `tools/`：开发环境、启动辅助和测试工具。
- `nix/`、`flake.nix`：Nix 开发与 NixOS 配置。
- `prompts/agent-kernel-workspace.zh-CN.md`：外部 AI 客户端的工作区操作提示。

外部模型、MCP、虚拟机和运行时均依赖实际宿主环境、配置和授权。源码存在某个模块并不代表该模块在所有平台都已安装或启用。可用路线应以实时健康响应、所选 Socket 角色和工具目录为准。

[返回项目首页](../README.md)
