# Changelog

## v0.2.0

- Primary desktop shell migrated to Native Shell (NSH) with `maildock-nshm` native module bridge and signed auto-update manifest support.
- Unified pure-Rust `maildock-headless` binary combining 24/7 daemon, ratatui TUI, and CLI over UDS/Named Pipe IPC.
- Multi-account fused webmail router (Gmail, Outlook, Proton, Tuta, iCloud, AtomicMail, Custom) with strict per-account storage isolation and encrypted vault storage.
- Consent-gated FCM MCS bridge, headless Tuta SSE push notifications, IMAP IDLE, and OS-native notification delivery on Linux and Windows.
- OpenPGP key management and PGP/MIME sign, verify, encrypt, and decrypt support.
