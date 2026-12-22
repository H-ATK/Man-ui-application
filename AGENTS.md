# AGENTS.md — Man-ui-application（应用 + 编辑器 UI 库）

> **D102（2026-12-22 用户计划校准：1.0 覆盖语言设计清单全部项/全部线路；主线先、其他后）**：**1.0 完整交付 = Gate-L 核心 + 全部设计清单线路/产品线**（含嵌入式、编辑器、Pure/PC、UI/驱动、服务器完整栈 GAP-27、Man-App、N/MR/CC/UX、H4 等原 1.x 规划项）；**不推 1.x、缺一项不算 1.0**；**D96 的“服务器 1.x/不进 1.0”与 D101 的“产品线不纳入 1.0”条款由 D102 覆盖**；**主线核心先、其他线路后**（不抢 P0/资源；D72 阶段不变；修复 AI 支线排在主线后）；不新增 Gate/语法，不改 D90/测试，BOMB-01 既有清单不变；仍排除宏/L10、GPU/W2/原生游戏、P5/W3、完整 U5、认证等后-BOMB/非目标；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.25。

> **D101（2026-12-22 用户计划：1.0 完成语言设计清单全部线路；主线先、支线后）**：**1.0 = Gate-L 核心 + 语言设计清单全部主线/支线**；支线不推给 1.x；D93/D94/D97/D98/D99、待修/工具链/文档/测试/CI/打包均属 1.0；缺一项不算 1.0；**先完成主线核心，再做支线**（支线不得提前抢 P0；修复 AI 支线排在主线核心完成之后；恢复并行需用户明确）；不新增 Gate/不改 D90/语法/测试/BOMB must；**D102 校准：产品/平台线（编辑器/Pure/嵌入式/D95/服务器完整栈等）也纳入 1.0**（阶段按 D72/D96；BOMB-01 既有清单不变）；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.24。

> **D100（2026-12-22 用户决定：Android native `.so`/JNI/NDK target 彻底取消）**：Android native target/`.so`/`--crate-type cdylib`/`#[jni]`/JNI/NDK/Bionic/Android App 打包验收全部取消；已从设计/规划/清单/当前验收/CI/TODO 移除；**不进 1.0/Gate-L/GL-11/1.x；不新开 Gate/语法；不得恢复/排期/测试/写回 Android `.so`/JNI**；历史记录仅历史；恢复需用户新决定；C ABI/WASM/RZ/VM 不变；D98 `.manpkg` 不是 `.so`；详见语言 19 §4.23。

> **D98/D99（2026-12-22 用户批准：单文件库包 `.manpkg` + 全量验证/模式强制）**：库/驱动/UI 发布 = **单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接进应用/编辑器/ISO/固件；源码仓不提交构建产物；发 Releases/registry）；**安装/编译/链接强制**：签名/哈希/整包内容（所有模块/依赖，不只样例/被调用函数）/预编译符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；**“跑一遍库”只作补充、不是主验证**；**不是 Gate-L/Gate-E must、不新开 Gate、不改语言语法**；当前无 `.manpkg`/验证器/registry；详见语言 19 §4.21/§4.22、14 §3.7.6/§3.7.7、24 §5.7、编辑器 26.11。

> **本仓归属**：本仓 UI 库发布 = `.manpkg`（kind=ui-app，supported_modes 仅应用/编辑器）；静态链接进应用/编辑器；不是 `.so`；发布走 Releases/registry、源码仓不存构建产物；安装/编译前按 D99 全量验证；当前只有设计/README，无实现/包。

