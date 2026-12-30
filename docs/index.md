# PVE Manager for Proxmox — User Guide

[🇬🇧 English](index.md) • [🇫🇷 Français](fr/index.md) • [🏠 Home](../README.md)

Welcome to the official user guide for **PVE Manager for Proxmox**. This documentation walks you step by step through connecting your Proxmox VE (PVE) and Proxmox Backup Server (PBS) hosts, creating Virtual Machines (QEMU) and LXC Containers, administering your resources, and getting the most out of the app’s advanced tools.

---

## 📚 Guide Contents

| Chapter | What You Will Learn |
| :--- | :--- |
| **[1. Getting Started & Adding Servers](getting-started-servers.md)** | Demo Mode, LAN discovery, API Token vs Password + 2FA, TLS certificate pinning, SSH & Jump Host, Fallback/Wi-Fi/VPN routing, Cloudflare Zero Trust, mTLS, Wake-on-LAN, and encrypted config export/import. |
| **[2. Creating VMs (QEMU) & LXC Containers](create-vm-lxc.md)** | Detailed walkthrough of the 8-step VM wizard, the 6-step LXC wizard, Windows 11 & Docker recipes, live ISO/template downloads, and VM vs LXC comparison. |
| **[3. Resource Management (Guests, Cluster, Storage & Network)](resource-management.md)** | CPU/RAM editing, disks (Resize & Move), LXC mount points, PCI/GPU & USB passthrough, Pending Changes, Cloud-Init, Snapshots, HA/Failover/Drain, ZFS/Ceph/SMART, SDN & Firewall. |
| **[4. Consoles, PBS, Alerts, Widgets & Security](advanced-features.md)** | SSH terminal, noVNC/SPICE/xterm.js consoles, SFTP File Explorer, Proxmox Backup Server (PBS), Glance widgets, background alerts & webhooks, biometric lock, and offline cache. |

---

## 💎 Free vs Pro at a Glance

**PVE Manager for Proxmox** follows a **no-subscription** model: a permanent free tier for managing your daily homelab, and a **one-time Lifetime Pro purchase** (compatible with Google Play Family Sharing).

| Feature Area | Free Tier (Forever) | Lifetime Pro (One-Time Purchase) |
| :--- | :--- | :--- |
| **Demo Mode** | Full simulated PVE + PBS environment | Full simulated PVE + PBS environment |
| **Proxmox VE Servers** | **1 PVE server** (full view of cluster & nodes) | **Unlimited PVE servers** + Fleet Health Overview |
| **Proxmox Backup Server (PBS)** | Demo Mode preview only | **Unlimited PBS servers** (datastores, backups, jobs, guided restore) |
| **VM & LXC Creation** | Full 8-step VM and 6-step LXC creation wizards | Full 8-step VM and 6-step LXC creation wizards |
| **Guest Lifecycle & Monitoring** | Start, Stop, Shutdown, Reboot, batch actions, clone, snapshots, local backups, live metrics | Everything in Free + **Cluster Migration**, **Guest Watch**, **Force Unlock**, **Quick Web UI launch** |
| **Guest Hardware & Config Editing** | Read-only inspection of hardware, network, firewall, and options | **Full Editing**: CPU/RAM, disks (Resize & Move Disk), LXC mounts/devices, PCI/USB passthrough, Cloud-Init, Firewall, Options, Notes, Pending Changes revert |
| **Host SSH Terminal** | Full native Bash SSH terminal & hardware sensors | Host SSH + **Guest Consoles** (`noVNC`, `SPICE`, `xterm.js`) |
| **Cluster & Node Operations** | Dashboard, metrics, services, journal logs, APT updates | Everything in Free + **Node Drain**, **Failover Simulator**, **Health Runbooks**, **Access Audit** |
| **Storage & Network Editing** | Read-only inspection of ZFS, Ceph, SMART disks, bridges, SDN, Firewall & Ping | **Full Editing**: storage config, `vzdump` schedules, ZFS/Ceph scrub, Linux bridges (`ifupdown2`), SDN & Firewall rules |
| **Automation, Widgets & Backup** | In-app visual metric alert thresholds | **Background Push Notifications (WorkManager) & Webhooks**, **Glance Home Screen Widgets**, **Encrypted Config Export/Import** |

---

## 🔒 100% Local Zero-Cloud Architecture

Every API call, SSH session, and SFTP transfer happens **directly between your Android device and your Proxmox infrastructure**. Your passwords, API tokens, SSH private keys, and PKCS#12 certificates stay encrypted locally using the **Android Keystore**.

---

## 🧭 Quick Jump

- **First time here?** Start with [Getting Started & Adding Servers](getting-started-servers.md).
- **Ready to deploy a workload?** Head to [Creating VMs & LXC Containers](create-vm-lxc.md).
- **Need to tune hardware or cluster resources?** Read [Resource Management](resource-management.md).
- **Looking for consoles, PBS, or widgets?** Explore [Consoles, PBS, Alerts, Widgets & Security](advanced-features.md).
