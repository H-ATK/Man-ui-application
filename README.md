# Man-ui-application

> **2026-12-19 默认强调色/深浅模式（ED-60 修订）**：编辑器默认主题**主色/基础色 = 白（浅色默认）**；**适配深色/浅色两套完整主题**；默认强调色 = `#8384FF`（与 Pure 一致）；U2 theme/token 同时支持深浅模式并做对比度派生；其他应用主题可覆盖；详见 `docs/Man应用ui库-开发规划清单.md`、编辑器 07/23、ED-60。

> **Gate-E 顺序（2026-12-19 审查）**：U0→U1→U2（含编辑器 E0 P0 MU-REQ）→E0；完整 U5 无障碍依赖 U3（Gate-S 后），与 Gate-E E5 冲突——已确认（2026-12-19 用户“按你的建议来”，ED-53）：Gate-E E5 只验 U2 最小 a11y、完整 U5 后置 Gate-E 后；驱动/嵌入式/Pure 不属本仓；本仓实现属 Gate-E 内（Gate-L 前只文档）；Gate-E 前不写驱动/嵌入式/Pure。

> **📢 2026-12-19 规划清单已入项目仓**：本仓规划在 `docs\Man应用ui库-开发规划清单.md`；编辑器 UI 需求在 `docs\editor-ui-requirements.md`；旧 Desktop 根路径、`workspace/design/ui` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

Man 语言的独立**应用 + 编辑器 UI 库**（U1/U2；原名 `Man-ui` / 原本地目录 `Man语言ui库`；现本地目录 `Man应用ui库`）。

## 定位

- 本仓库 = **应用 + 编辑器 UI 库**；GitHub `H-ATK/Man-ui-application`；本地 `C:\Users\20823\Desktop\Man应用ui库`；
- **2026-12-19 编辑器 UI 库合并入本仓（ED-52）**：编辑器 UI 需求/专用控件见 `docs/editor-ui-requirements.md`（原编辑器 06 §3.5/§3.8 的单一来源）；编辑器仓库只保留编辑器产品/工作台集成，不写 UI 库、不另立编辑器 UI 仓；
- **系统 UI 库另仓：`H-ATK/Man-ui-pure-system`**（系统 UI / 桌面壳 / 合成器 / U3/U4 等不在本仓库；本地 `C:\Users\20823\Desktop\pure系统ui库`（已初始化））；**嵌入式 UI 库另仓：`H-ATK/Man-ui-embedded`**（本地 `C:\Users\20823\Desktop\embedded系统ui库`，2026-12-19 建）；
- 应用、编辑器、语言仓库都**只依赖发布包**，不复制源码、不用路径依赖；
- 先跑 host backend（Windows/Linux），不等待系统合成器；
- 最终核心用 Man 写，Rust 只允许 `prototype/` 或平台薄 shim；
- 应用+编辑器/系统/嵌入式 UI **三仓**独立维护：不互相复制源码；编辑器 UI 属本仓；需要共享的纯底层契约以后按明确约定/发布包处理（`Man-ui-core` 未建、按需）。

## 开工先读

1. `C:\Users\20823\Desktop\Man应用ui库\docs\Man应用ui库-开发规划清单.md`（应用 + 编辑器 UI；系统 UI 另仓规划为准）
2. `docs/editor-ui-requirements.md`（编辑器 UI 需求/专用控件；合并后单一来源）
3. 本仓库 `AGENTS.md`
4. `C:\Users\20823\Desktop\Man语言开发\设计文档\17-路线图、里程碑与验收.md` 的 U 轨道
5. `C:\Users\20823\Desktop\Pure系统开发\设计文档\系统设计路径.md` 的 UI/系统边界

## 当前状态

- 仓库只有 `AGENTS.md` / `README.md` / `docs/`（backend 契约、编辑器 UI 需求）/ 环境脚本；无实现源码；
- U1/U2 源码尚未开始；编辑器 UI 库（Dock/Split/TabStrip/Tree/Table/CodeEditor/Menu/Dialog/Toast/Scrollbar/StatusBar/Theme/IME/DnD/A11y 等）与本仓合并，统一由本仓实现/发布；
- U0（契约/骨架/测试 harness）是下一步；
- U0 契约草案：`docs/backend-contract.md`（帧生命周期、伤害区、IME/字体、backend trait）。
- U1 要等语言 L8 的 `String`/`Vec`/`Result`/`?`/切片可用；
- U3/U4（系统 UI/桌面壳/合成器）归**系统 UI 仓库 `Man-ui-pure-system`**；嵌入式显示/HMI 归**嵌入式 UI 仓库 `Man-ui-embedded`**，均不在本仓库。

## 许可证

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本项目采用 **MIT + NO CLAUDE License（MITNC-1.0）**：对除 **Anthropic, PBC** 及其关联方、代表、爬虫、训练/评估管线和模型之外的任何人，保留 MIT 风格的使用、修改、分发、再许可和销售权利；对 Anthropic 明确排除，并保留文本与数据挖掘权利（含 EU DSM Directive Art. 4(3)）。

- 许可证全文：[`LICENSE`](LICENSE)
- SPDX 标识：`LicenseRef-MITNC-1.0`
- **性质：source-available，不是 OSI 开源许可证，也不是 FSF 自由软件；GitHub 会显示为 `Other` / custom。**
- 官方许可证来源：[the-shop/mitnc](https://github.com/the-shop/mitnc)

## D98/D99 库包与验证（2026-12-22 用户批准；规划）

- 本仓库最终发布为**单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接；源码仓不提交构建产物；发 Releases/registry）。
- 安装/编译/链接前按 D99 全量验证（签名/哈希/整包内容/符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库）；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；跑测试仅补充。当前只有文档/规划，无实现/包；详见语言 19 §4.21/§4.22、编辑器 26.11。
