# 3. Resource Management (Guests, Cluster, Storage & Network)

[🇬🇧 English](resource-management.md) • [🇫🇷 Français](fr/resource-management.md) • [📚 Guide Index](index.md)

This guide covers day-to-day and advanced management of resources across your entire Proxmox infrastructure: **individual VM/LXC hardware**, **cluster & node capacity**, **storage & physical disks**, and **network, SDN & firewall**.

---

## 💎 Free vs Pro — Resource Management

| Resource Area | Free Tier | Lifetime Pro |
| :--- | :---: | :---: |
| **Guest Power Actions, Batch Ops, Clone, Snapshots, Local Backups** | ✅ Included | ✅ Included |
| **Guest Hardware, Disk, Network & Firewall Inspection** | ✅ Read-only | ✅ **Full Editing** |
| **Guest CPU / RAM / Ballooning / Swap Editing** | ❌ | ✅ Included |
| **Disk Resize, Move Disk, CD/DVD ISO Swap, LXC Mounts (`mp*`) & Devices (`dev*`)** | ❌ | ✅ Included |
| **PCI/GPU & USB Passthrough, System Controllers, Pending Changes Revert** | ❌ | ✅ Included |
| **Cloud-Init Editing, Guest Firewall Rules, VM/LXC Options & Notes Editing** | ❌ | ✅ Included |
| **Live Cluster Migration & Force Unlock** | ❌ | ✅ Included |
| **Dashboard Metrics (CPU, RAM, Swap, GPU, Disks), Services, Journal & APT** | ✅ Included | ✅ Included |
| **Node Drain, Failover Simulator, Health Runbooks, Access Audit** | ❌ | ✅ Included |
| **Storage / ZFS / Ceph / SMART Inspection** | ✅ Included | ✅ Included |
| **Storage Config Editing, `vzdump` Schedules, ZFS/Ceph Scrub** | ❌ | ✅ Included |
| **Network Bridges, SDN & Firewall Editing (`ifupdown2` Apply/Revert)** | ❌ | ✅ Included |

---

## 🧩 1. Managing Guest Resources (VM & LXC Detail)

Tap any VM or LXC container in **Guests** (or via the **Quick Switcher**) to open its detail view with dedicated tabs.

### Power, Lifecycle & Batch Operations
- **Header Actions**: Start, Shutdown (graceful ACPI/agent), Stop (forced), Reboot, Reset (VM), Clone (full or linked, including from a snapshot), Convert to Template, **Migrate** to another node *(Pro)*, **Watch Guest** *(Pro)*, and **Force Unlock** if a stuck lock remains after an interrupted task *(Pro)*.
- **Batch Multi-Select** *(Guests list)*: Long-press any guest to select multiple VMs/LXCs and run **Start**, **Shutdown**, **Stop**, **Reboot**, or **Backup** in parallel with live progress tracking.
- **Tags & Resource Pools**: Filter by tag or pool, edit guest tags, and create/delete resource pools directly from the Guests screen.

### Hardware & Resources Tab *(Editing requires Pro)*

```mermaid
flowchart TD
    Edit["Edit Resource\n(CPU / RAM / Disk / NIC / PCI / USB)"] --> Running{"Guest Running\n& Hotplug Supported?"}
    Running -- "Yes (e.g. Disk Resize, NIC link)" --> Applied["Applied Immediately"]
    Running -- "No (requires cold apply)" --> Pending["Shown in Pending Changes Card"]
    Pending --> Choice{"Next Action"}
    Choice -- "Apply" --> Reboot["Reboot / Stop+Start Guest"]
    Choice -- "Undo" --> Revert["Revert Single Key or Revert All"]
```

1. **Processor & Memory**:
   - Edit **Sockets**, **Cores**, **CPU Type**, **Memory (MB)**, and **Ballooning** (VM) or **Swap** (LXC).
2. **Disks & Storage**:
   - **Edit Disk**: Modify cache mode, discard, SSD emulation, backup inclusion, or I/O limits.
   - **Resize Disk**: Expand an existing disk by adding gigabytes online (remember to extend the partition/filesystem inside the guest OS afterward).
   - **Move Disk**: Migrate a virtual disk to another storage pool (e.g., from `local-lvm` to Ceph or ZFS), optionally deleting the source volume upon success.
   - **CD/DVD Drive (VM)**: Mount a different ISO, swap to empty media, or eject.
   - **LXC Mount Points (`mp0`–`mpN`) & Device Nodes (`dev0`–`devN`)**: Add, edit, or delete bind mounts and host device passthroughs (e.g., `/dev/dri/renderD128` for GPU transcoding in LXC).
   - **FSTrim**: Trigger `fstrim` (via QEMU Guest Agent on VMs or `pct fstrim` on LXC) to reclaim unused blocks on thin-provisioned storage.
3. **Network Interfaces (`net*`)**:
   - Edit bridge, VLAN tag, NIC model, MAC address, firewall toggle, rate limit, or link disconnect state.
