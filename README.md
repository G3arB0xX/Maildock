# Maildock

[![SPDX: GPL-3.0-or-later](https://img.shields.io/badge/SPDX-GPL--3.0--or--later-blue.svg)](LICENSE)

Lightweight, portable-first, cross-platform (Linux + Windows) email workstation unifying isolated Multi-WebView containers (ProtonMail, Tuta, AtomicMail, custom Webmail) and a pure-Rust asynchronous IMAP/SMTP + OpenPGP workspace -- reusing host WebKitGTK / WebView2 with zero bundled Chromium or Gecko.

English | [简体中文](README.zh-CN.md)

## Quick start

```bash
# Run headless background daemon / unified CLI & TUI
./maildock-headless --data-dir ./data --daemon

# Or launch the primary NSH desktop shell (place portable.flag beside the binary for ./data)
./Maildock

# Standalone TUI / CLI client over UDS / Named Pipe IPC
./maildock-tui
```

## Features

- **Primary NSH Desktop Shell (`apps/maildock-nsh`)**: Native Shell (GTK4 / WebKitGTK 6 on Linux, WebView2 on Windows) with in-process Rust `maildock-nshm` bridge, on-demand WebView lifecycle (0 idle WebViews after cold sync; waking strictly on FCM push, Refresh, load-more, uncached body open, or compose/mutate), and native UA + telemetry/promo blocking
- **Strict Per-Account Isolation**: Unconditional per-account `data_directory`, cache/XDG dirs, HTTP/TLS pools, OAuth state, FCM credentials, and jittered timing -- zero cross-account visibility, correlation, or profiling
- **Pure-Rust IMAP / SMTP / OpenPGP**: Asynchronous `async-imap` + `tokio-rustls` + `lettre` + `oauth2` PKCE, official Gmail REST v1 & Microsoft Graph Mail v1.0, and pure-Rust `rpgp` (RFC 3156) without external `gpg` CLI
- **Split-Process Architecture**:
  - `maildock-daemon`: 24/7 headless background service owning vault lock state, IMAP `IDLE`, tray notifications, and peer-authenticated UDS (`0600`) / Named Pipe IPC (closing the GUI frees 100% of WebView RAM)
  - `maildock-tui`: Terminal UI (`ratatui`) and scriptable CLI for headless Linux servers
  - `apps/maildock-nsh` + `ext/maildock-nshm`: Primary NSH desktop shell (`ext/maildock-nshm` excluded from root Cargo workspace so server builds never pull GTK/WebKit; legacy Tauri v2 shell archived under `archive/tauri/`)
- **Unified Mail Workspace**: Built-in Rich-Text Composer (`multipart/alternative` + HTML sanitizer), Unified View (`All / Unread / Read / Sent / Drafts / Spam / Trash`), Federated Server Search, Filter & Sort, Frequent Contacts, and provider-specific actions (e.g. AtomicMail aliases / HME)
- **Security & Privacy Lock**: Optional Argon2id + XChaCha20-Poly1305 encrypted vault (`MDVLT001`), in-app PIN, Soft/Hard lock (`Default` | `Service24x7`) with notification privacy clamping, and restrained local archive (`Disabled` by default)
- **Network Proxy & Logging**: Software-level proxy (`System` | `Direct` | `Custom` HTTP/HTTPS/SOCKS5) and runtime-adjustable log levels (`error` / `warn` / `info`, `warn` by default)
- **FCM MCS Push (Default-On with 1-Click Opt-Out)**: Enabled by default for background push wakeup with a startup risk-disclosure banner (Google `mtalk.google.com:5228` metadata exposure, E2EE payloads via `ece` RFC 8291) offering 1-click disable in the banner or **Settings > Push & Keep-Alive**

## Portable & Isolated Storage

Maildock supports arbitrary isolated storage backends -- including encrypted volumes (LUKS, VeraCrypt, gocryptfs, BitLocker), removable media, and OS sandboxes -- without hardcoding mount paths or volume tools. Data directory resolution precedence:

1. `--data-dir <path>`
2. `MAILDOCK_DATA_DIR` environment variable
3. `<exe_dir>/data` when `portable.flag` exists or the executable stem contains `portable`
4. Standard OS config/data path (`$XDG_CONFIG_HOME/maildock` / `%APPDATA%\maildock`)

WebView disk caches and ephemeral mail spills default to host `/tmp` (`0700`) or `%TEMP%` (or can be pinned explicitly via `MAILDOCK_CACHE_DIR` / `MAILDOCK_TEMP_DIR`) to avoid unnecessary writes on encrypted volumes or isolated storage roots.

## Documentation

| Document | Description |
| --- | --- |
| [docs/agent/architecture.md](docs/agent/architecture.md) | Tiered workspace DAG & IPC architecture |
| [docs/agent/security_model.md](docs/agent/security_model.md) | Vault encryption, lock modes, and WebView boundaries |
| [docs/agent/ui_design_system.md](docs/agent/ui_design_system.md) | Material 3 OKLCH tokens, layout & typography rules |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Third-party dependency notices |
| [AGENTS.md](AGENTS.md) | Maintainer & agent constraints |

## Build & test

```bash
# Repository hygiene & dependency DAG checks
python3 tools/verify_repo_hygiene.py
python3 tools/check_dependency_cycles.py

# Pure-Rust workspace (headless daemon + TUI + core + maildock-headless)
cargo test --workspace

# Primary NSH desktop native module & UI shell
cargo test --manifest-path ext/maildock-nshm/Cargo.toml
nsh check apps/maildock-nsh
nsh build apps/maildock-nsh
nsh test apps/maildock-nsh
```

Packaging definitions live under [`packaging/linux`](packaging/linux), [`packaging/windows`](packaging/windows), and [`.github/workflows`](.github/workflows). The legacy Tauri v2 shell is archived under [`archive/tauri`](archive/tauri).

## License

SPDX: `GPL-3.0-or-later`

Licensed under the GNU General Public License v3.0 or later ([LICENSE](LICENSE) | [COPYING](COPYING) | [LICENSES/GPL-3.0-or-later.txt](LICENSES/GPL-3.0-or-later.txt)). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for third-party attributions.
