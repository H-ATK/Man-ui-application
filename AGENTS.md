# AGENTS.md — Man-ui-application（应用 + 编辑器 UI 库）

> ⏸️ **2026-12-23 16:50 HOLD（用户）：先整理所有计划清单与给 AI 的文档，各 AI 先只读核对清单；清单未改完，先不要开始干活。** 本仓本轮只读核对，不实现/不提交/不抢锁；等 Man 主仓 `HOLD.md`/`规划清单/Man计划总览-2026-12-23.md` 与 Lead 通知；服务器线已删（D108）、聚焦嵌入式+独立生态（D109）、Xtensa Tier3 规划；Gate-L NOT PASSED、1.0 未完成、无发布、P0 不 waiver、L2。


> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic。
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- 应用/编辑器 UI 库源码与规划；编辑器 UI 需求/专用控件已合并入本仓（ED-52）。
- **阶段**：Gate-E（U0–U2；U3–U5 按规划）；当前无实现/发布包，只做文档/规划；Gate-L 未过不写实现。

## 硬规则
1. 应用/编辑器 UI；`kind=ui-app`，`supported_modes` 仅应用/编辑器；不得用于 ISO/嵌入式/驱动；系统 UI 在 `pure系统ui库`、嵌入式 UI 在 `embedded系统ui库`；三仓不混用、不复制。
2. U0→U1→U2→E0；完整 U5 无障碍按 D103 纳入 1.0、排在 Gate-E 后；E5 只验最小 a11y；U1 依赖 Gate-L 语言能力，不写 Rust/TS 进产品核心。
3. 发布：D98 单文件 `.manpkg`（ui-app；静态链接应用/编辑器；不是 `.so`/文件夹；源码仓不存构建产物；Releases/registry）；D99 全量验证/模式强制；当前无实现/包/registry。
4. 规划：`docs/Man应用ui库-开发规划清单.md`、`docs/editor-ui-requirements.md`、`docs/backend-contract.md`；允许文档/契约/骨架；不越界系统/嵌入式/驱动。
5. GitHub `H-ATK/Man-ui-application`；只写本仓；不复制语言/Pure/其它 UI 源码。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。