> **D97（2026-12-22 用户批准：五模式/目标能力/库使用矩阵 + 负例测试）**：模式隔离不靠自觉/目录；项目 mode 锁定 + 库 `kind`/`supported_modes`/`requires` + 目标 profile（`platform`/`modes`/能力）+ 编译器/包管理器/链接器/编辑器/CI 多层强制；嵌入不得误用应用/系统 UI/Pure App SDK/host std/宿主 OS API；目标能力不足/未知/8-16/模式不匹配 fail-closed；负例 D97-N01..N24（编辑器 26.10）；**不是新 Gate/Gate-L/Gate-E must、不新增第六模式/语法**；实现按 GL-08/GAP-16/GAP-20/GAP-22 + 五模式；当前未实现、不宣称已保证；详见语言 19 §4.20、24 §5.6、26.10/26.7.3、compat README。
>
> **本仓归属**：本仓 UI 库按 `kind=ui-app`、`supported_modes` 仅 app/编辑器等声明模式；不得用于 ISO/嵌入式/驱动；不写模式规则引擎；当前只记录。

> **D96（2026-12-22 用户批准：一套语言核心 + PC/嵌入式/服务器三平台分层）**：PC/桌面 = Pure+Man-App（Gate-S/P1–P5）；嵌入式 = post-Gate-E + BSP/驱动/UI + D94/D95；服务器 = 1.0 公共基础（GL-11c async/线程/TLS、GL-08 host std、C ABI/Cap/UserPtr 等）+ **完整 GAP-27，D102 校准纳入 1.0**（不进 Gate-L；BOMB 既有清单不变）。**不新增语法/关键字/方言；不把三平台提前到 Gate-L；不改 D72/D90/ED-53/ED-55；不新开 Gate；不把服务器/嵌入式塞进 1.0 核心**；性能/安全/简洁/易用硬约束；详见语言 19 §4.19、17 §5.4、22 GAP-27、24 §5.5。
>
> **本仓归属**：本仓为应用/编辑器 UI 层；D96 不改变现有 UI 范围/边界；不新增语言；服务器/嵌入式 UI 不并入应用 UI；当前只记录。

> **D94（2026-12-22 用户批准：32/64 位多架构兼容，规划）**：主线核心完成后、1.0/BOMB-01 前的 1.0 兼容批次；= 可移植二进制 + **构建期 AOT 翻译官**（MIR→C / MIR→LLVM / 胖二进制）；只做 32/64 位；不默认运行时机器码翻译/VM；目标 = 板卡 profile（不只架构），解析 fail-closed、禁止静默回退；不改语言核心/语法；源码 `compat/portable-aot/`、`compat/fat-binary/`、`compat/portable-vm/`；详见语言 19 §4.17、12 §12.4.4-C、24 §5.4、14 §3.8.6。
>
> **D95（2026-12-22 用户批准：编辑器引导式嵌入式烧录助手，规划）**：probe-first（先只读识别/板卡 profile，禁止烧测试镜像猜架构）→ 容量/保护/备份 → 目标确认后自检 → 编译/擦测试区/烧录/校验；未知/容量不足 fail-closed；无硬件可编译；未知架构胖包（裸机需选板卡）；外部二进制仅高级模式、不保证；**post-Gate-E/嵌入式非阻塞轨道**，非 Gate-L/Gate-E must；编辑器只调 flash service；详见语言 19 §4.18、编辑器 26.4.3/22 ED-61/13 §8.1.1。
>
> **本仓归属**：本仓按 D95 承接编辑器/嵌入式相关 UI 组件（后续 post-Gate-E）；不写厂商烧录逻辑/算法；当前只做规划记录，不写实现。

> **D93（2026-12-22 用户决定：主线优先 + 1.0 兼容最大化 + 兼容隔离/源码分开放）**：本仓库兼容层源码统一放 `compat/<item>/`（**一个兼容项一个顶层目录**），禁止把厂商/板卡/兼容特判混入核心源码；兼容层必须隔离、可选、非 TCB、可卸载、有支持矩阵与真机证据；主线核心完成后、1.0/BOMB-01 前按 D93 集中做 1.0 兼容批次，不推给 1.x；不改核心语义/不加设备特判；总规则见 `Man语言开发/设计文档/19 §4.16`、`Man语言开发/compat/README.md`。

