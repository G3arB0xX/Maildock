# Maildock Engineering Roadmap: Native Shell (`nsh`) Migration

Maildock keeps its web frontend intentionally decoupled from Tauri runtime bindings so future migration to Native Shell (`nsh`) replaces only the shell presentation host and removes the GUI-to-daemon IPC layer without rewriting the core mail or security engines. Migration is strictly **milestone- and maturity-gated** rather than tied to calendar dates.

## 1. Current Decoupled Architecture

Maildock enforces a strict acyclic tier DAG across Rust and TypeScript:

1. **Tier 0: `crates/maildock-core`**: Pure-Rust domain library (`config`, `vault`, `auth`, `mail`, `pgp`, `push`, `keepalive`, `notify`, `fusion`, `ipc_proto`) with zero GTK, WebKitGTK, WebView2, or Tauri dependencies. Owns `UnifiedMailAction`, `WebmailFusionMode`, `UnifiedProviderFamily`, `UnifiedBackendMode`, `UnifiedAccountDescriptor`, `WebmailCompanionConfig`, `WebmailMailboxSnapshot`, `PendingWebmailAction`, `FUSION_EXCLUDED_HOSTS`, `FUSION_EXCLUDED_PATH_PREFIXES`, and `ProviderFusionSpec`.
2. **Tier 1: Headless Services & Clients (`crates/maildock-daemon`, `crates/maildock-tui`, `crates/maildock-headless`)**: Always-on daemon over UDS (`0600`) / Windows Named Pipe, ratatui TUI + clap CLI client, and unified headless binary with zero GUI dependencies.
   - `crates/maildock-daemon/src/webmail_router.rs` (`WebmailRouter`) unifies `AccountKind::Webmail` (Proton, Tuta, Atomic, Gmail, Outlook, Custom) with standard IMAP/SMTP through a 3-tier execution strategy: Official OAuth2 REST, Companion IMAP/SMTP (`settings.webmail_companions`, including Proton Bridge loopback), and Fused Local Bridge (`WebmailSyncSnapshot` + bounded `PendingWebmailAction` queue).
   - `crates/maildock-tui/src/theme.rs` (`TuiSemanticPalette`) shares the same `--md-*` Light/Dark semantic color roles, density modes (`Compact` / `Comfortable`), provider badges (`GMAIL`, `OUTLK`, `PROTN`, `TUTA`, `ATOMC`, `MAIL`), and privacy redaction rules as the Desktop frontend, following `nsh-design-guides` so Desktop and TUI converge on one design system.
3. **Tier 2: Decoupled Frontend Foundations (`src/lib/`)**:
   - `src/lib/theme-tokens.ts`: Zero `@tauri-apps/*` imports; exports framework-agnostic `SemanticThemeRoles`, `MotionTokens` (`MOTION_TOKENS`), 12-step Radix OKLCH token derivation, and canonical `--md-*` CSS tokens alongside backward-compatible `--maildock-*` aliases.
   - `src/lib/mailActions.ts`: Zero `@tauri-apps/*`, `stores/`, or `components/` imports; defines `WebmailFusionMode`, `UnifiedMailAction`, `resolveEffectiveFusionMode`, and cross-mode capability descriptors (`Compose`, `Search`, `Refresh`, `ReturnInbox`, `ToggleFusionMode`).
   - `src/lib/ipc/`: Typed boundary (`types.ts`, `mappers.ts`, `client.ts`, `mock.ts`) isolating all Tauri `invoke` / event subscriptions behind `isTauriRuntime()` and deterministic in-memory mocks.
4. **Tier 2: Thin Desktop Shell (`src-tauri/`)**: Excluded from the root `Cargo.toml` workspace; hosts `Window::add_child` WebView isolation (`gtk::Overlay` on Linux, WebView2 on Windows) and `ThemeBridge` + 3-tier heuristic webmail fusion (`core-bridge.js`).

## 2. Native Shell (`nsh`) Maturity Entry Gates & Stage 3 WebView Parity (`nsh 0.7.1`)

