# Agent Kernel Beta

**面向 AI 代理的本地工作区与可审计执行内核**

Agent Kernel Beta 是 [Agent Kernel](https://github.com/wu9898387-lgtm/agent-kernel) 的独立测试版仓库，用于分发实验版本、体验原生桌面工作区、验证模型与工具连接，以及测试任务执行、知识管理、持久化和异常恢复能力。

`1.0.1 · Beta` · `Rust` · `Python / Qt` · `Unix Socket` · `MCP`

## 当前测试版本

| 项目 | 内容 |
| --- | --- |
| 软件版本 | 1.0.1 |
| 主许可证 | PANL 1.0 |
| 发布渠道 | Beta 测试版 |
| 发行形式 | 可编辑源码 ZIP，非预编译安装程序 |
| 归档文件 | `Agent-Kernel-1.0.1-Clean.zip` |
| 归档大小 | 17,957,152 字节（约 17.13 MiB） |
| 目标环境 | Linux；原生 Qt 前端依赖本机 Unix Socket |
| Rust 基线 | 1.75，Edition 2021 |
| 推荐开发环境 | Nix，或 Python 3.12 + Qt 依赖 + Rust 工具链 |

[下载 Agent Kernel 1.0.1 源码包](https://github.com/wu9898387-lgtm/agent-kernel-Beta/raw/refs/heads/main/Agent-Kernel-1.0.1-Clean.zip) · [SHA-256 校验清单](SHA256SUMS)

SHA-256：

```text
d4d26fb8ac930f92903800b8faf39265e9d7d6e56ad03d40e2429736ef3d1190
```

本次更新重写了桌面玻璃控件的背景取样。详情见[版本说明](docs/RELEASE-NOTES.md)，包括 Qt 在 1 倍与 2 倍显示倍率下的新旧画面对比结果。

## 核心能力

- **任务与代理：** 管理任务、分支、步骤及依赖，查看执行状态，使用检查点建立恢复分支。
- **知识与上下文：** 笔记、知识图谱、黑板和白板、页面标记、知识版本、来源及 P3 引用。
- **模型与工具：** 本机模型连接；支持外部 MCP stdio / Streamable HTTP 连接，以及面向外部 AI 客户端的工作区 stdio MCP。
- **审计与恢复：** 对象投影、事件时间线、日志完整性核验、修订冲突处理与写入回执回读。
- **原生桌面：** Python / Qt 界面通过 Unix Socket 与 Rust 常驻服务通信，包含工作台、代理、对话、任务、知识、虚拟机、历史及设置。
- **虚拟机：** 按宿主配置接入 QEMU、QMP 和访客 API；虚拟机镜像和操作系统需自行准备。

## 快速开始

解压源码包，在解压后的 `Agent-Kernel-1.0.1/` 目录执行：

```sh
nix develop .#native
CARGO_BUILD_JOBS=1 cargo build --release --locked -p agent-kernel-service -p agent-kernel-cli
target/release/agent-kernel-cli --version
python3 ui/native/launch.py --service "$PWD/target/release/agent-kernel-service"
```

不使用 Nix 时，参阅[安装与启动](docs/INSTALL.md)。首次启动后在「设置 → 模型连接」配置自己的模型；密钥与连接参数不应提交到公共仓库。

## 文档

| 文档 | 内容 |
| --- | --- |
| [安装与启动](docs/INSTALL.md) | 校验、解压、构建、启动、工作区与升级 |
| [系统架构](docs/ARCHITECTURE.md) | 核心、常驻服务、CLI、原生界面与运行时边界 |
| [工作区与 MCP](docs/WORKSPACE-MCP.md) | 外部工具连接、AI 客户端配置、回执核对 |
| [1.0.1 版本说明](docs/RELEASE-NOTES.md) | 当前版本变化及测试边界 |
| [测试与问题反馈](docs/TESTING.md) | 回归验证、异常恢复和问题报告 |
| [许可范围](docs/LICENSE-NOTICE.md) | PANL 1.0 与第三方许可边界 |
| [SHA256SUMS](SHA256SUMS) | 当前压缩包校验值 |

完整的功能细节、容量限制、R3–R10 变更、原生美术来源及工作区操作提示词均随 ZIP 内的 `README.md`、`ART_REPLACEMENT.md` 和 `prompts/agent-kernel-workspace.zh-CN.md` 提供。

## Beta 使用须知

测试版本可能存在未覆盖的环境差异、接口变化或异常恢复问题。请在独立测试环境中使用，升级前停止旧服务并备份工作区；涉及模型费用、外部操作和虚拟机状态变更时，应核对宿主授权与实际回执。对效果未知的请求，保留原请求编号，先回读核对，再决定是否重试。

## 许可证

本测试仓库的原创源码及发布文档采用与 [Agent-Kernel-Toolbox](https://github.com/wu9898387-lgtm/agent-kernel-Toolbox) 相同的 [**Permissive Attribution and Notice License (PANL) 1.0**](LICENSE)。

PANL 1.0 允许使用、修改、分发、商业使用和闭源衍生作品，要求保留原有署名及许可证；商业使用或纳入专有/闭源项目之前须向 `LICENSE` 指定的邮箱发送用途通知。发送后无需等待批准或回复。完整条款以英文原文为准。

当前 1.0.1 发行包的根 LICENSE、Cargo 工作区及各 crate 的许可元数据、Nix 软件包许可元数据均已同步。PANL 1.0 适用于项目原创部分；第三方代码、字体和美术资源仍遵循各自许可，详见[许可范围](docs/LICENSE-NOTICE.md)。

## 关联项目

- [Agent Kernel](https://github.com/wu9898387-lgtm/agent-kernel) — 主项目。
- [Agent Kernel Toolbox](https://github.com/wu9898387-lgtm/agent-kernel-Toolbox) — 面向 AI 客户端的独立工具箱。
- [Issues](https://github.com/wu9898387-lgtm/agent-kernel-Beta/issues) — 测试反馈与问题记录。