> **许可证（2026-12-21 用户决定）**：本仓库采用 **MIT + NO CLAUDE License（MITNC-1.0；SPDX `LicenseRef-MITNC-1.0`）**，全文见根目录 `LICENSE`：对除 Anthropic, PBC 及其关联方/代表/爬虫/训练评估管线外的所有人保留 MIT 风格权利，并明确排除 Anthropic。**属 source-available，不是 OSI 开源/FSF 自由软件**；此前文档中“MIT/开源”为历史口径，以 `LICENSE` 为准。

> **Gate-E 顺序（2026-12-19 审查）**：U0→U1→U2（含编辑器 E0 P0 MU-REQ）→E0；完整 U5 无障碍依赖 U3（Gate-S 后），与 Gate-E E5 冲突——已确认（2026-12-19 用户“按你的建议来”，ED-53）：Gate-E E5 只验 U2 最小 a11y、完整 U5 后置 Gate-E 后；驱动/嵌入式/Pure 不属本仓；本仓实现属 Gate-E 内（Gate-L 前只文档）；Gate-E 前不写驱动/嵌入式/Pure。

> **📢 2026-12-19 规划清单已入项目仓**：本仓规划在 `docs\Man应用ui库-开发规划清单.md`；编辑器 UI 需求在 `docs\editor-ui-requirements.md`；旧 Desktop 根路径、`workspace/design/ui` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

