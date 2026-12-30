# 2. Creating VMs (QEMU) & LXC Containers

[🇬🇧 English](create-vm-lxc.md) • [🇫🇷 Français](fr/create-vm-lxc.md) • [📚 Guide Index](index.md)

PVE Manager includes two guided creation wizards matching Proxmox VE’s full feature set: an **8-step Virtual Machine (QEMU) wizard** and a **6-step LXC Container wizard**, both with live ISO/template downloading and real-time task progress tracking.

---

## 💎 Free vs Pro — Guest Creation

| Capability | Free Tier | Lifetime Pro |
| :--- | :---: | :---: |
| **8-Step VM (QEMU) Creation Wizard** | ✅ Included | ✅ Included |
| **6-Step LXC Container Creation Wizard** | ✅ Included | ✅ Included |
| **Live ISO Catalog & Direct URL Download** | ✅ Included | ✅ Included |
| **Live Node LXC Appliance Catalog** | ✅ Included | ✅ Included |
| **Post-Creation Hardware / Config Editing** | ❌ *(Read-only)* | ✅ Included |
| **Post-Creation Guest Console (noVNC / SPICE / xterm)** | ❌ *(Host SSH only)* | ✅ Included |

> **Tip:** Both creation wizards are **100% available in the Free tier** on your Proxmox VE server. Set your desired CPU, RAM, disks, and network carefully during creation if you are on the Free tier.

---

## 🤔 VM (QEMU) vs LXC Container — Which Should You Choose?

| Criteria | Virtual Machine (QEMU/KVM) | LXC Container |
| :--- | :--- | :--- |
| **Isolation & Kernel** | Full hardware virtualization with its own OS kernel | Shares the Proxmox Linux host kernel (lightweight) |
| **Supported OS** | Linux, Windows 10/11/Server, BSD, appliances (OPNsense, TrueNAS) | Linux distributions only (Debian, Ubuntu, Alpine, Rocky, etc.) |
| **Performance & Footprint** | Higher RAM/CPU overhead | Near-native speed, starts in seconds, minimal RAM |
| **Best For** | Windows, firewalls/routers, Docker with full kernel isolation, PCI/GPU passthrough | Self-hosted Linux services, lightweight microservices, reverse proxies |

---

## 🖥️ Workflow A: Creating a Virtual Machine (8 Steps)

From the **Guests** screen, tap the **`+`** button and select **Create Virtual Machine (QEMU)**.

```mermaid
flowchart LR
    S1["1. General\n(Node, VMID, Name)"] --> S2["2. OS & ISO\n(Family, Catalog/URL)"]
    S2 --> S3["3. System\n(BIOS, EFI, TPM)"]
    S3 --> S4["4. Disks\n(Storage, Bus, Size)"]
    S4 --> S5["5. CPU\n(Sockets, Cores, Type)"]
    S5 --> S6["6. Memory\n(RAM, Ballooning)"]
    S6 --> S7["7. Network\n(Bridge, VLAN, Model)"]
    S7 --> S8["8. Confirm\n(Review & Live Deploy)"]
```

### Step 1 — General
- **Quick Presets**: Choose a baseline profile at the top to pre-fill sensible defaults.
- **Node**: Target Proxmox cluster node (automatically loads available storages, bridges, and existing ISOs for that node).
- **VMID**: Automatically selects the **next available VMID** starting at `100`. Navigation is blocked if you enter a conflicting VMID.
- **Name**: Automatically suggested based on the selected OS (e.g., `ubuntu-vm`, `win11-vm`) unless manually edited.
- **Optional Metadata & Lifecycle**: Resource Pool, Tags, Start at boot (`onboot`), Startup order/delay, Shutdown timeout, Deletion Protection, and Notes/Description.

### Step 2 — OS & ISO
- **OS Family**: `Linux`, `Windows`, `Appliance`, `Solaris`, or `Other`.
  - Selecting **Windows** automatically applies Windows 11 best practices: `q35` machine, `OVMF (UEFI)` BIOS, EFI disk with pre-enrolled Secure Boot keys, **TPM 2.0**, `SATA` boot disk, `E1000e` NIC, localtime RTC, USB Tablet, and 8 GB RAM / 64 GB disk defaults.
  - Selecting **Linux** applies `SeaBIOS`, `SCSI` VirtIO disk, and `VirtIO` NIC for maximum performance.