4. **Hardware Passthrough & Controllers *(VM)***:
   - **Host PCI / GPU Passthrough (`hostpci*`)**: Browse physical PCI devices detected on the node, configure all-functions, ROM-Bar, PCI-Express, and Primary GPU flags.
   - **USB Passthrough (`usb*`)**: Pass host USB devices by Vendor/Product ID or physical port, with USB 3 support.
   - **System Controllers**: Edit BIOS, machine type, display/VGA adapter, and SCSI controller.
5. **Pending Changes Card**:
   - Whenever a modification cannot be hot-plugged on a running guest, PVE Manager displays a **Pending Changes** card listing the exact current vs pending values.
   - You can **Revert** an individual key, **Revert All**, or tap **Reboot to Apply**.
6. **QEMU Guest Agent Utilities *(VM)***:
   - Displays live guest IP addresses (with one-tap Ping), enables agent configuration if disabled, and lets you **Reset a Guest OS User Password** directly through the agent.

### Other Guest Management Tabs
- **Overview**: Real-time & historical charts (CPU, RAM, Disk I/O, Network), live IPs, and editable Markdown **Notes** (with clickable URLs / quick Web UI launch).
- **Apps & Services**: Inspect running services and check/apply pending OS package updates with live logs.
- **Firewall**: View and edit guest-level firewall rules and options *(editing Pro)*.
- **Options**: Boot order, Start at boot, Startup/Shutdown order, QEMU Guest Agent, RTC, Protection, LXC features (`nesting`, `keyctl`, `fuse`) *(editing Pro)*.
- **Cloud-Init *(VM)***: Configure user, password, SSH public keys, IP configuration, DNS, and regenerate the Cloud-Init drive *(Pro)*.
- **Snapshots**: Create snapshots (with optional RAM state for VMs), view the snapshot tree, **Rollback**, or delete.
- **Backups & Tasks**: Trigger on-demand backups (`vzdump`), restore backups (with advanced restore options in Pro), and inspect task logs.

---

## 📊 2. Cluster & Node Resources (Dashboard)

- **Customizable Dashboard**: Enter **Edit Mode** to reorder or toggle dashboard sections and pin your favorite VMs/LXCs.
- **Deep Metric Screens**: Tap **CPU**, **RAM**, **Swap**, **GPU**, or **Disk** gauge cards to open interactive pinch-to-zoom charts, top resource-consuming guests breakdown, and hardware sensors.
- **Multi-Node Comparison & Quorum**: Compare CPU/RAM utilization side by side across cluster nodes, monitor Corosync quorum, and inspect **High Availability (HA)** resources.
- **Node Administration**:
  - **Systemd Services**: Start, stop, restart, or reload Proxmox/host services.
  - **System Journal (`journalctl`)**: Filter live node logs by unit and severity.
  - **APT Updates**: Check pending host package updates and review changelogs.
  - **Certificates & Notifications**: Inspect TLS/ACME certificates and cluster notification targets.
- **Pro Cluster Operations *(Pro)***:
  - **Node Drain**: Safely evacuate running VMs/LXCs off a node before hardware maintenance.
  - **Cluster Failover Simulator**: Simulate losing a node to verify whether remaining nodes have sufficient CPU/RAM capacity.
  - **Access Audit & Health Runbooks**: Audit user/token permissions and follow guided remediation steps for detected cluster issues.

---

## 💾 3. Storage, Ceph, ZFS & Physical Disks

Open the **Storage** tab to inspect and administer node & cluster storage:
- **Storage Pools**: Browse `local`, `local-lvm`, ZFS, Ceph RBD/CephFS, NFS, SMB/CIFS, and PBS pools. Tap any storage to inspect its content (VM disks, CT volumes, ISOs, templates, backups) and **download ISOs/templates directly from a URL**.
- **ZFS Pools**: Inspect pool state (`ONLINE`/`DEGRADED`), vdev layout, errors, and start/stop a **ZFS Scrub** *(Pro)*.
- **Ceph Cluster**: Monitor health (`HEALTH_OK`/`WARN`/`ERR`), monitors, PGs, pool usage, and trigger **OSD Scrub / Deep Scrub** *(Pro)*.
- **Physical Disks & SMART**: Check NVMe/SATA/SAS temperature, SSD wearout percentage, serial numbers, and full raw SMART attributes.
- **Scheduled Backup Jobs (`vzdump`) *(Pro to edit/create)***: Inspect, create, edit, or trigger cluster backup schedules on demand.

---

## 🌐 4. Network, SDN & Firewall

Open the **Network** tab to manage host and cluster networking:
- **Linux Bridges & Physical NICs**: Inspect `vmbr*`, bonds, VLANs, and physical ports; edit interface settings *(Pro)* and **Apply** or **Revert** pending `ifupdown2` changes cleanly without dropping connectivity.
- **Guest Interconnections & Ping**: Visualize which VMs and LXCs are attached to each bridge/VNet and run live **Ping diagnostics** directly against any guest IP.
- **SDN (Software-Defined Networking)**: Browse and manage SDN Zones and VNets *(editing Pro)*.
- **Cluster & Node Firewall**: View and edit firewall rules, security groups, and options *(editing Pro)*, protected by PVE Manager’s **Anti-Lockout Analyzer** which warns you before creating a rule that could block port `8006` (API) or `22` (SSH).

---

Next: **[4. Consoles, PBS, Alerts, Widgets & Security →](advanced-features.md)**