Migration from the Tauri v2 shell (`src-tauri/`) to `nsh` retires `src-tauri/` only after **all** of the following technical entry gates are satisfied:

1. **Isolated Multi-Surface Web Storage & Proxy Parity (Verified against `nsh 0.7.1`)**:
   - Native Shell web surfaces must support per-account isolated cookie/storage `data_directory` and `/tmp` (`0700`) / `%TEMP%` cache routing with zero cross-account session leakage.
   - Per-account proxy routing, custom TLS/session isolation, and auth/SSO/CAPTCHA exclusion parity (`FUSION_EXCLUDED_HOSTS` / `FUSION_EXCLUDED_PATH_PREFIXES`) must be verifiable without weakening `remote-webview` least-privilege boundaries.
   - **Exact `nsh 0.7.1` Stage 3 Blocking Parity Matrix (`WebViewHostProps` / `DesktopWebViewHostProps` / `WebViewModule`)**:

| Gap ID | Requirement | `nsh 0.7.1` Status | Implemented Practical Workaround | Remaining Upstream NSH Gap |
|---|---|---|---|---|
| `G1` | Anti-telemetry, anti-cross-account risk linking & anti-profiling | Mitigated (Production-Usable) | HKDF-SHA256 stable per-account `fp_seed` (`vault.bin` `device_fingerprint_salt` + rotatable `fp_epoch`), origin-collision-aware `incognito` (`false` for unique origins, `true` for same-origin collisions / ephemeral override), and two-tier pre-content telemetry/fingerprint shield (`webviewShield.ts`) | Native per-WebView persistent `dataDirectory` / `partitionId` and `/tmp` (`0700`) cache routing for same-origin multi-account Raw sessions |
| `G2` | Per-account SOCKS5/HTTP proxy & TLS isolation | Mitigated (Rust Enforced + UI Guardrail) | Per-account `AccountConfig.proxy` + zeroized `VaultStore` credentials enforced across IMAP/SMTP, Companion, OAuth2 REST, and FCM; loopback CONNECT relay in `ext/maildock-nshm`; fail-closed Raw WebView Proxy Boundary Warning | Native `proxyUrl?: string` prop on `WebViewHostProps` routing visible WebView traffic through Maildock's loopback CONNECT tunnel |
| `G3` | Headless Option A offscreen transport & subresource stripping | Mitigated (Layered Offscreen Bridge) | Clean in-bounds layered offscreen `<WebView>` (`position: "absolute"`, `zIndex: -1`, `visibility: "hidden"`, `pointerEvents: "none"`) kept warm while unlocked (bounded pool, unmount on lock/hibernate), plus `fetch`/XHR/DOM snapshot interceptor -> `WebmailSyncSnapshot` and `evaluate()` action drain | Native URI subresource filter hook (network-layer image/font/telemetry short-circuit) and compositor paint-suspension API |
| `G4` | Multi-origin SSO/IdP/CAPTCHA redirects & `onNewWindow` | Mitigated (Static Allowlist + Nav Shim) | Curated `nsh.json` `capabilities.webview.hosts` covering Proton/Tuta/Atomic/Google/Microsoft SSO & CAPTCHA CDNs, in-view `window.open` / `a[target="_blank"]` rewrite, `mailto:` / validated external link routing, Back/Forward nav bar, and System Browser fallback | Runtime multi-origin allowlist (`allowOrigins?: string[]`) and native `onNewWindow` navigation policy callback |
| `G5` | Linux build-host `webkitgtk-6.0-dev` availability | Resolved on Build Host | Verified `webkitgtk-6.0` + `rpmbuild` on build host; runtime retains `WebView.available()` parity fallback with 1-click switch to `Fused` | Optional prebuilt/bundled WebKit runtime or non-fatal WebView backend detection across minimal Linux distros |
| `G6` | Rich HTML email reader & rich/Markdown composer | Implemented (Native NSH Components) | Pure-TS `htmlSanitizer.ts` + native `<TextView html={...} selectable links="report" onLinkPress renderImage />` (`Rich` \| `Plain` + opt-in `Load Remote Images`) and `<RichEditor>` (`starterKit` + `markdown` `RichMarkdownOptions`) with M3 tonal toolbar | Optional sandboxed CSS-layout email renderer for complex multi-column marketing newsletters beyond reader-safe semantic HTML |

   - `src-tauri/` remains maintained alongside `apps/maildock-nsh/` until upstream NSH lands the remaining native WebView primitives (`partitionId`/`dataDirectory`, `proxyUrl`, URI request filter, and `onNewWindow`), while `apps/maildock-nsh/` already delivers daily-usable `G1`-`G6` parity through the documented workarounds below.

