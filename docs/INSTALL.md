# 安装与启动

本文基于 Agent Kernel 1.0.1 源码包中的 README、Cargo 工作区及 Qt 依赖清单。请在解压后的项目根目录运行构建命令。本版本提供源码，不含预编译安装程序或虚拟机镜像。

## 1. 校验与解压

下载源码包和校验清单，放在同一目录。[下载 ZIP](https://github.com/wu9898387-lgtm/agent-kernel-Beta/raw/refs/heads/main/Agent-Kernel-1.0.1-Clean.zip) · [SHA256SUMS](../SHA256SUMS)

```sh
sha256sum -c SHA256SUMS
unzip Agent-Kernel-1.0.1-Clean.zip
cd Agent-Kernel-1.0.1
```

如校验失败，请勿继续使用该文件，重新下载后再校验。

## 2. 推荐方式：Nix

在支持 Nix flakes 的 Linux 环境：

```sh
nix develop .#native
CARGO_BUILD_JOBS=1 cargo build --release --locked -p agent-kernel-service -p agent-kernel-cli
target/release/agent-kernel-cli --version
python3 ui/native/launch.py --service "$PWD/target/release/agent-kernel-service"
```

自定义 PANL 1.0 在 `native-result-consumer` 的 Nix 元数据中保守标记为 `free = false`（不代表已经获得开源认证）。若直接构建该包且接受许可证，可使用：

```sh
NIXPKGS_ALLOW_UNFREE=1 nix build --impure .#native-result-consumer
```

## 3. 非 Nix 环境

准备 Rust 1.75 或兼容版本、C 链接器、Python 3.12、venv 及 Qt 所需系统库。实际 Python 依赖以包内 `ui/native/requirements.txt` 为准，其中包括 PySide6-Essentials 6.10.2、shiboken6 6.10.2、pyte、wcwidth 和 MCP。

```sh
python3 tools/native_dev_environment.py --install --json
CARGO_BUILD_JOBS=1 cargo build --release --locked -p agent-kernel-service -p agent-kernel-cli
.validation/native-dev-venv/bin/python ui/native/launch.py --service "$PWD/target/release/agent-kernel-service"
```

若设置了 `CARGO_TARGET_DIR`，请将 `--service` 改为实际的服务二进制路径。若连接已有服务，指定当前用户控制 Socket：

```sh
python3 ui/native/launch.py --socket /absolute/path/to/control.sock
```

使用项目 venv 时将上述 python3 换为 venv 内的 Python。启动器优先连接已指定或已存在的用户 Socket。

## 4. 首次使用与配置

在设置中的「模型连接」配置实际模型及供应商参数。未经配置的模型不可视为已联通。外部 MCP 工具在「设置 → 系统与工具 → 工具与连接」中配置，详见 [工作区与 MCP](WORKSPACE-MCP.md)。

默认工作区目录为 `$XDG_STATE_HOME/agent-kernel/workspace`；未设置时为 `~/.local/state/agent-kernel/workspace`。不同测试环境宜使用独立工作区。配置和凭据保留在本机，不要将其放入发行包或 Git。

虚拟机需要本机 QEMU 及用户提供的磁盘或内核/initrd。在界面配置实际路径。一般桌面功能不要求 Node.js；仅重新生成图标时需要在 `ui/native` 执行 `npm ci`、`npm run build`、`python3 build-catalog.py`。

## 5. 更新与恢复

退出旧版 Qt 界面和常驻服务；在服务停止时备份现有工作区。重新构建并成套使用同一版本的服务、CLI 和界面。1.0.1 的包内说明称新版会读取旧日志和检查点，但仍应在测试副本验证迁移；不要用唯一的生产数据副本进行 Beta 回归。

若启动失败，核对依赖、Socket 地址、服务二进制版本和配置文件权限。遇到丢失的写入回执，按原请求及对象编号读取服务记录，避免重复执行。

[返回项目首页](../README.md)
