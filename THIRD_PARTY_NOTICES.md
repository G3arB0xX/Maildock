# Third-Party Notices & Attributions

Maildock itself is licensed under the GNU General Public License v3.0 or later (`GPL-3.0-or-later`; see [LICENSE](LICENSE), [COPYING](COPYING), and [LICENSES/GPL-3.0-or-later.txt](LICENSES/GPL-3.0-or-later.txt)).

Maildock is built atop open-source libraries, design systems, and community references; all bundled Rust and npm dependencies remain under GPLv3-compatible permissive licenses. All third-party code, icons, and design patterns remain the property of their respective authors.

## Core Ecosystem & Libraries (Planned / Integrated)
- **Tauri v2** (MIT / Apache-2.0) -- Native host WebKitGTK / WebView2 shell and multi-webview APIs.
- **React / TypeScript / Vite / Tailwind CSS** (MIT) -- Shell frontend stack.
- **Radix UI Primitives & Radix Colors** (MIT) -- Accessible UI primitives and 12-step OKLCH color scale.
- **shadcn/ui** (MIT) -- Component architecture and styling conventions.
- **Lucide Icons** (ISC) -- 1.5px stroke iconography.
- **Zustand** (MIT) -- Lightweight React state stores.
- **DOMPurify** (Apache-2.0 / MPL-2.0) -- Strict HTML sanitization for IMAP messages.
- **Pure-Rust Mail & Crypto Stack** (MIT / Apache-2.0): `tokio`, `tokio-rustls`, `async-imap`, `lettre`, `mail-parser`, `mail-builder`, `oauth2`, `pgp` (rpgp), `argon2`, `chacha20poly1305`, `zeroize`, `ratatui`, `crossterm`, `clap`, `prost`, `p256`, `ece`, `zbus`, `zbus_polkit`.

## Design & Protocol References
- **Thunderbird Supernova**, **Mailspring**, **Ferdium**, **Linear**, and **Proton Mail** -- Layout density, spaces rail, hibernation ergonomics, command palette, and calm reading surface inspiration.
- **office-toolbox** -- Reference patterns for acyclic Rust workspace splitting (`src-tauri` excluded from headless workspace), structured error codes, and deterministic CLI/UI hygiene.
- **Web Push (RFC 8291) & Telemetry Filter Conventions** -- Standard open-web specifications and domain-blocking patterns adapted for privacy-first filtering.