### G1-G6 Practical Workarounds, Trade-offs & Upstream NSH Evolution

Each `nsh 0.7.1` gap has an intentional engineering workaround with explicit security and UX trade-offs so Maildock does not wait passively on upstream shell features while never silently weakening privacy boundaries:

1. **`G1` -- Stable HKDF Pseudonymous Identity & Origin-Collision `incognito`**:
   - **Workaround**: Rather than forcing `incognito={true}` on every WebView (which discards trusted-device `HttpOnly` 2FA cookies and triggers "unrecognized device" risk alerts on every restart), Maildock stores a 32-byte `device_fingerprint_salt` inside encrypted `vault.bin` and derives a deterministic per-account 64-bit `fp_seed` via `HKDF-SHA256(salt, "maildock-fp-v1:<account_id>:<fp_epoch>")`. Single-origin accounts keep `incognito={false}` for trusted-device continuity, while same-origin multi-account collisions or explicit ephemeral overrides mount `incognito={true}` with epoch-keyed remounting. A two-tier pre-content shield (`webviewShield.ts`) blocks third-party analytics/beacons everywhere while leaving auth/CAPTCHA pages untouched and applying deterministic per-account Canvas/Audio/WebGL perturbation only on authenticated webmail views.
   - **Trade-offs**: Eliminates login churn and cross-account fingerprint linking for distinct-origin accounts. However, running two accounts on the exact same webmail origin in `Raw` mode simultaneously still falls back to ephemeral `incognito={true}` sessions (requiring re-login after restart), and JS-level fingerprint perturbation cannot mask transport-level TLS/JA3 signatures.
   - **Upstream NSH Target**: Add `dataDirectory?: string` / `partitionId?: string` and `cacheDirectory?: string` (`0700` temp routing) to `WebViewHostProps` so every account gets isolated persistent WebKit/WebView2 website data stores without session bleed or ephemeral login loss.

2. **`G2` -- Rust Per-Account Proxy Enforcement & Visible WebView Boundary Guardrail**:
   - **Workaround**: `AccountConfig.proxy` and zeroized per-account `ProxyCredentials` in `VaultStore` enforce per-account proxy routing across all Rust transports (IMAP, SMTP, Companion Bridge, Gmail/Graph REST, OAuth2 PKCE, FCM). `ext/maildock-nshm` also exposes a loopback HTTP CONNECT relay (`start_account_proxy_bridge`) built on `spawn_local_connect_proxy` so credentials never cross into WebKit. Because NSH `0.7.1` `<WebView>` lacks a per-view proxy prop, `Raw` mode displays a fail-closed **Proxy Boundary Warning** whenever an account's resolved proxy differs from the OS network and requires explicit confirmation before mounting.
   - **Trade-offs**: Guarantees strict exit-IP isolation for all `Fused` and native Rust transports and prevents accidental IP leakage in `Raw` mode. Visible `Raw` WebViews still inherit the OS/process network proxy until NSH exposes per-WebView proxy routing.
   - **Upstream NSH Target**: Add `proxyUrl?: string` (accepting `http://127.0.0.1:<port>` loopback CONNECT bridges) and `noProxy?: string[]` to `WebViewHostProps`, wired to WebKitGTK `NetworkProxySettings` and WebView2 `--proxy-server` / environment options.

