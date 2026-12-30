# 1. Getting Started & Adding Servers

[🇬🇧 English](getting-started-servers.md) • [🇫🇷 Français](fr/getting-started-servers.md) • [📚 Guide Index](index.md)

This guide explains how to connect your **Proxmox VE (PVE)** and **Proxmox Backup Server (PBS)** hosts to PVE Manager, secure authentication, configure SSH, and set up resilient connectivity across your local network and remote access.

---

## 💎 Free vs Pro — Server Management

| Capability | Free Tier | Lifetime Pro |
| :--- | :---: | :---: |
| **Demo Mode (Simulated PVE + PBS)** | ✅ Included | ✅ Included |
| **Proxmox VE (PVE) Profiles** | ✅ Up to **1 server** | ✅ **Unlimited** + Fleet Health Overview (3+ servers) |
| **Proxmox Backup Server (PBS) Profiles** | ❌ *(Demo Mode only)* | ✅ **Unlimited** |
| **API Token, Password/2FA, TLS Pinning, LAN Scan** | ✅ Included | ✅ Included |
| **SSH, Jump Host, Fallback/VPN, Cloudflare, mTLS, WOL** | ✅ Included on your PVE server | ✅ Included on all servers |
| **Encrypted Config Export / Import** | ❌ | ✅ Included |

---

## 🚀 Start in Seconds

Open the **Servers** screen from the top bar or navigation rail:

1. **Try Demo Mode**: If no server is configured yet, tap the **Demo Mode** banner (or **Fill Demo** inside the form) to immediately explore a simulated PVE cluster and PBS server.
2. **Automatic LAN Discovery**: In **Add Server → API Connection**, tap **Scan local network** to automatically discover Proxmox VE (`:8006`) and PBS (`:8007`) hosts on your Wi-Fi.
3. **Import Configuration *(Pro)***: Restore all your server profiles from another device using a passphrase-encrypted backup file.

---

## 🔌 Connection Flow Overview

```mermaid
flowchart LR
    App["PVE Manager (Android)"] --> Check{"Local Wi-Fi SSID\nor Active VPN?"}
    Check -- "Primary reachable" --> Primary["Primary Host:Port\n(LAN / VPN)"]
    Check -- "Unreachable / External" --> Fallback["Fallback Host:Port\n(Domain / Reverse Proxy)"]
    Primary --> Auth["TLS Pinning + Auth\n(API Token or Ticket + 2FA)"]
    Fallback --> Extra["Optional: Cloudflare Access,\nHTTP Headers, mTLS"] --> Auth
    Auth --> Proxmox["Proxmox VE (:8006) / PBS (:8007)"]
```

---

## 🗂️ Tab 1: API Connection

Tap **+ Add PVE** (or **+ Add PBS** in Pro) to open the 3-tab server form.

### 1. Server Identity & Address
- **Server Type**: **Proxmox VE** (default port `8006`, realm `pam`) or **Proxmox Backup Server** (default port `8007`, realm `pbs`).
- **Name**: Display label shown in the Quick Switcher and home screen widgets (e.g., `Homelab Cluster`).
- **Host / IP**: IP address (`192.168.1.10`) or domain name (`pve.example.com`). Do not type `https://` unless using a custom base path.
- **Port**: `8006` for PVE, `8007` for PBS, or `443` behind a reverse proxy.

### 2. Authentication Method (API Token vs Password)

#### Option A — API Token *(Recommended for security & stability)*
API tokens do not expire unexpectedly, avoid repeated 2FA prompts, and let you scope privileges cleanly.

**Create a token in the Proxmox VE Web UI:**
1. Go to **Datacenter → Permissions → API Tokens → Add**.
2. Choose a user (e.g., `root@pam` or a dedicated `android@pve` account).
3. Enter a **Token ID** (e.g., `pve-manager`).
4. **Privilege Separation**:
   - **Unchecked**: the token inherits all permissions of the user (simplest with `root@pam`).
   - **Checked**: you must explicitly assign a role (e.g., `PVEAdmin` or `Administrator` for full management, or `PVEAuditor` for read-only monitoring) on path `/` under **Datacenter → Permissions → Add → API Token Permission**.
5. Copy the generated secret immediately (Proxmox only displays it once).

**Enter in PVE Manager:**
- **Username**: `root` (or your dedicated account)
- **Realm**: `pam`, `pve`, `pbs`, or **Custom** (LDAP/AD)
- **API Token**: paste `TOKEN_ID=SECRET_UUID` (or `USER@REALM!TOKEN_ID=SECRET_UUID` — both formats are accepted).

> **Note:** Some graphical guest consoles (noVNC / SPICE) work best with ticket authentication or a token granted `Sys.Console` / `VM.Console` privileges.

#### Option B — Username, Realm & Password (+ 2FA)
- Enter **Username**, **Realm** (`pam` for Linux accounts such as `root`, `pve` for Proxmox users), and **Password**.
- If **Two-Factor Authentication (2FA / TOTP / Recovery Keys)** is enabled on Proxmox, PVE Manager automatically prompts for your verification code during **Test Connection** and ticket renewal.

