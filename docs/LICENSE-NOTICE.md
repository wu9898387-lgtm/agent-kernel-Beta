# 许可范围

本仓库的项目原创源码及发布文档采用 [Permissive Attribution and Notice License (PANL) 1.0](../LICENSE)，许可证文本与 [Agent-Kernel-Toolbox 的 LICENSE](https://github.com/wu9898387-lgtm/agent-kernel-Toolbox/blob/main/LICENSE) 一致。

PANL 1.0 允许使用、复制、修改、合并、分发、再许可和销售。使用时须保留原有署名和完整许可。在商业使用或纳入专有/闭源项目之前，须向许可证指定邮箱发送用途通知；发送后无需等待审批或回复。完整英文条款以 LICENSE 为准。

## 发行包许可

当前 1.0.1 源码归档根目录采用 PANL 1.0。Cargo 工作区通过 `license-file = "LICENSE"` 指向该许可文本，三个 Rust crate 通过 `license-file.workspace = true` 继承。Nix 软件包元数据使用自定义许可标识 `PANL-1.0`；包内 README 已同步。

本版本的玻璃控件通过项目内的 `ui/native/backdrop_surface.py` 读取 Qt 背景并向材质层提供纹理。

## 第三方许可

PANL 1.0 仅适用于项目权利人有权授权的原创部分。第三方组件保留自身授权，不因项目主许可证变更而改变。归档内包括：

- `ui/native/vendor/liquid_core/` 随附 rukkiecodes/liquid-glass 的四个 TypeScript 源文件、来源记录和 MIT 许可证。
- `ui/native/assets/licenses/`：图标及第三方依赖的许可声明。

使用或再分发包含这些组件的组合软件时，应遵守各自适用的条款。对第三方组件的权利不作扩大授权；原生美术来源见包内 ART_REPLACEMENT.md。

当前 PANL 文本沿用 Toolbox 中的 `[YEAR]` 与 `[COPYRIGHT HOLDER / ORGANIZATION]` 占位符，版权主体及年份仍待项目权利人补全。

[返回项目首页](../README.md)