> 你在这个目录里只写 **Man 语言应用 + 编辑器 UI 库源码**：`C:\Users\20823\Desktop\Man应用ui库`（GitHub `H-ATK/Man-ui-application`，实现 U1/U2；应用/编辑器用）。**编辑器 UI 库已合并入本仓（2026-12-19，ED-52）**：编辑器 UI 需求/专用控件见 `docs/editor-ui-requirements.md`；编辑器仓库只保留编辑器产品/工作台集成，不写 UI 库、不另立编辑器 UI 仓。**系统 UI 库另仓：`H-ATK/Man-ui-pure-system`；嵌入式 UI 库另仓：`H-ATK/Man-ui-embedded`（本地 `embedded系统ui库`）——均不在本仓库**。本仓库=应用+编辑器 UI。
> 设计依据：`C:\Users\20823\Desktop\Man语言开发\设计文档\`（语言/标准库契约）+ `C:\Users\20823\Desktop\Pure系统开发\设计文档\系统设计路径.md`（U 轨道与边界）+ 本仓库自己的设计文档；**编辑器 UI：`docs/editor-ui-requirements.md`（合并后单一来源）+ `Man编辑器开发\设计文档/06`（集成/架构上下文）**。
> **应用 UI 库已从系统仓库 `Pure系统开发\ui\` 独立出来**：本目录是**应用 + 编辑器 UI 库**仓库；**系统 UI 库另仓 `Man-ui-pure-system`（系统 UI/桌面壳/合成器/U3/U4 不放进本仓库）；嵌入式 UI 库另仓 `Man-ui-embedded`（嵌入式显示/HMI 不放进本仓库）**；系统/编辑器/应用只依赖对应发布物，**不得把本仓库源码复制/链接进任何产品**。
>
> **开工第一件事**：读 `C:\Users\20823\Desktop\Man应用ui库\docs\Man应用ui库-开发规划清单.md`（**应用 + 编辑器 UI** 的 U0–U2、MVP 控件、编辑器 UI 需求、测试/性能/发布/协作流程；系统 UI 部分以另仓规划为准）与 `docs/editor-ui-requirements.md`；按清单顺序做，不跳步。
>
> **顺序（D72 严格串行）**：语言 Gate-L（1.0+L8+L9+L9.5）通过后才开 U0；U1 用 Gate-L 内的 `String`/`Vec`/`Result`/`?`/切片；U2 再进控件/文本/host backend。语言未过 Gate-L 前只读文档、不写代码。

## 🧹 轮末清理测试孤儿进程（强制；2026-12-15 用户要求）

> **每轮结束时必须把测试时启动的孤儿程序关掉**；否则残留进程会持续占用 CPU/GPU/内存。**未清理 = 本轮未完成，不得进入下一轮。**

- **检查**：本轮测试启动的 `lanc`（含 lsp/dap/run 子进程）、UI 测试 harness、渲染/截图/benchmark/demo 进程、测试用浏览器/Electron/WebView 原型进程、QEMU（若测试用到）、后台 `powershell`/`cmd`/`sh` 脚本、DSH 后台作业，全部收尾。
- **先查后杀**：
  ```powershell
  Get-CimInstance Win32_Process | Where-Object {
    $_.Name -match '^(lanc|qemu-system)' -or $_.CommandLine -match 'lanc-\d+|man-temp|man-ui|target\\debug'
  } | Select-Object ProcessId,ParentProcessId,Name,CreationDate,CommandLine | Format-List
  Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Id,ProcessName,CPU,StartTime
  ```
  核对命令行/路径/父进程后按 PID 清理：`Stop-Process -Id <pid> -Force`（必要时 `taskkill /PID <pid> /T /F`）；PowerShell 作业 `Get-Job | Stop-Job | Remove-Job`；DSH 后台作业 `job_kill`。
- **禁止**无差别按名杀：会误杀并行 AI、其他项目或用户程序；拿不准先报告 PID/命令行，不杀别人正在跑的测试。
- **测试写法**：不 detach；超时/看门狗；`try/finally` 或 trap 回收子进程树；测试服务/LSP/DAP 管道显式关闭；QEMU 超时并回收；临时目录/截图/基准产物清理；不要用孤儿进程当常驻服务。
- **收尾证据**：轮次汇报写清理前后候选进程数、已杀 PID/名称/原因、确认无本仓库测试孤儿；清不掉就报告并阻塞下一轮。语言仓库 2026-12-15 曾发现 10 个孤儿 `a.out`（`lanc-*` 临时目录）持续占 CPU，已清理。

## 🧭 版本口径与 1.0 范围（2026-12-15，用户明确；D82）

- **当前没有任何已发布版本**；当前开发主线=未来 1.0 本体；1.0 未发布。
- **1.0 语言本体 = Gate-L 全部内容**（1.0 门 + L8 + L9 + L9.5 + GL-08/09/10 + 手册 + dogfood + 契约生成）；**L8/L9/L9.5 是 1.0 必选，不是 1.x 可选**。
- 1.0 **采用承诺**仍只覆盖内核/驱动/裸机；UI 库是编辑器产品的一部分。NLL、宏/L10、完整 std、async 库、服务器、本地 AI、GPU/加速器、认证 = **1.x 可选/非目标**。
- **不可逆核心一次性进 1.0；可选增量不进 1.0**。U0 等 Gate-L；**Gate-L 未过不写 UI 库代码**（D72）。

## 🌐 GitHub 同步（开发期强制，2026-12-12）

- **仓库**：`https://github.com/H-ATK/Man-ui-application.git`（应用开发 UI 库；SHA-256 对象格式；不要用 SHA-1 重新 init）。
- **本机网络**：`github.com:443` 被网络阻断，`origin` 已改为 SSH 别名 `gh-man-ui`（`ssh.github.com:443` + deploy key）；**不要改回 HTTPS**。
- 改完源码后运行：`powershell -NoProfile -ExecutionPolicy Bypass -File scripts\github-sync.ps1 -Message "..."`；只推 `main`。
- **只提交**：项目源码（文本）。
- **产物不入库**：用 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\publish-artifacts.ps1` 发到 GitHub Releases 的滚动 `dev-latest` 预发布（替换附件，不 bump 版本）。
- **不提交**：`dist/out/`、`target/`、`build/`、`node_modules/`、日志/临时文件、密钥、IDE 配置。
- **换行**：`.gitattributes` 统一 LF（`.cmd`/`.bat` 除外）。
- **不打版本 tag、不按每次变动发 Release、不 bump 版本号**（开发期）。
- 推送失败（认证/网络）→ 停下报告；不 force push、不改 remote、不重新 init。


## 🧰 开发工作区（D54）

- 本仓库提交全部源码/文档/测试/脚本/配置；`target/`、`build/`、`dist/out/` 等生成物不入库。
- **非项目文件**：临时测试文档、截图、笔记、一次性脚本、下载/解压内容、备份，一律放 `C:\Users\20823\Desktop\Man本地文件\`（大文件放 `Man大文件`）；**不要往项目目录加无关紧要的东西**。
- **不下载 LLVM**：依赖已安装的 Man 语言 full 包（含私有 LLVM/LLD）；运行 `环境准备\检查环境.ps1` 检查 `lanc`。
- 本仓库不需要大文件下载脚本；需要编译器时先装 Man，找不到 `lanc` 就停下报告。
## 🧠 编译器主从（D55）

- **主力/官方编译器 = stage0**：Man 语言 `lanc`（Rust `crates/`）；本项目的构建、编辑器、发布只认它。
- **自编译 = 秀肌肉/验证**：Man 写的 bootstrap 编译器只用于证明 Man 能自编译、固定点一致、暴露语言缺陷；**不得替换 `lanc`、不得作为默认**，产物不入库。
- 新关键字/特性先由 Man 语言 stage0 提供；本项目不自行改编译器。
- **规则同步**：改完本文件立即运行 `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\同步AI规则.ps1`。
## 硬规则

1. **最终实现语言是 Man。** Rust 只允许放 `prototype/` 或平台薄绑定（host backend 的 OS 调用），且必须在交付说明列出、在 U2/E5 前替换或明确为可替换 shim；**不得把 Rust 当最终 UI 核心**。
2. **源码边界**：只改本目录。不要写 `Man语言开发/`、`Man编辑器开发/`、`Pure系统开发/`、`Man编辑器开发\设计文档/`、`Man语言开发\设计文档/`。
3. **跨平台**：Windows x86_64/arm64、Linux x86_64/aarch64（macOS 不做）；平台差异集中在 `backend/`（host backend），控件/布局/主题跨平台一致。
4. **UI 库不绑定编译器**：不 import 编译器 crate、不读 AST；需要语言智能时由调用方（编辑器）通过 LSP/CLI 提供。
5. **只依赖发布物**：依赖 `lanc` 工具链与 Man 标准库（版本 pin）；应用/编辑器通过本仓库发布包（semver）使用应用 UI 库；**系统 UI 使用系统 UI 仓库的发布包，不依赖本仓库**。
6. **不复制源码**：不用 submodule/junction/`../` 路径依赖另一个产品。
7. **缺能力就停**：Man 缺 String/Vec/Result/?/dyn/闭包等（L8/L9）时，登记到语言路径（`Man语言开发\设计文档/19` 章 OQ），不要换语言绕过。

## 职责范围（应用 UI 库 U1/U2）

- **本仓库只负责应用开发 UI 库**：控件、布局、主题、文本渲染、输入/键盘/IME、剪贴板、拖放、DPI 缩放、字体回退、无障碍语义注入点。
- host backend：应用 UI 的窗口/输入/渲染/DPI/fontconfig 等 OS 集成；Windows 与 Linux 两套实现。
- 不负责：编辑器功能（项目/索引/LSP 客户端）、**系统 UI/桌面壳/合成器（U0/U3/U4 的系统部分，另开仓库）**、构建工具链。
- 对外接口：稳定本库发布包 API + 平台 backend 抽象；semver 版本化，破坏性变更需主版本。

## 开工前

```powershell
Get-Location
# 必须是 C:\Users\20823\Desktop\Man应用ui库
```

- 读 `Man语言开发\设计文档\README.md` 与 13 章（运行时/标准库）、17 章（U1/U2 时序）；
- 读 `Pure系统开发\设计文档\系统设计路径.md` §0.2 四产品边界、§9.1 U 轨道；
- 确认 `lanc` 版本；确认依赖的 Man 标准库版本。

## 交付说明

- 哪些文件是 Man；
- 哪些是 `prototype/` / platform shim 例外；
- 依赖的 `lanc` 版本；
- 应用/编辑器如何消费（发布包 semver）；系统 UI 另仓，不在本仓库交付；
- U1/U2 验收证据（跨平台、输入法/DPI、控件截图）。