### 3. TLS / SSL Security & Certificate Pinning
- Proxmox generates a self-signed TLS certificate by default.
- Tap **Test Connection**: when an unrecognized self-signed certificate is detected, the app displays its **SHA-256 fingerprint** so you can verify and **Pin (Trust)** it via `PinningTrustManager`.
- Avoid leaving **Ignore SSL** permanently enabled on public networks; prefer **certificate pinning**, which warns you immediately if a certificate changes unexpectedly.
- Manage or revoke pinned TLS fingerprints and SSH host keys anytime in **Tab 3 → Trusted Hosts**.

---

## 💻 Tab 2: Console & SSH

SSH is optional for basic API monitoring, but **required** to unlock:
- The native interactive **SSH Bash Terminal**
- Real-time **CPU, motherboard, and GPU / VRAM temperatures** (via `sensors` / `nvidia-smi`)
- The node **SFTP File Explorer**

### Core Settings
- **SSH Host**: Leave empty to automatically reuse the API host (including Fallback support), or specify a dedicated management IP.
- **SSH Port**: `22` by default.
- **SSH User**: Usually `root` (required for hardware sensors and host administration).
- **Authentication**:
  - **SSH Private Key** *(Recommended)*: Paste your OpenSSH/PEM private key (and its **Passphrase** if encrypted).
  - **SSH Password**: Standard password authentication.
- **SSH Jump Host / Bastion**: Expand this section if your Proxmox node is only reachable through an SSH bastion host (with dedicated host, port, user, and key/password).

---

## 🌐 Tab 3: Advanced Network & Resilience

### 1. Fallback Host & Wi-Fi / VPN Routing
If you reach Proxmox locally at home (`192.168.1.10:8006`) and remotely via a domain or reverse proxy (`pve.mydomain.com:443`):
- Enter your LAN address in **Primary Host/Port**.
- Enter your public address in **Fallback Host/Port**.
- Set your **Local Wi-Fi SSID** to skip LAN timeouts when you are on cellular data.
- Enable **Prefer primary on VPN** if you use WireGuard, Tailscale, or OpenVPN to reach the internal IP directly.

### 2. Reverse Proxy, Cloudflare Zero Trust & mTLS
- **Cloudflare Access**: Enter **CF-Access-Client-Id** and **CF-Access-Client-Secret** from your Service Token to pass through Zero Trust tunnels.
- **Custom HTTP Headers**: Add `Key: Value` pairs (proxy auth, custom tokens).
- **Client Certificate (mTLS)**: Authenticate against an mTLS reverse proxy using an **Android KeyChain alias** or a **PKCS#12 (`.p12` / `.pfx`)** bundle with its passphrase.

### 3. Wake-on-LAN (WOL)
- **Primary MAC Address**: Enter the host MAC (`AA:BB:CC:DD:EE:FF`) to wake your server from the Servers screen, a Glance widget, or the Android Quick Settings tile.
- **Multi-Node WOL**: On a cluster, add each node’s MAC (with optional broadcast IP and port) to wake a specific node or the entire cluster in one tap.

### 4. Notifications & PBS Display
- Toggle **per-server notifications** on or off.
- For PBS servers, configure the **Host Health** tab display mode (`Auto`, `Always`, `Hidden` — useful when PBS is co-located on the same host as PVE).

---

## 💾 Fleet Health Overview & Encrypted Export / Import *(Pro)*

- **Fleet Health Overview**: Automatically appears at the top of the Servers screen once you manage **3 or more servers**, summarizing online/offline counts and overall health.
- **Encrypted Export / Import**: From the top-right `⋮` menu on **Servers**, export all your profiles (including credentials and keys) into a passphrase-encrypted file for backups or switching phones.

---

## 🛠️ Troubleshooting Common Connection Errors

| Symptom | Likely Cause | Solution |
| :--- | :--- | :--- |
| **HTTP 401 Unauthorized** | Wrong realm (`pve` instead of `pam`), expired ticket, or malformed token | Verify `root` uses `pam`. Check `ID=SECRET` format and token validity. |
| **HTTP 403 Forbidden** | *Privilege Separation* enabled on token without an assigned role | In Proxmox, add an API Token Permission on `/` with role `PVEAdmin` (or `PVEAuditor` for read-only). |
| **SSL Error / Untrusted Certificate** | Self-signed or renewed certificate | Tap **Test Connection**, verify and pin the new SHA-256 fingerprint. |
| **Timeout Away from Home** | Local LAN IP unreachable on mobile data | Configure **Fallback Host/Port** and optionally your **Local Wi-Fi SSID**. |
| **Missing CPU / GPU Temperatures** | SSH not configured or `lm-sensors` missing on host | Configure **Tab 2 (SSH)** with `root` and install `lm-sensors` on the Proxmox node. |

---

Next: **[2. Creating VMs (QEMU) & LXC Containers →](create-vm-lxc.md)**
