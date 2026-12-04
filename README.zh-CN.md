# Maildock

[![SPDX: GPL-3.0-or-later](https://img.shields.io/badge/SPDX-GPL--3.0--or--later-blue.svg)](LICENSE)

轻量、便携优先的跨平台（Linux + Windows）聚合邮件工作站：将隔离的多 WebView 网页邮箱容器（ProtonMail、Tuta、AtomicMail、自定义 Webmail）与纯 Rust 异步 IMAP/SMTP + OpenPGP 工作区合二为一，直接复用宿主系统的 WebKitGTK / WebView2，不捆绑 Chromium 或 Gecko 内核。

[English](README.md) | 简体中文

## 快速开始

```bash
# 启动无头后台守护进程 / 一体化 CLI 与 TUI
./maildock-headless --data-dir ./data --daemon

# 或直接运行主桌面端 NSH 外壳（在可执行文件旁放置空文件 portable.flag 可启用 ./data）
./Maildock

# 通过 UDS / 命名管道连接后台的 TUI / CLI 客户端
./maildock-tui
```

## 功能概览

- **NSH 主桌面端（`apps/maildock-nsh`）**：基于 Native Shell（Linux GTK4 / WebKitGTK 6、Windows WebView2）与进程内 Rust `maildock-nshm` 桥接，支持按需 WebView 生命周期（冷同步后保持 0 空闲 WebView，仅在 FCM 推送、手动刷新、加载更多、未缓存正文打开或写信/状态变更时唤醒）及遥测/推广脚本拦截
- **严格按账号隔离**：每个账号独立隔离 `data_directory`、缓存与 XDG 目录、HTTP/TLS 连接池、OAuth 状态、FCM 凭据及抖动调度时序 -- 彼此不可读取、不知悉对方存在，杜绝跨账号关联与用户画像
- **纯 Rust IMAP / SMTP / OpenPGP**：基于 `async-imap` + `tokio-rustls` + `lettre` + `oauth2` PKCE、Gmail REST v1 与 Microsoft Graph Mail v1.0 官方接口，以及不依赖外部 `gpg` CLI 的纯 Rust `rpgp`（RFC 3156）
- **前后端分离架构**：
  - `maildock-daemon`：7x24 无头后台服务，统一管理保险库锁状态、IMAP `IDLE`、托盘通知及同用户鉴权 UDS（`0600`）/ 命名管道 IPC（关闭界面即可释放 100% 浏览器引擎内存）
  - `maildock-tui`：基于 `ratatui` 的终端界面与可脚本化 CLI，适用于无图形环境的 Linux 服务器
  - `apps/maildock-nsh` + `ext/maildock-nshm`：主 NSH 桌面外壳（`ext/maildock-nshm` 从根 `Cargo.toml` workspace 排除，确保服务端构建零 GTK/WebKit 依赖；原 Tauri v2 外壳已归档至 `archive/tauri/`）
- **统一邮件工作区**：内置富文本写信器（`multipart/alternative` + HTML 净化）、全部邮件聚合视图（全部/未读/已读/已发/草稿/垃圾/回收站）、跨账号服务端联合搜索、筛选与排序、常用联系人，以及各提供商专属功能（如 AtomicMail 多别名 / HME）
- **安全与隐私锁定**：可选 Argon2id + XChaCha20-Poly1305 加密保险库（`MDVLT001`）、应用内 PIN、双模式锁定（`Default` | `Service24x7`，支持软/硬锁与通知隐私脱敏）及默认关闭的克制型本地加密缓存
- **软件级代理与分级日志**：支持跟随系统 / 直连 / 自定义 HTTP/HTTPS/SOCKS5 代理，以及运行时可调日志等级（`错误` / `警告` / `信息`，默认 `警告`）
- **FCM MCS 实时推送（默认开启 + 一键关闭）**：初始化默认启用后台推送唤醒，并在启动横幅及 **设置 > 通知与保活** 中明确披露连接 `mtalk.google.com:5228` 的元数据暴露风险，支持一键禁用（邮件载荷保持端到端加密 `ece` RFC 8291）

## 便携与隔离存储

Maildock 兼容任意隔离存储方案 -- 包括加密卷（LUKS、VeraCrypt、gocryptfs、BitLocker）、移动介质或操作系统沙箱 -- 不写死特定挂载路径或工具。数据目录解析优先级：

1. `--data-dir <path>` 命令行参数
2. `MAILDOCK_DATA_DIR` 环境变量
3. 同级目录存在 `portable.flag` 或可执行文件名包含 `portable` 时使用 `<exe_dir>/data`
4. 系统标准配置/数据目录（`$XDG_CONFIG_HOME/maildock` / `%APPDATA%\maildock`）

所有 WebView 磁盘缓存与临时邮件溢出文件默认重定向至宿主 `/tmp`（`0700`）或 `%TEMP%`（亦可通过 `MAILDOCK_CACHE_DIR` / `MAILDOCK_TEMP_DIR` 显式指定），避免在加密卷或隔离存储根目录产生不必要写入。

## 文档

| 文档 | 说明 |
| --- | --- |
| [docs/agent/architecture.md](docs/agent/architecture.md) | 分层 Workspace DAG 与 IPC 架构 |
| [docs/agent/security_model.md](docs/agent/security_model.md) | 保险库加密、锁定模式与 WebView 边界 |
| [docs/agent/ui_design_system.md](docs/agent/ui_design_system.md) | Material 3 OKLCH 色板、布局与排版规范 |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 第三方依赖声明 |
| [AGENTS.md](AGENTS.md) | 维护者与 Agent 约束 |

## 构建与测试

```bash
# 仓库卫生与依赖 DAG 检查
python3 tools/verify_repo_hygiene.py
python3 tools/check_dependency_cycles.py

# 纯 Rust 工作区（无头守护进程 + TUI + 核心库 + maildock-headless）
cargo test --workspace

# 主 NSH 桌面原生模块与前端外壳检查
cargo test --manifest-path ext/maildock-nshm/Cargo.toml
nsh check apps/maildock-nsh
nsh build apps/maildock-nsh
nsh test apps/maildock-nsh
```

打包配置位于 [`packaging/linux`](packaging/linux)、[`packaging/windows`](packaging/windows) 与 [`.github/workflows`](.github/workflows)。原 Tauri v2 外壳归档于 [`archive/tauri`](archive/tauri)。

## 许可证

SPDX：`GPL-3.0-or-later`

本项目采用 GNU General Public License v3.0 or later 许可（详见 [LICENSE](LICENSE) | [COPYING](COPYING) | [LICENSES/GPL-3.0-or-later.txt](LICENSES/GPL-3.0-or-later.txt)）。第三方依赖声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
