<p align="center">
  <img src="./images/hero-logo.jpg" alt="Claude Code mascot safely locked inside a dedicated US VPS communicating with a macOS developer over OpenSSH" width="100%" />
</p>

# 🚀 Best Claude Anti-Ban Guide (2026): Deploy Claude Code on a Dedicated US VPS from macOS

<p align="center">
  <a href="./README.md">简体中文</a> &nbsp;|&nbsp; <b>English</b>
</p>

[![Client](https://img.shields.io/badge/Client-macOS%20%7C%20VS%20Code%20%7C%20Cursor-007ACC?style=flat-square)](https://code.visualstudio.com/)
[![Server](https://img.shields.io/badge/Server-Ubuntu%2024.04%20LTS-E95420?style=flat-square)](https://ubuntu.com/)
[![Claude Code](https://img.shields.io/badge/AI-Claude%20Code%20Anti--Ban%202026-D97757?style=flat-square)](https://oksub.net/claude)
[![Subscription](https://img.shields.io/badge/OKSub-Claude%20Pro%20%2F%20Max-10B981?style=flat-square)](https://oksub.net/claude)

> **Static US Native / Dual-ISP Dedicated IP · On-Demand GUI OAuth Login · Zero-Latency VS Code Remote-SSH · Seamless Mac ↔ VPS File Sync** ✨

If you rely on **Claude Code (Claude Pro / Max)** every day from restricted or high-risk networks, the two fastest ways to trigger an Anthropic account ban are:
1. **Shared VPN / rotating proxy IPs** jumping across countries or shared by hundreds of users;
2. **Risky payment methods** (shared/resold accounts or flagged virtual cards).

This step-by-step production guide shows you how to deploy **Claude Code** on an affordable **dedicated US Ubuntu 24.04 VPS**, authenticate inside an on-demand remote desktop over an **encrypted SSH tunnel** (without exposing port `3389`), shut down the desktop to save RAM, and code smoothly from macOS via **VS Code / Cursor Remote-SSH** with effortless file transfers.

---

## 📑 Table of Contents

- [⚡ One-Prompt Auto-Deploy (Let AI Do Everything for You)](#-one-prompt-auto-deploy-let-ai-do-everything-for-you)
- [1. Hybrid Architecture Overview](#-1-hybrid-architecture-overview)
- [2. Prerequisites & Choosing the Right US VPS](#-2-prerequisites--choosing-the-right-us-vps)
- [3. Pre-Flight Checks: IP Reputation & KVM RAM Myth](#-3-pre-flight-checks-ip-reputation--kvm-ram-myth)
- [4. Installing On-Demand GUI (XFCE4 + xRDP + Chrome) & Claude Code](#-4-installing-on-demand-gui-xfce4--xrdp--chrome--claude-code)
- [5. Authenticating Claude Code via Encrypted SSH Tunnel](#-5-authenticating-claude-code-via-encrypted-ssh-tunnel)
- [6. Daily Workflow: Passwordless SSH + VS Code Remote-SSH + tmux](#-6-daily-workflow-passwordless-ssh--vs-code-remote-ssh--tmux)
- [7. Mac ↔ Server File Transfer & Real-Time Sync](#-7-mac--server-file-transfer--real-time-sync)
- [8. Anti-Ban Rules & Maintenance Cheat Sheet](#-8-anti-ban-rules--maintenance-cheat-sheet)
- [9. Related Claude Anti-Ban & Subscription Guides](#-9-related-claude-anti-ban--subscription-guides)

---

## ⚡ One-Prompt Auto-Deploy (Let AI Do Everything for You)

Don't want to run every command manually? Once you have your fresh US Ubuntu 24.04 VPS, simply replace `xxxxx` below and paste this single prompt into your local AI coding agent (**Codex, Gemini / Antigravity, Cursor, Claude Code**, etc.)—it will run the IP check, install XFCE + xRDP + Chrome + Claude Code, configure passwordless SSH on your Mac, and pause cleanly when it's time for you to sign in to Claude:

```text
Server IP: xxxxx, Server root password: xxxxx
This is my new VPS. Please follow https://github.com/sunreview/anti-ban-claude-code-vps-guide/blob/main/README.en.md to deploy Claude Code on this server and configure the local macOS SSH / Remote-SSH setup for me. Pause when it's time to log into my Claude account on the server so I can complete the login myself.
```

> [!TIP]
> **Security tip**: Only paste your temporary server password into a trusted local agent, and run `passwd root` after setup is complete so daily access uses your SSH key exclusively.

---

## 🧭 1. Hybrid Architecture Overview

Why is the **"On-Demand GUI + Daily Remote-SSH"** pattern better than running a permanent Windows/Linux remote desktop?

- 🔒 **100% Consistent US IP**: Both your browser OAuth login and every `claude` CLI session originate from the exact same dedicated US IP address.
- ⚡ **Low Cost & Native Speed**: The XFCE4 desktop is only turned on for 2 minutes during initial login (or rare token refreshes), then stopped completely. Everyday coding runs in local macOS **VS Code / Cursor** with zero remote-desktop lag—even a **2 vCPU / 4 GB RAM** server runs effortlessly.
- 🛡️ **Zero Exposed RDP Ports**: Port `3389` is never exposed to the public internet; RDP traffic flows exclusively through an encrypted SSH tunnel on port `22`.

### System Architecture

```mermaid
flowchart TB
    subgraph MAC["🍎 Local macOS Machine"]
        VSC["💻 VS Code / Cursor\nRemote-SSH Coding & Drag-and-Drop"]
        RDP["🖥️ Microsoft Windows App\nOn-Demand RDP Client"]
        SYNC["📂 rsync / Mutagen / Git\nLarge Transfers & Live Two-Way Sync"]
    end

    subgraph TUNNEL["🔐 Encrypted Transport (Only SSH Port 22 Open)"]
        SSH["Passwordless SSH Alias\nclaude-vps"]
        PORT["SSH Local Port Forward\n127.0.0.1:13389 -> 127.0.0.1:3389"]
    end

    subgraph VPS["🇺🇸 Dedicated US VPS (Ubuntu 24.04 LTS)"]
        TMUX["🧱 tmux Persistent Session\nSurvives Sleep & Wi-Fi Drops"]
        CC["🤖 Claude Code CLI\nWorkspace: /root/work"]
        GUI["🪟 On-Demand GUI (Stopped Daily)\nXFCE4 + xRDP + Chrome"]
        IP["🌐 Dedicated US Native / Dual-ISP IP\nStatic Anti-Ban Exit"]
    end

    CLOUD["☁️ Anthropic Cloud\nclaude.ai & API"]

    VSC <-->|"Daily Coding & File Drag-Drop"| SSH
    SYNC <-->|"Fast Sync / Hot Reload"| SSH
    RDP <-->|"Only During OAuth Sign-In"| PORT
    SSH --> TMUX
    SSH --> CC
    PORT --> GUI
    TMUX --- CC
    GUI -.->|"Same-IP Browser OAuth"| CC
    CC --> IP
    GUI --> IP
    IP <-->|"Single Static US IP"| CLOUD
```

### Two-Phase Workflow

```mermaid
sequenceDiagram
    autonumber
    participant Mac as 🍎 Local macOS
    participant VPS as 🇺🇸 Dedicated US VPS
    participant Claude as ☁️ Anthropic Cloud

    rect rgb(235, 245, 255)
        Note over Mac,Claude: Phase 1: Initial OAuth Login (Temporary GUI)
        Mac->>VPS: Open SSH tunnel (ssh -L 13389:127.0.0.1:3389)
        Mac->>VPS: Connect via Windows App to 127.0.0.1:13389
        VPS->>Claude: Sign in via server Chrome using static US IP
        Claude-->>VPS: OAuth code authorizes Claude Code CLI
        Mac->>VPS: Close RDP & stop xrdp service to free RAM
    end

    rect rgb(235, 255, 240)
        Note over Mac,Claude: Phase 2: Daily Coding (Zero Lag)
        Mac->>VPS: Connect via VS Code / Cursor Remote-SSH (claude-vps)
        Mac->>VPS: Drag local files from Finder into /root/work
        Mac->>VPS: Run tmux new -A -s claude && claude
        VPS->>Claude: Execute coding tasks from static US IP
        VPS-->>Mac: Review diffs live; right-click Download or rsync outputs
    end
```

---

## 🛒 2. Prerequisites & Choosing the Right US VPS

### 1. Clean Account & Subscription Hygiene

> [!NOTE]
> A clean US IP alone will not protect an account shared across multiple users or funded with flagged virtual cards.
> - Always use a **dedicated single-user Claude account** (one VPS, one IP, one account).
> - If you lack an international credit card and want a clean, ready-to-use **KYC-free Claude Pro / Max 5x dedicated account** to pair with this static US VPS workflow, check 👉 **[OKSub KYC-Free Claude Pro / Max 5x Accounts (`oksub.net/claude`)](https://oksub.net/claude)** and our **[Claude Anti-Ban Field Guide (`anti-claude`)](https://github.com/sunreview/anti-claude)**.

### 2. Server Spec Selection Rules

| Dimension | ✅ Recommended | ❌ Common Pitfalls |
| :--- | :--- | :--- |
| **CPU & RAM** | **2 vCPU / 4 GB RAM** (great baseline)<br>**2C / 8G or 4C / 8G** (heavy Docker / builds) | **RAM matters far more than CPU.** Claude inference runs in the cloud—choose `2C 8G` over `4C 4G`. |
| **Region & IP** | **US / Japan / Singapore** + clean native or dual-ISP static IP | **Never buy Hong Kong** or unsupported regions—Anthropic blocks them immediately. |
| **Storage** | **30 GB+ SSD** (OS + XFCE + Chrome + Swap uses ~9–10 GB) | Avoid `20 GB` disks; a few `node_modules` or caches will fill it up fast. |
| **OS** | **Ubuntu Server 24.04 LTS** (or **Debian 12 / 13**) | Avoid **Windows Server** (idles at ~2 GB RAM; many budget VPS lack nested virtualization for WSL2). |
| **Billing** | **Monthly flat-rate plan** with generous bandwidth | Watch out for elastic hourly VPS plans charging extra per-GB traffic fees (`$0.03+/GB`). |

![Sample US Los Angeles VPS Configuration Checklist](./images/01_vps_config.jpg)

---

## 🩺 3. Pre-Flight Checks: IP Reputation & KVM RAM Myth

Before logging into Claude, SSH into your fresh server and run two quick health checks:

```bash
ssh root@<YOUR_SERVER_IP>
```

### 3.1 Verify IP Purity (`IPQuality`) 🔬

Run the open-source `IPQuality` checker to inspect ASN, ISP/residential labels, fraud scores, blacklists, and AI unlock status:

```bash
bash <(curl -Ls https://IP.Check.Place)
```

![IPQuality Reputation Check Report](./images/04_ip_quality.jpg)

**What to look for:**
- ✅ **Good to use**: Native US IP, `IPinfo` / `ipregistry` recognized as residential/ISP, low **Scamalytics** score (`≤ 15`, e.g., `6` above), **Proxy / VPN / Tor / Abuse / Bot** all marked green (`No`), and ChatGPT/streaming unlocked natively in US.
- ⚠️ **Dual-ISP nuance**: Backbone-announced dual-ISP ranges (such as `AS174 Cogent`) score cleanly on most risk engines, though strict ASN-level lists (like `IP2Location` or `Reddit`) may still see a server ASN. They work reliably for **single-account daily Claude Code usage** as long as you follow the anti-ban rules in Section 8.
- ❌ **Request an IP swap**: If `Scamalytics > 30`, multiple engines flag `Proxy/VPN/Abuse`, or heavy blacklist hits appear.

### 3.2 Don't Panic Over Fake High RAM Usage in KVM Panels 🤯

On KVM / Proxmox VE dashboards, a freshly installed 4 GB Ubuntu server often shows **3.6 GB used** with a flat line at 1% CPU:

![KVM Dashboard Showing Apparent 3.6 GB Memory Usage](./images/02_memory_illusion.jpg)

This is usually a **host-level reporting illusion** (missing `qemu-guest-agent` or Linux disk cache counted as used). Check actual memory inside SSH:

```bash
free -h
```

![Actual Available Memory via free -h](./images/03_free_memory.png)

> [!TIP]
> Always check the **`available`** column—here real usage is only **`402 MiB`** with **`3.4 GiB`** free and **`1.4 GiB`** swap ready!

---

## ⚙️ 4. Installing On-Demand GUI (XFCE4 + xRDP + Chrome) & Claude Code

The commands below are battle-tested on **Ubuntu 24.04 LTS (`root`)** and pre-fix every known Ubuntu 24.04 xRDP + Chrome trap.

### 4.1 Install Lean XFCE4, xRDP, Fonts & Essentials

```bash
apt update
DEBIAN_FRONTEND=noninteractive apt install -y \
  xfce4 xfce4-terminal xfce4-session dbus-x11 \
  xrdp xorgxrdp xdg-utils fonts-noto-cjk \
  tmux git curl wget qemu-guest-agent
```

### 4.2 Fix Ubuntu 24.04 xRDP Immediate Disconnect / Black Screen 🛠️

> [!WARNING]
> Without unsetting `DBUS_SESSION_BUS_ADDRESS` and `XDG_RUNTIME_DIR` in `/etc/xrdp/startwm.sh`, Ubuntu 24.04 xRDP sessions crash silently right after you click **Continue** in the macOS Windows App.

```bash
adduser xrdp ssl-cert
sed -i 's/^AllowRootLogin=.*/AllowRootLogin=true/' /etc/xrdp/sesman.ini
[ -f /etc/X11/Xwrapper.config ] && sed -i 's/allowed_users=console/allowed_users=anybody/' /etc/X11/Xwrapper.config

cat << 'EOF' > /etc/xrdp/startwm.sh
#!/bin/sh
if [ -r /etc/default/locale ]; then
  . /etc/default/locale
  export LANG LANGUAGE
fi

unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR

exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x /etc/xrdp/startwm.sh
rm -f /root/.xsession

systemctl restart xrdp-sesman xrdp
systemctl status xrdp xrdp-sesman --no-pager | grep Active
```

### 4.3 Install Google Chrome (Bypass `apt` Lock & Enable `root` Launch) 🌐

Fresh Ubuntu instances run `unattended-upgrades` in the background, which can lock `apt`:

![Ubuntu unattended-upgr Holding the apt Lock](./images/05_apt_lock.jpg)

Stop it cleanly and install Chrome with `--no-sandbox` patched for `root`:

```bash
systemctl stop unattended-upgrades

cd /tmp && \
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb && \
apt install -y ./google-chrome.deb && \
rm -f google-chrome.deb && \
sed -i 's|exec -a "$0" "$HERE/chrome" "$@"|exec -a "$0" "$HERE/chrome" --no-sandbox "$@"|' /opt/google/chrome/google-chrome && \
update-alternatives --set x-www-browser /usr/bin/google-chrome-stable && \
google-chrome-stable --version
```

### 4.4 Install Claude Code (Official Native Installer) 🤖

```bash
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> /root/.bashrc
export PATH="$HOME/.local/bin:$PATH"
claude --version
```

---

## 🔐 5. Authenticating Claude Code via Encrypted SSH Tunnel

### 5.1 Open an SSH Tunnel from macOS

In a **new local macOS Terminal window** (keep it open during login):

```bash
ssh -L 13389:127.0.0.1:3389 root@<YOUR_SERVER_IP>
```

> [!TIP]
> Reinstalled your OS and hit `REMOTE HOST IDENTIFICATION HAS CHANGED!`? Run `ssh-keygen -R <YOUR_SERVER_IP>` on macOS and reconnect.

### 5.2 Connect with Microsoft `Windows App` (macOS)

1. Install Microsoft's free **Windows App** from the Mac App Store.
2. Click `+` → **Add PC** → enter **`127.0.0.1:13389`** → sign in as `root`.

![Connecting to xRDP Through an SSH Tunnel via macOS Windows App](./images/06_rdp_tunnel.jpg)

### 5.3 Launch Chrome & Complete OAuth Inside the Server 🎉

1. Open **Applications → Terminal Emulator** inside the XFCE desktop and launch Claude Code:
   ```bash
   mkdir -p ~/work && cd ~/work && claude
   ```

![Claude Code OAuth Login Prompt Inside XFCE Desktop](./images/07_xfce_claude_login.jpg)

> [!IMPORTANT]
> **Dock Globe Icon Not Opening Chrome?** Open a second terminal tab (**File → Open Tab**) and launch Chrome directly with an explicit profile directory:
> ```bash
> google-chrome-stable --no-sandbox --user-data-dir=/root/.chrome-data &
> ```

2. Switch back to the Claude tab, press `Esc` if needed, press **`c`** to copy the OAuth URL, paste it into Chrome to sign in on your static US IP, then paste the returned auth code back into the terminal.

### 5.4 Shut Down the Remote Desktop Service

Once Claude Code responds normally, close Windows App and stop xRDP to reclaim RAM and close the RDP listener:

```bash
systemctl stop xrdp xrdp-sesman
systemctl disable xrdp xrdp-sesman
```

---

## 💻 6. Daily Workflow: Passwordless SSH + VS Code Remote-SSH + tmux

### 6.1 Configure Passwordless SSH & Host Alias on macOS

Run these commands on your **local macOS Terminal** (not inside the VPS):

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id root@<YOUR_SERVER_IP>

cat << 'EOF' >> ~/.ssh/config

Host claude-vps
    HostName <YOUR_SERVER_IP>
    User root
    ServerAliveInterval 60
    ServerAliveCountMax 3
EOF
```

### 6.2 Connect in VS Code / Cursor

1. Install the official **`Remote - SSH`** extension.
2. Click the bottom-left **`><`** icon → **`Connect to Host...`** → select **`claude-vps`** (`Linux`).
   - *Don't see `claude-vps`?* Click **`Configure SSH Hosts...`** → open `/Users/<your-mac-user>/.ssh/config`, paste the `Host claude-vps` block above, and save (`Cmd + S`).

![Configuring SSH Hosts in VS Code Remote-SSH](./images/08_vscode_ssh_host.jpg)

### 6.3 Open `/root/work`, Toggle Terminal & Run `tmux` 🚀

1. Open folder **`/root/work`**.
2. Open the bottom terminal on macOS using **`Command + J`** (or **`Control + ~`**, or **Terminal → New Terminal**).

![Connected to claude-vps in VS Code Remote-SSH](./images/09_vscode_connected.png)

3. Always wrap Claude Code inside **`tmux`** so lid-close or Wi-Fi drops never kill running tasks:

```bash
tmux new -A -s claude
claude
```

---

## 📂 7. Mac ↔ Server File Transfer & Real-Time Sync

> ❓ **Why not use `devspace-sh/devspace`?**  
> DevSpace's hot file sync is built for **Kubernetes clusters**, not standalone Linux VPS machines. Use the lighter SSH-native options below instead!

```mermaid
flowchart LR
    START["📦 Need to Move/Sync Files"] --> Q1{"Size & Frequency?"}
    Q1 -->|"Everyday code/PDFs/images\n(< 100MB)"| A1["🖱️ VS Code Explorer\nDrag-and-Drop / Right-Click Download"]
    Q1 -->|"Large files / folders\n(> 100MB occasional)"| A2["⚡ macOS rsync\nor Cyberduck SFTP"]
    Q1 -->|"Instant two-way live sync\n(DevSpace alternative)"| A3["🔄 Mutagen (pure SSH)\nor Syncthing"]
    Q1 -->|"During RDP login session"| A4["🗂️ Windows App Folder Redirect\n/root/thinclient_drives/"]
    Q1 -->|"Versioned code safety"| A5["🌿 Private Git Repo\npush / pull"]
```

- **Everyday files (90% of use cases)**: Drag files from macOS Finder directly into VS Code's left Explorer tree (`/root/work`), then reference them with `@filename` in Claude Code. Right-click → **Download...** to pull results back.
- **Large files (`rsync`, resumable & passwordless)**:
  ```bash
  # Mac -> VPS
  rsync -avz --progress --exclude node_modules ~/Downloads/file_or_dir claude-vps:/root/work/

  # VPS -> Mac
  rsync -avz --progress claude-vps:/root/work/file_or_dir ~/Downloads/
  ```
- **Real-time two-way hot sync (`Mutagen` — best DevSpace alternative for VPS)**:
  ```bash
  brew install mutagen-io/mutagen/mutagen
  mutagen sync create --name=claude-work \
    --ignore-vcs --ignore=node_modules \
    ~/local-project claude-vps:/root/work/project
  ```

---

## 🛡️ 8. Anti-Ban Rules & Maintenance Cheat Sheet

1. **One VPS, One IP, One Account**: Never rotate multiple Claude accounts on the same VPS or share the server as a public proxy.
2. **Never Register or Bind Risky Cards on a VPS**: Keep signup/billing clean; if you don't have an international card and want a ready-made KYC-free dedicated Claude Pro / Max 5x account, check 👉 **[OKSub Claude Hub (`oksub.net/claude`)](https://oksub.net/claude)**.
3. **Lock Down Firewall**: Only expose port `22` (SSH); **never** open port `3389` publicly.
4. **Re-auth Later**: If your OAuth session ever expires, run `systemctl start xrdp-sesman xrdp`, re-authenticate over the SSH tunnel, and `stop` xRDP again.

---

## 📚 9. Related Claude Anti-Ban & Subscription Guides

Explore the rest of our open-source Claude anti-ban and subscription series:

| Topic | Repository / Resource | Highlights |
| :--- | :--- | :--- |
| 🛡️ **Anti-Ban Playbook** | [anti-claude](https://github.com/sunreview/anti-claude) | Deep dive into Anthropic risk signals, account hygiene, and ban prevention |
| 🌐 **Self-Hosted Anti-Ban Proxy** | [claude-anti-ban-reality-hy2-vpn](https://github.com/sunreview/claude-anti-ban-reality-hy2-vpn) | VLESS-Reality + Hysteria2 one-click setup, Clash Verge config & DNS leak prevention |
| 🔌 **Static Exit + CLIProxyAPI** | [claude-pro-cliproxyapi-mac](https://github.com/sunreview/claude-pro-cliproxyapi-mac) | Authorize Claude Pro on a static server exit and connect macOS Claude Code via CLIProxyAPI |
| 💳 **KYC-Free Claude Pro / Max Guide** | [Claude-Pro-Subscription-Guide](https://github.com/sunreview/Claude-Pro-Subscription-Guide) · [OKSub](https://oksub.net/claude) | Getting & safely using KYC-free Claude Pro / Max 5x dedicated accounts (Claude Code ready) |
| 📱 **iOS Apple IAP Guide** | [GetClaudeProByAppleIO](https://github.com/sunreview/GetClaudeProByAppleIO) | Subscribing to ChatGPT / Claude safely via iPhone / App Store |

> ⭐ Found this guide helpful? Drop a **Star ⭐** to bookmark it for later!
