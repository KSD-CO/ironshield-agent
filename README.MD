# Iron Shield Agent

Lightweight on-premises security agent for the [Iron Shield](https://ironshield.one) platform. Runs security checks directly on your servers, detects misconfigurations and compromise indicators, and pushes findings to your Iron Shield dashboard — no inbound firewall rules required.

---

## Supported Platforms

| OS | Architecture | Binary |
|---|---|---|
| Linux | x86\_64 | `ironshield-agent-linux-amd64` |
| Linux | arm64 (AWS Graviton, Raspberry Pi 4, Ampere) | `ironshield-agent-linux-arm64` |
| Windows | x86\_64 (Win 10 / 11 / Server 2016+) | `ironshield-agent-windows-amd64.exe` |

---

## Quick Install

### Linux

```bash
curl -fsSL https://ironshield.one/agent/install.sh \
  | sudo IRON_AGENT_TOKEN=<token> IRON_API_URL=https://api.ironshield.one bash
```

Get a token from your Iron Shield dashboard → **Agents** → **Enroll Agent**.

### Windows (PowerShell as Administrator)

```powershell
$env:IRON_AGENT_TOKEN = "<token>"
$env:IRON_API_URL     = "https://api.ironshield.one"
irm https://ironshield.one/agent/install.ps1 | iex
```

### Upgrade (no token required)

```bash
# Linux
curl -fsSL https://ironshield.one/agent/install.sh | sudo bash

# Windows
irm https://ironshield.one/agent/install.ps1 | iex
```

---

## Manual Install

### Linux

```bash
# Download binary (replace VERSION and ARCH as needed)
VERSION=v0.4.0
ARCH=amd64   # or arm64
curl -fsSL -o ironshield-agent \
  https://github.com/KSD-CO/ironshield-agent/releases/download/${VERSION}/ironshield-agent-linux-${ARCH}
chmod +x ironshield-agent
sudo mv ironshield-agent /usr/local/bin/

# Register (get a token from the dashboard first)
sudo ironshield-agent register \
  --token <token> \
  --api-url https://api.ironshield.one

# Install as systemd service
sudo tee /etc/systemd/system/ironshield-agent.service > /dev/null <<EOF
[Unit]
Description=Iron Shield Security Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ironshield-agent
ExecStart=/usr/local/bin/ironshield-agent run
Restart=always
RestartSec=10
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now ironshield-agent
```

### Windows

```powershell
# Download binary
$VERSION = "v0.4.0"
New-Item -ItemType Directory -Force "C:\Program Files\IronShield"
Invoke-WebRequest `
  -Uri "https://github.com/KSD-CO/ironshield-agent/releases/download/$VERSION/ironshield-agent-windows-amd64.exe" `
  -OutFile "C:\Program Files\IronShield\ironshield-agent.exe"

# Register
& "C:\Program Files\IronShield\ironshield-agent.exe" register `
  --token <token> `
  --api-url https://api.ironshield.one

# Install as Windows service
sc.exe create IronShieldAgent `
  binPath= '"C:\Program Files\IronShield\ironshield-agent.exe" run' `
  DisplayName= "Iron Shield Security Agent" `
  start= auto
sc.exe start IronShieldAgent
```

---

## CLI Reference

```
ironshield-agent register --token <TOKEN> [--api-url <URL>]
    Register this machine with Iron Shield using a one-time enrollment token.
    Config is saved to ~/.ironshield-agent/config.toml

ironshield-agent run
    Start the agent daemon — connects to NATS, sends heartbeats, processes scans.

ironshield-agent status
    Print current config and test API connectivity.

ironshield-agent --version
    Print version string.
```

---

## Diagnostics

### Linux

```bash
sudo journalctl -u ironshield-agent -f           # live logs
sudo journalctl -u ironshield-agent -n 50        # last 50 lines
sudo systemctl status ironshield-agent           # service status
sudo cat ~/.ironshield-agent/config.toml         # agent config
```

### Windows

```powershell
Get-Service IronShieldAgent                                              # service status
Get-EventLog -LogName Application -Source IronShieldAgent -Newest 50   # recent logs
cat "$env:USERPROFILE\.ironshield-agent\config.toml"                    # agent config
```

---

## Requirements

### Linux
- Ubuntu 18.04+ / Debian 10+ / RHEL 7+ / Alpine 3.x
- x86\_64 or arm64
- Outbound TCP 443 (HTTPS) and TCP 4222 (NATS)

### Windows
- Windows 10 / 11 or Windows Server 2016+
- x86\_64
- PowerShell 5.1+ (pre-installed)
- Outbound TCP 443 and TCP 4222

---

## Security

- All communication is outbound — the agent never accepts inbound connections.
- Agent authenticates to the API with a per-machine bearer secret issued at registration.
- NATS subjects are scoped per-tenant and per-agent — agents cannot read each other's data.
- The agent runs as a non-root / non-admin service account with minimal permissions.
- Secret scanning logs file paths only — credential values are never transmitted.

---

## License

The Iron Shield Agent binary is distributed under the [Iron Shield Agent License](LICENSE). Source code is proprietary — this repository distributes release binaries only.

---

<p align="center">
  <a href="https://ironshield.one">ironshield.one</a> ·
  <a href="https://ironshield.one/guide/agents">Documentation</a> ·
  <a href="https://github.com/KSD-CO/ironshield-agent/releases">Releases</a>
</p>