- **ISO Source Mode**:
  - **Catalog**: Pick from the curated catalog (Ubuntu, Debian, Fedora, Rocky, Windows 10/11/Server with language picker, OPNsense, TrueNAS, etc.). The Proxmox node downloads the ISO directly to your chosen ISO storage.
  - **Local**: Select an `.iso` already present on the node’s ISO storage.
  - **URL**: Paste any direct `.iso` download URL; Proxmox downloads it server-side.
  - **None**: Create the VM without installation media (useful for PXE or importing a disk image later).
- **Attach VirtIO-Win ISO *(Windows)***: Optionally mounts the VirtIO Windows drivers ISO on a second CD/DVD drive for paravirtualized disk/network drivers during Windows setup.

### Step 3 — System
- **Machine Type**: `i440fx` (legacy compatibility) or `q35` (modern PCIe, required for Windows 11 & PCIe passthrough).
- **BIOS**: `SeaBIOS` (legacy BIOS) or `OVMF (UEFI)` (adds an EFI disk; enable *Pre-Enrolled Keys* for Secure Boot).
- **TPM 2.0**: Required for Windows 11; choose the storage hosting the TPM state.
- **SCSI Controller**: `VirtIO SCSI single` (recommended for Linux and modern workloads).
- **QEMU Guest Agent**: Enable this checkbox (and install `qemu-guest-agent` inside the VM) so PVE Manager can display live IP addresses, run FSTrim, perform clean shutdowns, and browse files.

### Step 4 — Disks
- **Storage**: Target storage supporting VM disk images (`local-lvm`, ZFS, Ceph, NFS, etc.).
- **Bus / Device**: `SCSI` (recommended with VirtIO SCSI), `VirtIO Block`, `SATA`, or `IDE`.
- **Disk Size (GB)**: Enter or adjust the root disk capacity.
- **Performance Options**: Cache mode (`Default (No cache)` / `Write back`), **Discard** (TRIM support to reclaim space on thin storage), **SSD Emulation**, and **IO Thread** (for VirtIO SCSI single).

### Step 5 — CPU
- **Sockets & Cores**: Total vCPUs = `Sockets × Cores`.
- **CPU Type**: `host` (best performance & passes all host CPU flags, ideal for single-node or identical-CPU clusters) or `x86-64-v2-AES` (best compatibility for live migration across mixed-CPU nodes).
- **Optional**: Enable **NUMA** on multi-socket servers.

### Step 6 — Memory
- **Memory (MB)**: Maximum RAM allocated to the VM.
- **Ballooning Device & Minimum Memory**: Allows Proxmox to reclaim unused memory dynamically when the host is under memory pressure (requires the VirtIO Balloon driver on Windows).

### Step 7 — Network
- **Bridge**: Select a Linux bridge (e.g., `vmbr0`) or SDN VNet available on the target node.
- **Model**: `VirtIO (paravirtualized)` (fastest for Linux; requires driver on Windows) or `Intel E1000e` (works out of the box on Windows).
- **VLAN Tag**: Optional 802.1Q VLAN ID (`1–4094`).
- **Firewall**: Enable to apply Proxmox guest firewall rules to this interface.

### Step 8 — Confirm & Live Progress
- Review the full configuration summary. Tap any section to jump directly back to that step and edit a value.
- Toggle **Start after creation** if you want the VM to boot automatically once ready.
- Tap **Create**: the live progress dialog tracks (1) ISO download on Proxmox (if Catalog/URL mode was used) and (2) VM creation, with real-time logs and a minimize/cancel option.

---

## 📦 Workflow B: Creating an LXC Container (6 Steps)

From the **Guests** screen, tap **`+`** and select **Create LXC Container**.

```mermaid
flowchart LR
    L1["1. General\n(Privileges, Features,\nPassword/SSH)"] --> L2["2. Template\n(Live Node Catalog,\nLocal, or URL)"]
    L2 --> L3["3. Root Disk\n(rootfs + optional mp0)"]
    L3 --> L4["4. CPU & RAM\n(Cores, Memory, Swap)"]
    L4 --> L5["5. Network & DNS\n(Bridge, IPv4/IPv6)"]
    L5 --> L6["6. Confirm\n(Review & Live Deploy)"]
```

