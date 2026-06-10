# Hermes Agent — Remote Backend Setup (VPS + Tailscale + Desktop App)

A complete guide to running the Hermes Agent on a remote VPS and connecting to it from the Hermes Desktop App on Windows via Tailscale VPN.

---

## Architecture Overview

```
┌──────────────────────────────┐
│      Windows PC              │
│  Hermes Desktop App (GUI)    │
└──────────────┬───────────────┘
               │
               │  HTTP over Tailscale VPN
               │  (WireGuard encrypted tunnel)
               ▼
┌──────────────────────────────────────────────┐
│           Tailscale Network                  │
│        100.x.x.x private IP range           │
└──────────────────────┬───────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────┐
│              VPS (Ubuntu 24.04)              │
│                                              │
│  systemd: hermes-dashboard                   │
│  hermes dashboard --host 0.0.0.0 --port 9119 │
│                                              │
│  UFW Firewall:                               │
│  - allow 22/tcp (SSH)                        │
│  - allow 9119 on tailscale0 only             │
│  - deny all other inbound                    │
└──────────────────────────────────────────────┘
```

**The desktop app is a pure GUI client — the agent runs entirely on the VPS.**

---

## Prerequisites

- VPS running Ubuntu 24.04 (tested on Hetzner CX22/CX32)
- Hermes Agent installed on the VPS
- Hermes Desktop App installed on Windows
- Tailscale accounts on both machines (same tailnet)

---

## Step 1 — Update Hermes on the VPS

Ensure you have a June 2026 or later build. Older builds reject the desktop app's WebSocket.

```bash
hermes update
```

---

## Step 2 — Install Tailscale on Both Machines

**On the VPS:**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Get your VPS Tailscale IP — you'll need this throughout:
```bash
tailscale ip -4
# → 100.x.x.x
```

**On Windows:**
Download and install from [tailscale.com/download](https://tailscale.com/download), then sign in with the **same Tailscale account**.

Verify both machines are connected:
```bash
tailscale status
```

---

## Step 3 — Pin the Session Token

By default, Hermes generates a new token on every restart, which breaks the desktop app connection. Pin it once so it survives reboots.

**Generate a strong token:**
```bash
openssl rand -base64 32
```

**Add it to your Hermes env file** (alongside your existing API keys):
```bash
echo 'HERMES_DASHBOARD_SESSION_TOKEN=your-generated-token-here' >> ~/.hermes/.env
```

> **Keep this token safe** — anyone with it can connect to your dashboard.

---

## Step 4 — Configure UFW Firewall

Lock port 9119 to Tailscale traffic only, so it is never exposed to the public internet.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp                               # SSH
sudo ufw allow 41641/udp                            # Tailscale WireGuard
sudo ufw allow in on tailscale0 to any port 9119    # Hermes dashboard (Tailscale only)
sudo ufw enable
```

Verify the rules:
```bash
sudo ufw status verbose
```

Expected output for port 9119:
```
9119 on tailscale0         ALLOW IN    Anywhere
```

---

## Step 5 — Create the systemd Service

This keeps the dashboard running automatically on boot and restarts it on crash.

```bash
sudo nano /etc/systemd/system/hermes-dashboard.service
```

Paste the following (replace `your_username` with your actual user, verify hermes path with `which hermes`):

```ini
[Unit]
Description=Hermes Dashboard
After=network.target tailscaled.service

[Service]
Type=simple
User=your_username
WorkingDirectory=/home/your_username
EnvironmentFile=/home/your_username/.hermes/.env
ExecStart=/home/your_username/.local/bin/hermes dashboard --host 0.0.0.0 --port 9119 --insecure --tui --no-open --skip-build
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Flag reference:**

| Flag | Purpose |
|---|---|
| `--host 0.0.0.0` | Listens on all interfaces including Tailscale |
| `--insecure` | Uses session-token auth instead of full OAuth |
| `--tui` | Enables the chat WebSocket (required for desktop app) |
| `--no-open` | Prevents opening a browser on the server |
| `--skip-build` | Uses prebuilt assets for faster startup |

Enable and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hermes-dashboard
sudo systemctl status hermes-dashboard
```

---

## Step 6 — Verify the Dashboard is Reachable

**Check Hermes is listening:**
```bash
ss -tlnp | grep 9119
```

Expected output:
```
LISTEN  0  2048  0.0.0.0:9119  0.0.0.0:*  users:(("hermes",pid=...,fd=...))
```

**Test the API from the VPS (localhost):**
```bash
curl http://localhost:9119/api/status
```

**Test via Tailscale IP (end-to-end test):**
```bash
curl http://100.x.x.x:9119/api/status
```

**Test from Windows (PowerShell or Git Bash):**
```bash
curl http://100.x.x.x:9119/api/status
```

All three should return a JSON response. If Windows returns JSON, your setup is ready.

---

## Step 7 — Connect the Desktop App

Open the Hermes Desktop App on Windows and navigate to:

**Settings → Gateway → Remote connection**

1. Enter the **Remote URL**: `http://100.x.x.x:9119`
2. Click **Check** — the app pings the VPS and the auth fields appear
3. Enter the **Session Token** (the value from `~/.hermes/.env`)
4. Click **Save** then **Reconnect**

To retrieve your token from the VPS:
```bash
cat ~/.hermes/.env | grep HERMES_DASHBOARD_SESSION_TOKEN
```

**Status should show: Connected ✅**

---

## Step 8 — Verify End-to-End

**WebSocket check** (should return `101`):
```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Origin: file://" \
  "http://100.x.x.x:9119/api/ws?token=your-token"
```

**Watch live logs while chatting:**
```bash
sudo journalctl -u hermes-dashboard -f
```

**Reboot test** — the real reliability check:
```bash
sudo reboot
# Wait ~30 seconds, then open the desktop app
# It should reconnect automatically
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| App loops on "reconnecting" | Missing `--tui` or old Hermes build | Add `--tui`; run `hermes update` |
| WebSocket returns `403` | Hermes build older than June 2026 | Run `hermes update` |
| Token invalid after reboot | Token not pinned | Add `HERMES_DASHBOARD_SESSION_TOKEN` to `~/.hermes/.env` |
| Can't reach port 9119 | Tailscale not connected | Run `tailscale status` on both machines |
| "Enter remote URL" alert | Fields not saved before reconnecting | Fill URL + token, hit Save first, then Reconnect |
| journalctl permission warning | User not in systemd-journal group | Run `sudo journalctl` or `sudo usermod -aG systemd-journal $USER` |
| Service not starting | Config or path error | Check `journalctl -u hermes-dashboard -f` |

---

## Notes

- **Why `--insecure` is safe here:** Tailscale encrypts all traffic at the WireGuard layer. The `--insecure` flag only means no TLS certificate — the transport itself is already encrypted.
- **Telegram/Discord gateway:** This runs as a separate process from the dashboard. Ensure it has its own service or is started independently.
- **Auth method:** Username/password (session token) is the correct choice for VPS behind Tailscale. OAuth (Nous Portal) is only needed when exposing the dashboard to the public internet.

---

## Environment

- VPS: Hetzner CX22/CX32, Ubuntu 24.04, Falkenstein Germany
- Client: Windows + Hermes Desktop App
- VPN: Tailscale
- Hermes build: June 2026+
