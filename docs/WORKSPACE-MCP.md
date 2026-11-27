# 工作区与 MCP

Agent Kernel 有两类 MCP 使用场景：桌面界面连接外部 MCP 工具，以及外部 AI 客户端通过本机 stdio MCP 使用 Agent Kernel 工作区。

## 外部 MCP 工具

在「设置 → 系统与工具 → 工具与连接」添加连接：

- stdio：填写本机可执行程序、JSON 参数数组、可选工作目录与环境变量。
- Streamable HTTP：填写完整 MCP 地址及所需 JSON 请求头；可配置代理和 CA 证书。

保存后执行「连接并发现」，查看工具参数结构、调用并核对回执。连接配置按工作区保存在 `$XDG_CONFIG_HOME/agent-kernel/external-tools`（未设置时使用 `~/.config`）。不要在公开问题报告中暴露认证头、模型密钥或私有服务地址。

## 向 AI 客户端开放工作区

先按 [安装与启动](INSTALL.md) 构建并启动服务。在支持本机 stdio MCP 的客户端添加以下配置，替换实际 CLI 和 Socket 的绝对路径：

```json
{
  "mcpServers": {
    "agent-kernel-workspace": {
      "command": "/absolute/path/agent-kernel-cli",
      "args": ["mcp", "user", "read-only"],
      "env": {
        "AGENT_API_SOCKET": "/run/agent-system/control/control.sock"
      }
    }
  }
}
```

示例使用只读权限。需要执行用户授权的读写操作时，将访问模式改为 `read-write`；角色 `user` 和 `ai` 分别对应各自 Socket，不能以改角色绕过授权。示例 Socket 路径为包内记录的 NixOS 默认用户控制地址，其他部署需换为实际地址。

连接后调用 `ak_health` 并获取 `tools/list`，使用当前会话公开的工具和参数定义。可读取 MCP 提示 `agent_kernel_workspace`，也可使用包内 `prompts/agent-kernel-workspace.zh-CN.md`。

## 调用与回读

例如，读取一个真实任务的输出时：

```json
{"operation":{"type":"task_output","task_id":"42"}}
```

上例仅展示参数格式，实际编号来自服务。任务、分支、步骤、检查点等数字对象编号沿用 API 的十进制字符串格式。变更前读取当前修订及作用域。

读取 `structuredContent` 中的 `ok`、`request_id`、`data` 和错误；结合业务回执与独立读取判断操作结果。若 `unknown_effect` 为 true 或响应丢失，先按原任务、消息或对象编号核对，避免为同一次动作生成新编号导致重复执行。运行时操作需要宿主预登记的目标、工具及范围，遵循实时健康状态和当前角色权限。

[返回项目首页](../README.md)
