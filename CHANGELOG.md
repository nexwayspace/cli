# Changelog

All notable changes to `nexway-cli` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

## [1.2.1] - 2026-12-24

### Added
- Initial public release of `nexway-cli` (`nexway` executable) under the Apache-2.0 license.
- Zero-dependency bundled Node.js 22+ CLI (`dist/index.js`) with on-demand SHA-256 verified `fatedier/frp` `v0.72.1` engine downloads.
- Commands: `login`, `logout`, `whoami`, `http`, `start`, `list`, `status`, `stop`, `stop-all`, `doctor`, and `config`.
- Strict TLS verification for both control-plane HTTPS and tunnel WSS (`/~!frp` over port `443`).
- OS keychain support (macOS) and owner-only credential storage fallback (POSIX `0600` / Windows NTFS ACL).
- Qualified platforms: `darwin-arm64`, `linux-x64`, `linux-arm64` (Windows supported via WSL 2).