3. **`G3` -- In-Bounds Layered Offscreen `<WebView>` & `fetch`/XHR/DOM Snapshot Bridge**:
   - **Workaround**: Instead of offscreen coordinate hacks (`-9999px`) or aggressive 60-second teardown loops that break live E2EE sessions, `HiddenTransportHost` mounts inside the root workspace container with `position: "absolute"`, `zIndex: -1`, `visibility: "hidden"`, and `pointerEvents: "none"`. It stays warm while the vault is unlocked (bounded by `TransportPoolConfig.max_active_contexts`) and unmounts immediately on Vault Lock, App Shutdown, or manual Hibernate. Pre-content injection strips remote images/fonts/animations and clones `fetch`/`XMLHttpRequest` responses (with debounced semantic DOM fallback) into `WebmailMailboxSnapshot`, while `evaluate()` drains `PendingWebmailAction` mutations.
   - **Trade-offs**: Gives the hidden WebView realistic viewport metrics without layout overflow or pointer interference and preserves genuine browser E2EE/SRP state. Because stripping happens in JS/DOM rather than WebKit's network layer, initial subresource requests may still touch the renderer before cancellation, and WebKit may still allocate backing buffers for hidden views.
   - **Upstream NSH Target**: Add native URI request interception (`onBeforeRequest` / `blockResourceTypes: ("image" | "font" | "media" | "stylesheet")[]`) and a compositor `suspendPaint?: boolean` / headless WebView surface mode so Option A transports consume minimal RAM and zero GPU compositing work.

4. **`G4` -- Curated `nsh.json` SSO/CAPTCHA Allowlist & In-View Navigation Shim**:
   - **Workaround**: `apps/maildock-nsh/nsh.json` statically enumerates `capabilities.webview.hosts` for major webmail providers, OAuth/SSO identity hosts, and reCAPTCHA/hCaptcha/Turnstile/Arkose origins while keeping `runtimeOrigin: true` for custom/self-hosted origins. A lightweight navigation shim rewrites `window.open` and `a[target="_blank"]` to in-place navigation for allowlisted hosts, routes `mailto:` to `ComposeModal`, and forwards validated external `https:`/`http:` links to the OS browser alongside Back/Forward/Reload controls and a 1-click System Browser fallback.
   - **Trade-offs**: Handles standard consumer SSO and CAPTCHA flows cleanly without broken popups. Arbitrary unlisted enterprise SAML/Okta/ADFS IdP domains still require the System Browser fallback or adding the IdP host to `nsh.json`.
   - **Upstream NSH Target**: Support `allowOrigins?: string[]` (multi-origin runtime allowlist) and a native `onNewWindow?: (req) => "in_place" | "external" | "deny"` handler on `WebViewHostProps`.

5. **`G5` -- Linux WebKitGTK Host Dependency & Graceful Runtime Fallback**:
   - **Workaround**: Build environments install `webkitgtk-6.0-dev` (verified alongside `rpmbuild` for Linux packaging), while runtime code checks `WebView.available()` and `WebView.evaluateAvailable()` before mounting any WebView, falling back cleanly to native `Fused` mode with diagnostic guidance if the host lacks WebKitGTK 6.
   - **Trade-offs**: Prevents crashes on minimal headless or non-WebKit desktops, though `Raw` Webmail and Option A hidden WebView transports remain unavailable until `webkitgtk-6.0` is installed on the host.
   - **Upstream NSH Target**: Provide clear diagnostic reason codes in `WebView.available()` and support runtime dynamic loading / graceful backend negotiation across Linux distributions.