### Step 1 — General & Features
- **Node, VMID & Hostname**: Automatically selects the next free VMID and suggests a hostname matching the template.
- **Architecture**: `amd64` (standard x86_64) or `arm64` (for ARM Proxmox hosts).
- **Privilege Mode**:
  - **Unprivileged *(Recommended)***: Maps container UIDs to unprivileged host UIDs for strong security isolation.
  - **Privileged**: Only use if a specific workload strictly requires host-level UID mapping (e.g., direct kernel NFS/CIFS mounts).
- **Container Features**:
  - **`nesting`** *(Enabled by default)*: Required for modern `systemd` distributions and running Docker/Podman inside LXC.
  - **`keyctl`**: Recommended alongside `nesting` when running Docker in an unprivileged container.
  - **`fuse`**: Enables FUSE filesystems inside the container.
  - **`NFS` / `CIFS`**: Allows mounting network shares inside the container (typically requires a privileged container).
- **Root Access *(Mandatory)***: Proxmox requires either a **Root Password (minimum 5 characters)** or at least one **SSH Public Key** (`ssh-ed25519 ...` / `ssh-rsa ...`)—or both. The wizard blocks progression until one is provided.
- **Lifecycle**: Pool, Tags, Start at boot, Startup order/delay, Protection, Notes.

### Step 2 — Template
- **Catalog *(Live from your Proxmox Node)***: Loads the real Proxmox appliance index (`pveam available`) directly from your node, filtered by **family** (Debian, Ubuntu, Alpine, Rocky, Fedora, TurnKey, etc.) and **architecture**, with instant search.
- **Local**: Pick a `.tar.zst` / `.tar.gz` template already stored on your node’s `vztmpl` storage.
- **URL**: Paste a direct template archive URL to download onto the target storage.

### Step 3 — Root Disk & Optional Mount Point
- **Rootfs Storage & Size (GB)**: Choose a storage supporting container root disks (`local-lvm`, ZFS, Ceph, Directory).
- **Rootfs Options**: ACL mode (`default`, `enabled`, `disabled`), `noatime` (reduces disk writes), Disk Quotas, and Replication.
- **Optional Secondary Mount Point (`mp0`)**: Toggle **Add Mount Point** to attach an extra data volume directly at creation (e.g., `/mnt/data` on a separate storage pool).

### Step 4 — CPU & Memory
- **Cores**: Number of CPU cores available to the container.
- **Memory (MB)** & **Swap (MB)**: Configure RAM and Swap limits (e.g., `512 MB` RAM / `512 MB` Swap for lightweight services, `2048+ MB` for heavier stacks).

### Step 5 — Network & DNS
- **Bridge & VLAN Tag**: Select `vmbr0` or an SDN VNet and an optional VLAN ID.
- **IPv4 / IPv6 Configuration**:
  - **DHCP**: Automatic address assignment from your router.
  - **Static**: Enter IP in **CIDR notation** (e.g., `192.168.1.50/24`) plus **Gateway** (e.g., `192.168.1.1`).
  - **None / SLAAC**: Disable IPv6 or use router advertisement autoconfiguration.
- **DNS**: Leave blank to inherit the Proxmox host’s DNS settings, or specify a custom Search Domain and DNS server IPs.
- **Firewall**: Enable Proxmox firewall filtering on `eth0`.

### Step 6 — Confirm & Live Progress
- Verify every setting (tap any card to edit its step directly).
- Toggle **Start after creation** and tap **Create**.
- Watch real-time progress as Proxmox downloads the template (if needed) and provisions the container.

---

## 💡 Practical Recipes & Troubleshooting

- **Running Docker inside an LXC Container**: Keep **Unprivileged** enabled, enable **`nesting`** + **`keyctl`**, use Debian 12 or Ubuntu 24.04 template, and allocate at least `16 GB` rootfs + `2048 MB` RAM.
- **Windows 11 VM Best Practices**: Pick OS Family **Windows** in Step 2 so `q35`, `OVMF`, `EFI Disk`, and `TPM 2.0` are configured automatically. Enable **Attach VirtIO-Win ISO** if you switch the disk bus to `SCSI` or NIC to `VirtIO`.
- **ISO / Template Storage Not Listed**: Verify in Proxmox (**Datacenter → Storage**) that at least one storage has content type **ISO image** (for VMs) or **Container template** (for LXC) enabled on the target node.
- **Static IP Rejected in LXC Step 5**: Make sure to include the subnet prefix mask (e.g., `192.168.1.50/24`, not `192.168.1.50`).

---

Next: **[3. Resource Management (Guests, Cluster, Storage & Network) →](resource-management.md)**
