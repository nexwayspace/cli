# Security Policy

## Supported Versions

Only the latest `1.x` release of `nexway-cli` receives security updates.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Report security findings privately to the Spark LogicX engineering team via GitHub Security Advisories on this repository (<https://github.com/nexwayspace/cli/security/advisories/new>) or directly to your Nexway administrator.

## Supply-Chain & Runtime Guarantees

- **Zero runtime npm dependencies** (`"dependencies": {}`) and zero `postinstall` scripts.
- **Pinned FRP binary verification:** `fatedier/frp` `v0.72.1` binaries are downloaded from official upstream GitHub releases on first use and verified against pinned SHA-256 checksums before path-safe extraction.
- **Strict TLS verification:** Certificate and SNI verification are enforced unconditionally for API HTTPS and WSS tunnel transport.
- **Public URL exposure consent:** Interactive launches warn before exposing a local HTTP port publicly; non-interactive launches require `--public` or validated `visibility: public` in `nexway.yml`.