6. **`G6` -- Native `<TextView>` Sanitized HTML Reader & `<RichEditor>` Markdown Composer**:
   - **Workaround**: `htmlSanitizer.ts` strips active tags (`<script>`, `<style>`, `<iframe>`, `<object>`, `<embed>`, `<form>`, `<meta>`, `<link>`, `<base>`), inline `on*` handlers, dangerous URI schemes, and `1x1`/`display:none` tracking pixels before passing markup to NSH's native `<TextView html={...} selectable links="report" onLinkPress renderImage />`. Remote images stay blocked by default behind a per-message `Load Remote Images` toggle and a defense-in-depth `renderImage` gate, with `Rich` | `Plain` switching. `ComposeModal` uses NSH's native `<RichEditor>` (`createRichEditor` + `starterKit()` + `markdown({ blockRules, inlineRules, paste, copyAsMarkdown })`) with an M3 tonal formatting toolbar and dual `body_text` + sanitized `body_html` serialization.
   - **Trade-offs**: Delivers fast, theme-native, zero-WebView reading and writing with strong XSS and tracker immunity. Complex table-driven marketing newsletters relying on full CSS Flexbox/Grid/media queries simplify to semantic reader layout (users can switch to `Plain` or `Raw` webmail if exact marketing layout is needed).
   - **Upstream NSH Target**: Expand `<TextView>` HTML table/alignment fidelity and inline CSS color/spacing subsets (still without scripts or untrusted remote fetches) so complex newsletters render closer to full HTML without requiring an embedded browser engine.
2. **Linux Wayland IME, System Tray & Packaging Parity**:
   - Reliable Wayland IME composition, keyboard shortcut handling, and window/overlay Z-order coordination on Fedora/GNOME/wlroots compositors.
   - Native StatusNotifier / AppIndicator tray parity matching `should_minimize_to_tray_with`.
   - Reproducible single-pipeline packaging across `.AppImage`, `.deb`, `.rpm`, `.tar.gz`, Windows portable `.exe`, and Windows installer `.exe`, preserving `--data-dir`, `MAILDOCK_DATA_DIR`, and `portable.flag` behavior.
3. **`nshm` Mixed TSX + Rust Stability**:
   - Stable `nsh init --template mixed` and `#[native_module]` (`nshm`) ABI across desktop and TUI targets, supporting async Tokio tasks and direct in-memory calls to `maildock-core` and mail/sync supervisors from `ext/maildock-nshm` without blocking the UI thread or leaking secrets across the QuickJS boundary.

## 3. Direct In-Process Migration Plan (No Intermediate IPC+NSH Stage)

Maildock skips any intermediate "daemon IPC + NSH frontend" stage and moves directly to an in-process `#[native_module]` architecture for the desktop GUI:

### Stage 1: `ext/maildock-nshm` In-Process Native Bridge Crate (Completed)

- Implemented `DaemonState::execute_in_process` in `crates/maildock-daemon/src/ipc_server.rs` (shared by `handle_request`) enforcing `LockGuard::require_ipc_allowed` in-memory with zero UDS/Named Pipe framing or session token files across all 69 `IpcCommand` operations.
- Implemented standalone `[workspace]` crate `ext/maildock-nshm` (`#[native_module("maildock-nshm")]`) bridging a dedicated 2-thread Tokio runtime via `tokio::sync::oneshot` channels (`MaildockEngine` + `MaildockNative` including `redact_text` and `system_locale`) with `PortableCleanupGuard` on `shutdown` and `Drop`, without blocking the NSH engine thread or leaking secrets across QuickJS.

### Stage 2: `nsh/base` UI Layer & Native Mail Workspace (Completed -- U23 Feature Parity)

