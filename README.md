# nexway-cli

**Nexway — Beyond Localhost.** Lightweight, self-hosted HTTP(S) development tunnels for authorized team members.

> **Security Notice:** Tunnels expose your local loopback HTTP server (`127.0.0.1`) at a **public HTTPS URL** accessible to anyone with the link. Never expose unauthenticated admin panels, databases, or production secrets.

## Requirements

- **Node.js `>= 22.0.0`**
- An invitation enrollment token (`nxe_...`) issued by your Nexway administrator

## Install

Install globally via your preferred package manager (no registry credentials required):

```bash
npm install -g nexway-cli
```

Or with pnpm / npx:

```bash
pnpm add -g nexway-cli
npx nexway-cli --version
```

Verify installation:

```bash
nexway --version
nexway --help
```

## Quickstart

### 1. Authorize your device

Redeem the single-use enrollment token (`nxe_...`) issued by your Nexway admin:

```bash
nexway login
```

Paste your enrollment token when prompted (input is masked). Nexway exchanges it atomically for a revocable 30-day device credential (`nxd_...`) stored in your OS keychain (macOS Keychain) or an owner-only file (`~/.nexway/credentials.json`).

For non-interactive automation (avoids shell history exposure):

```bash
printf '%s' "$NEXWAY_ENROLLMENT_TOKEN" | nexway login --token-stdin --json
```

Verify your active identity:

```bash
nexway whoami
```

### 2. Expose a local HTTP server

Every tunnel automatically receives a unique `*.nexway.my` HTTPS URL (custom subdomains on `nexway.my` are disabled for security and isolation):

```bash
# Public tunnel (auto-generated https://nx-xxxxxxxxxxxx.nexway.my)
nexway http 3000 --public --ttl 2h

# Password-protected private tunnel (auto-generates a strong password printed once)
nexway http 3000 --private

# Private tunnel with your own password (via stdin to avoid shell history)
printf '%s' "$TUNNEL_PASS" | nexway http 3000 --private --password-stdin

# Attach a verified Custom Domain from your Nexway organization
nexway http 3000 --domain api.yourdomain.com --private
```

- Supports HTTP/1.1, signed webhooks, WebSockets (`wss://`), and Server-Sent Events (SSE).
- Private tunnels present a branded browser password gate (setting a signed `HttpOnly` cookie) and accept `-H "X-Nexway-Password: <password>"` or HTTP Basic Auth for `curl` / API clients — preserving your app's own `Authorization` header.
- Press `Ctrl+C` to stop the tunnel and revoke ingress immediately.

### 3. Multi-service project config (`nexway.yml`)

Create a `nexway.yml` in your project root:

```yaml
version: 1
tunnels:
  web:
    port: 3000
    domain: app.yourdomain.com
    ttl: 2h
    visibility: public
  api:
    port: 4000
    ttl: 2h
    visibility: private
```

Start all services together (transactional startup rolls back if any local port is unreachable):

```bash
nexway start --config ./nexway.yml
```

### 4. Manage active sessions & diagnostics

```bash
nexway list                   # List your tunnel sessions
nexway status [session-id]    # Inspect server confirmation & local port health
nexway stop <session-id>      # Revoke and stop a tunnel immediately
nexway stop-all --yes         # Revoke all active tunnels across your devices
nexway doctor                 # Verify TLS, API reachability, and FRP engine
nexway logout                 # Revoke current device server-side & remove local token
```

### 5. Non-secret configuration

By default, `nexway` connects to `https://api.nexway.space` with zero configuration required. Allowlisted non-secret settings can be inspected or updated via:

```bash
nexway config get
nexway config set defaultTtl 4h
```

Allowed keys: `apiUrl` (must be `https://`), `connectAddress`, `connectPort`, `caCertPath`, `defaultTtl`. Secrets are never accepted in `config.json`.

## Global Flags & Exit Codes

- `--json` — Machine-readable JSON output on `stdout`
- `--verbose` — Redacted engine diagnostics on `stderr`
- `--no-color` — Disable ANSI styling (also honors `NO_COLOR`)

| Exit Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | General runtime error |
| `2` | Validation error, missing `--public` consent, or forbidden config key |
| `3` | Authentication / expired or revoked device credential |
| `4` | Conflict (reserved/quarantined subdomain) or quota limit |
| `5` | Local port unreachable or connection failure |
| `6` | Control plane unavailable |
| `130` | Interrupted (`Ctrl+C` / `SIGINT`) |

## Security & Supply-Chain Integrity

- **Zero runtime npm dependencies:** All CLI modules are bundled cleanly into `dist/index.js`.
- **No `postinstall` scripts:** The pinned FRP client (`fatedier/frp` `v0.72.1`) is downloaded only on first tunnel/doctor run from official GitHub releases and verified against pinned SHA-256 checksums before path-safe extraction.
- **Strict TLS everywhere:** Both API HTTPS and tunnel WSS (`/~!frp` over port `443`) enforce strict certificate and SNI verification with zero insecure fallbacks.
- **No plaintext token exposure:** Credentials and one-time grants are never logged or printed to stdout.

## Platform Support

| Platform | Status | Notes |
| --- | --- | --- |
| macOS Apple Silicon (`darwin-arm64`) | Qualified | macOS Keychain + verified `frpc` v0.72.1 |
| Linux x64 (`linux-x64`) | Qualified | Owner-only `0600` credential store + verified `frpc` v0.72.1 |
| Linux arm64 (`linux-arm64`) | Qualified | Owner-only `0600` credential store + verified `frpc` v0.72.1 |
| Windows (`win32-x64`) | Recommended via WSL 2 | Unsigned upstream `frpc.exe` may be flagged by Microsoft Defender (`PUA:Win32/FRProxy`). Running `nexway-cli` inside WSL 2 (Ubuntu) uses the qualified `linux-x64` binary with zero Defender alerts. |

## License

Licensed under the [Apache License, Version 2.0](./LICENSE). See [NOTICE](./NOTICE) for third-party attributions (`fatedier/frp` `v0.72.1` and bundled libraries).

- Repository: <https://github.com/nexwayspace/cli>
- Issues: <https://github.com/nexwayspace/cli/issues>
