# 4. Consoles, PBS, Alerts, Widgets & Security

[🇬🇧 English](advanced-features.md) • [🇫🇷 Français](fr/advanced-features.md) • [📚 Guide Index](index.md)

Beyond server setup, guest creation, and resource tuning, PVE Manager provides a full suite of operational tools for troubleshooting, backups, home screen monitoring, and device security.

---

## 💎 Free vs Pro — Operational Tools

| Capability | Free Tier | Lifetime Pro |
| :--- | :---: | :---: |
| **Host SSH Terminal (Bash, custom keys, quick commands)** | ✅ Included | ✅ Included |
| **Guest Consoles (`noVNC`, `SPICE`, `xterm.js`)** | ❌ | ✅ Included |
| **File Explorer (Node SFTP, LXC Exec, QEMU Agent)** | ✅ Included (where configured) | ✅ Included |
| **Proxmox Backup Server (PBS) Full Management** | ❌ *(Demo only)* | ✅ Included |
| **In-App Metric Alert Thresholds** | ✅ Included | ✅ Included |
| **Background Push Notifications, Quiet Hours & Webhooks** | ❌ | ✅ Included |
| **Glance Home Screen Widgets (PVE & PBS)** | ❌ | ✅ Included |
| **Biometric Lock, Offline Cache, Global Quick Switcher** | ✅ Included | ✅ Included |

---

## 💻 1. Terminal & Guest Consoles

### Native SSH Host Terminal *(Free & Pro)*
- Full VT100/ANSI terminal emulator connected directly via SSH (supporting Jump Hosts).
- **Custom Command Key Bar**: Quick access to `Esc`, `Ctrl`, `Alt`, `Tab`, arrow keys, pipes, and special symbols.
- **AZERTY / QWERTY Support** & **Keyboard Settings**: Tune keyboard mapping and font size for comfortable phone or tablet administration.
- **Quick Commands Sheet**: Save and run frequently used commands (e.g., `apt update`, `htop`, `zpool status`) in one tap.
- **Secure Text / Password Injection**: Paste passwords or long commands safely without clipboard leakage.

### Guest Consoles *(Pro)*
From any VM or LXC header, open the appropriate console:
- **`xterm.js`**: Fast serial/shell console ideal for LXC containers and Linux VMs with a serial terminal.
- **`noVNC`**: Full graphical framebuffer console with an interactive **virtual trackpad** overlay for precise clicking, dragging, and right-clicking on touchscreens.
- **`SPICE`**: Generates a `.vv` ticket and launches your installed Android SPICE client (e.g., aSPICE) seamlessly.

---

## 📁 2. File Explorer (SFTP, LXC & QEMU Agent)

Browse, inspect, and edit configuration files on your infrastructure without typing long paths:
- **Node SFTP Mode**: Uses your server’s SSH configuration to browse host files (e.g., `/etc/pve`, `/var/log`).
- **LXC Exec & QEMU Guest Agent Modes**: Browse files directly inside running containers or VMs.

---

## 🗄️ 3. Proxmox Backup Server (PBS) *(Pro)*

Add one or more PBS servers (port `8007`) to manage backups from the **PBS** tab:
- **Datastores**: Monitor capacity, deduplication ratio, garbage collection (GC) status, and toggle **Maintenance Mode** (`read-only` / `offline`).
- **Backups & Guided Restore**: Browse backup groups and snapshots, inspect files via the **Catalog Browser**, run **Verify**, **Prune/Forget**, or launch a **Guided Restore** back to a PVE node.
- **Jobs**: Track Sync, Verify, Prune, and Garbage Collection jobs and run them on demand.
- **Host Health**: Monitor PBS host CPU, RAM, load, disks, and services (with automatic colocation detection if PBS runs on the same host as PVE).

---

## 🔔 4. Background Alerts, Webhooks & Widgets *(Pro)*

Configure under **Servers → Options**:

### Metric Thresholds & Push Notifications
- Define warning thresholds for **CPU, RAM, Swap, Disk, SSD Wearout**, and **Stale Backup Age**.
- Enable **Background Checks (`WorkManager`)** on your chosen interval to alert you on:
  - High resource load
  - Failed Proxmox tasks
  - Completed backups & stale backups
  - Infrastructure health issues (quorum, Ceph/ZFS, SMART)
  - Unreachable servers
- Configure **Quiet Hours** so non-critical notifications stay silent overnight.

### Webhooks
- Forward background alerts automatically to **Discord**, **Slack**, **ntfy**, **Gotify**, **Telegram**, or any **Generic HTTP Webhook**, with optional Bearer token authentication.

### Glance Home Screen Widgets & Quick Settings Tiles
- **PVE & PBS Glance Widgets**: Add compact, horizontal, or large widgets to your Android home screen to monitor CPU/RAM/quorum, switch servers or nodes, trigger **Wake-on-LAN**, and control favorite VMs/LXCs (with offline cache fallback).
- **Android Quick Settings Tiles**: Pull down the Android notification shade for 1-tap **Quick SSH** and **Wake-on-LAN** tiles.

---

## 🔐 5. Security, Productivity & Offline Mode

- **Global Quick Switcher**: Instantly search and jump to any VM, LXC, node, storage, or server profile from anywhere in the app.
- **Biometric App Lock**: Require Fingerprint or Face Unlock on startup with configurable **Auto-Lock Timeout** (and optional control over whether widget quick actions work while locked).
- **Offline Cache Mode**: When a server is temporarily unreachable, an **Offline Mode** banner appears and lets you inspect the last cached state of your cluster, nodes, and guests.
- **Privacy & Diagnostics**: Toggle anonymous analytics/Crashlytics anytime in **Options → Security & Privacy**, and inspect or export anonymized diagnostic logs from **Options → Advanced Diagnostics** when reporting an issue.

---

[← Back to Guide Index](index.md)