- Created `apps/maildock-nsh` (`DESIGN.md`, `nsh.json`, M3 borderless tonal `src/ui/` controls over `nsh/base`, Radix-12 OKLCH Light/Dark + 7 accent presets + custom hex in `src/theme/tokens.ts`, `MOTION_TOKENS` + `reduceMotion()` parity, `Canvas` + `Path2D` Lucide `Icon`, and reactive `signal`/`computed` store in `src/store/maildockStore.ts`).
- Implemented full U23 feature parity across `apps/maildock-nsh/src/lib/` (`i18n.ts` bilingual EN/ZH, `redact.ts` Developer Privacy Mask, `providerPresets.ts`, `desktopRuntime.ts` wrapping `Tray`, `Notifications`, `Clipboard` auto-clear, `UrlScheme` `mailto:`, and `Picker` PGP `.asc` key import) and `apps/maildock-nsh/src/pages/`: `LockScreen`, `AccountRail`, `TopBar`, `CommandPalette` (`Ctrl+K`), 5-tab `SettingsDialog` (`?` `HelpDisclosure`), `AccountWizard` (`OAuth2 PKCE` + domain presets + aliases), `ComposeModal` (`Reply`/`ReplyAll`/`Forward` + frequent contacts + OpenPGP sign/encrypt), virtualized 3-pane `MailWorkspace` (`<List>` with zero per-cell signals, Unified/Focused/Other views, federated search, pure-Rust OpenPGP verify/decrypt), `WebmailSurface`, `WebviewInspectorModal`, root `App.tsx`, and headless `nsh/test` coverage in `App.test.tsx`.

### Stage 3: Webmail Surface Cutover & IPC Removal (In Progress -- Gated on `G1`-`G6`)

- `apps/maildock-nsh` runs Option A `Fused` mode by default over in-process `WebmailRouter` + `TransportPool` (`GetTransportPoolStatus` / `SetWebmailTransportMode`), and provides `Raw` `<WebView incognito allowOrigin>` with `FUSION_EXCLUDED_HOSTS` protection plus `WebView.available()` parity diagnostics (`G1`-`G6`).
- Retire `src-tauri/` and the GUI-side IPC transport dependency once upstream NSH closes `G1`-`G5` (and any required rich HTML rendering parity under `G6`) and achieves full regression parity across security isolation, heuristic webmail fusion, live `Fused <-> Raw` switching, hibernation, and all Linux/Windows release package formats, while retaining `maildock-headless` for standalone TUI/CLI/server deployments.

## 4. Future Milestone: Headless Transport-First Webmail Engine

After the direct NSH in-process cutover stabilizes, replace visible full-DOM Webmail rendering and DOM extraction with a transport-first engine feeding Maildock's native 3-pane UI directly:

1. **Primary Direction -- Option A: Hidden / No-Paint WebView Auth + Crypto + Fetch Transport (E2EE & Strict Anti-Bot Providers)**:
   - Lock **Option A** as Maildock's primary long-term Webmail transport architecture: run an offscreen, no-paint WebView solely for login, SRP/OpenPGP client-side cryptography, and authenticated in-context `fetch` calls.
   - Preserve 100% genuine WebView TLS, JavaScript, SRP, and E2EE fingerprints while eliminating UI painting, layout cost, CSS overrides, and DOM scraping, streaming structured mailbox state directly to Maildock's native UI.
   - Apply three footprint-reduction strategies without altering the genuine browser fingerprint:
     - **Resource & paint stripping**: intercept and short-circuit images, fonts, media, non-essential stylesheets, and telemetry, and suspend offscreen GPU compositing/paint, while keeping same-origin JS, WebCrypto/Wasm, Cookies/IndexedDB, TLS/HTTP2, and `navigator` fingerprints untouched.
     - **On-demand wake + aggressive hibernation**: keep Maildock's Rust core as the always-on layer and spin down idle hidden WebViews immediately after sync/send completion (zero idle renderer RAM).
     - **Bounded transport pool**: cap concurrent active hidden WebView contexts to 1-2 rotating slots across accounts.
2. **Secondary Fallback -- Option B: WebView-Assisted Login + Browser-Fingerprint Rust HTTP/TLS Transport (Non-E2EE Providers)**:
   - Use an ephemeral WebView (or OAuth2 PKCE) strictly to obtain initial session cookies/tokens when required, then hand off ongoing sync and mail actions to a browser-fingerprint Rust HTTP/TLS transport inside `maildock-core` / sync supervisors without keeping a resident WebView instance alive.

## 5. Planned Licensing

- **Planned Project License: GPLv3** (`GPL-3.0-or-later`), ensuring strong copyleft alignment and license compatibility with GPLv3 open-source mail cryptography and SRP reference implementations (such as Proton and Tuta).
