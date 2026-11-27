# 测试与问题反馈

本次发布已执行的项目及结果见[版本说明](RELEASE-NOTES.md)。以下命令可在解压后的源码目录中复测。涉及写入的用例应使用独立测试工作区。

## 玻璃背景取样

安装包内原生界面的 Python 依赖后，执行以下命令。用例覆盖背景重新绑定、原背景销毁、祖先控件移动和边界裁切，可离屏运行。

```sh
for scale in 1 2; do
  QT_QPA_PLATFORM=offscreen QT_SCALE_FACTOR="$scale" python3 -m unittest discover -s tools/tests -p test_native_backdrop_surface.py -v || exit 1
done
```

## 核心、服务与桌面

在解压后的项目根目录执行：

```sh
python3 -m unittest discover -s tools/tests -p test_native_browsing_contract.py -v
cargo test --locked -p agent-kernel-core -p agent-kernel-service
CARGO_BUILD_JOBS=1 cargo build --locked -p agent-kernel-service -p agent-kernel-cli
AGENT_WORKSPACE_SERVICE="${CARGO_TARGET_DIR:-$PWD/target}/debug/agent-kernel-service" \
  QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s tools/tests -p 'test_native*.py' -v
```

使用项目 venv 时将 Qt 测试中的 python3 换成 `.validation/native-dev-venv/bin/python`。Qt 与常驻服务测试需要原生开发依赖、本机 Unix Socket 及回环连接。

## MCP 与访客 API

```sh
cargo test --locked -p agent-kernel-service --lib workspace_mcp
python3 -m unittest discover -s tools/tests -p test_native_guest_api.py
cargo test --locked -p agent-kernel-service --lib qmp_listener_identity_matches_the_entire_path
```

真实模型、外部工具和 QEMU 影子验证需额外配置。影子回归应使用独立 QCOW2 覆盖盘及测试夹具，不要使用生产磁盘；完整夹具命令见包内 README 的 R9 与 R10。

## 手动验收

| 场景 | 关注点 |
| --- | --- |
| 启动与重连 | CLI 版本、Socket、健康状态、工作区是否正确 |
| 任务与检查点 | 分支和步骤分页、依赖、恢复与版本冲突 |
| 知识与黑白板 | 搜索、图谱、记录历史、来源及回读 |
| 模型与 MCP | 工具发现、权限范围、错误及实际回执 |
| 访客 API / VM | 断线恢复、未派发与未知效果的区别 |

遇到未知效果时先核对原请求及对象，不要盲目重试。核验日志时保留报告中的事件位置、请求标识和测试环境信息。

## 问题报告

在 [Issues](https://github.com/wu9898387-lgtm/agent-kernel-Beta/issues) 提交问题时，附上归档版本与 SHA-256、Linux/架构、Rust/Python/Qt 版本、启动方式、最小复现步骤、预期与实际结果、脱敏日志。说明使用的测试数据及是否涉及真实模型或运行时。请删除 API 密钥、Token、私有路径、用户内容和其他敏感信息。

[返回项目首页](../README.md)
