# Homelab infrastructure runbook

**Date:** 2026-11-27  
**Purpose:** Build a reproducible home lab for Linux administration, virtualization, networking, Ansible and infrastructure as code.

## 1. Architecture and design decisions

- Proxmox VE runs directly on the physical hardware; keep the hypervisor dedicated to virtualization.
- Ubuntu Server 24.04 LTS runs in a KVM virtual machine rather than directly on the hardware.
- Use a reusable Ubuntu cloud image template, cloud-init for initial provisioning, and Ansible from the main PC for OS and application configuration.
- Introduce OpenTofu later for automated VM provisioning through the Proxmox API. It is not required for the current setup.
- Use a bridged LAN connection (`vmbr0`), so guests have independent MAC and IP addresses.
- Keep the existing encrypted 1 TB HDD intact. Do not initialize, wipe or format it.
- Prefer SSD-backed LVM-thin for VM disks, snapshots and cloning. Snapshots are not independent backups.

```mermaid
flowchart TD
    PC[Main PC: Git, SSH, Ansible, future OpenTofu] --> LAN[Home LAN / router]
    LAN --> BR[Proxmox Linux bridge vmbr0]
    BR --> PVE[Proxmox host: 192.168.1.23]
    BR --> VM[Ubuntu VM 100: planned 192.168.1.100]
    BR --> FUT[Future VMs and containers]
    T[Ubuntu template 9000] -. clone .-> VM
```

## 2. Physical hardware

| Component | Configuration |
|---|---|
| Motherboard | MSI MS-7B84 (2.0); exact retail variant not verified |
| CPU | AMD Ryzen 3 2300X, 4 cores / 4 threads, up to 4.0 GHz |
| RAM | 24 GB installed; 23.41 GiB reported usable before reinstall |
| GPU | AMD Radeon RX 570; retain initially because the CPU lacks integrated graphics |
| Network | Realtek Ethernet (`nic0`, r8169); Wi-Fi `wlp39s0` unused |
| Previous OS | Linux, encrypted Btrfs on Lexar SSD |

### Physical disks and storage decisions

| Original device | Model | Capacity | Role |
|---|---|---:|---|
| `/dev/sda` | Lexar 256GB SSD | 238.5 GiB | Proxmox OS, ISO images, secondary VM storage |
| `/dev/sdc` | WD Blue SA510 2.5 500GB SATA SSD | 465.8 GiB | Primary VM storage, `vm-storage` (LVM-thin) |
| `/dev/sdb` | WDC WD10EZEX-07WN4A0 SATA HDD | 931.5 GiB | Existing encrypted personal data; preserved and not added to Proxmox storage |

Device letters can change. Always identify disks by model, capacity and serial before any destructive operation. The 1 TB disk is not a backup destination at present. There is no configured independent VM backup destination yet.

### Hardware discovery commands

Run on the original Linux installation or Proxmox as appropriate.

```bash
lsblk
lsblk -d -o NAME,SIZE,MODEL,TRAN,ROTA
lsblk -f
sudo fdisk -l
sudo dmidecode -t baseboard -t bios
sudo dmidecode -t memory
lscpu
grep -c svm /proc/cpuinfo
ip -br link
lspci | grep -i ethernet
```

- `lsblk` displays disks, partitions and mounts; `ROTA=0` generally means SSD and `ROTA=1` means rotational HDD. `lsblk -f` displays filesystem signatures, including LUKS.
- `fdisk -l` lists partition tables without changing them.
- `dmidecode` reports motherboard, firmware and memory information; `lscpu` reports CPU capabilities; `svm` indicates AMD virtualization extensions exposed to Linux.
- `ip -br link` and `lspci` identify network interfaces and Ethernet hardware.

```bash
# Install smartmontools if absent: apt on Ubuntu/Proxmox, dnf on Fedora
# On Proxmox, run as root; omit sudo if necessary
smartctl -H -A /dev/sda
smartctl -H -A /dev/sdb
smartctl -H -A /dev/sdc
smartctl -x /dev/sda
smartctl -x /dev/sdb
smartctl -x /dev/sdc
```

SMART commands inspect health and attributes. All disks were reported as SMART PASSED in the Proxmox UI, but full SMART results and SA510 firmware verification were not supplied. Check the [SA510 firmware advisory](https://support-en.sandisk.com/app/answers/detailweb/a_id/50208/~/wd-blue-sa510-sata-ssd-critical-firmware-update) before relying on that SSD for important workloads.

## 3. BIOS and Proxmox installation

### BIOS preparation

The MSI BIOS preparation was reported complete. Individual setting values were not independently recorded.

| Setting | Recommended value |
|---|---|
| SVM Mode | Enabled (AMD virtualization) |
| IOMMU | Enabled if planning PCIe passthrough; optional for ordinary VMs |
| Boot mode | UEFI |
| SATA mode | AHCI |
| Fast Boot | Disabled if available |
| Restore after AC Power Loss | Power On if automatic restart is desired |
| CPU power management | Auto/default; no overclocking needed |

SVM is generally under Overclocking → CPU Features on this MSI BIOS. Save with F10; use F11 to select the UEFI USB installer. Download: <https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso>.

### Installation decisions

1. Boot the graphical Proxmox installer.
2. Select only the Lexar 256 GB SSD, using default ext4/LVM storage. This replaces the previous OS on that disk.
3. Configure the root password and management networking.
4. Use the Ethernet interface, not Wi-Fi.

| Management parameter | Value |
|---|---|
| Hostname | `pve.home.arpa` (short name `pve` observed; FQDN recommended during install) |
| Management IP | `192.168.1.23/24` |
| Gateway | `192.168.1.1` |
| DNS | `192.168.1.1` |
| Bridge | `vmbr0` |
| Web UI | `https://192.168.1.23:8006` |
| Login | `root`, Linux PAM realm |

The web interface initially uses a self-signed certificate. Verify the host before accepting its certificate. Do not expose the management interface directly to the internet.

### Free package repositories

No paid subscription is required for this homelab. Under **Node → Updates → Repositories**, disable the Proxmox enterprise repository and unused Ceph enterprise repository (Ceph Tentacle was shown), enable the official no-subscription repository, and retain the Debian main, updates and security repositories. The no-subscription warning and login subscription popup are expected.

Run in the Proxmox shell:

```bash
apt update
apt full-upgrade
reboot
```

`apt update` refreshes package indexes; `apt full-upgrade` applies upgrades and dependency changes (review the proposed changes); `reboot` restarts the host. Future host reboots interrupt running guests unless migrated or shut down appropriately. Exact installed Proxmox release and update output were not recorded.

## 4. Proxmox storage setup

The installer created `local` (directory storage for ISO images/templates) and `local-lvm` (LVM-thin guest disks) on the Lexar SSD.

For the 500 GB SSD, the following GUI procedure was completed:

1. Node → Disks: identify WD Blue SA510 by model and capacity.
2. Confirm old data is no longer needed; wipe only that SSD.
3. Node → Disks → LVM-Thin → Create: Thinpool.
4. Select the 500 GB SSD, name it `vm-storage`, enable Add Storage, and create.

**Do not repeat the wipe procedure on an already configured pool. Never wipe the 1 TB HDD.**

Verification on Proxmox:

```bash
pvesm status
ip -br addr
```

Recorded storage output:

| Storage | Type | Total (KiB) | Used (KiB) | Status |
|---|---|---:|---:|---|
| local | dir | 71017632 | 5146652 | active |
| local-lvm | lvmthin | 148086784 | 0 | active |
| vm-storage | lvmthin | 473604096 | 4688680 | active |

`vm-storage` has about 451.66 GiB capacity. LVM-thin allocates physical space as guests write data; monitor data and metadata capacity and leave headroom for snapshots. Virtual disk sizes are not necessarily physical usage.

### Preserved encrypted HDD

The HDD was identified as a LUKS encrypted device and is not part of a Proxmox storage pool. Leave unmounted until needed. Optional non-destructive inspection:

```bash
lsblk -f
cryptsetup luksDump /dev/sdb
```

Confirm the device identity first. Unlocking or passing the HDD through to Ubuntu can be considered later, after verifying the encryption credentials, filesystem and backups. Do not allow host and guest to mount the same writable filesystem simultaneously. Raw disk passthrough data needs a separate backup strategy.

## 5. Homelab networking and addressing

### Network design

- LAN: `192.168.1.0/24` (subnet mask `255.255.255.0`).
- Default gateway and initial DNS: `192.168.1.1`.
- Local DNS suffix: `home.arpa` (a suffix alone does not create DNS records).
- Physical Ethernet `nic0` is connected to `vmbr0`, a Layer 2 Linux bridge.
- Proxmox has a static management IP. Ubuntu has a separate virtual MAC address and receives its IP from the router via DHCP.
- The VM does not need Proxmox as a gateway, and the host's management IP does not determine the VM's address. Both depend on the physical host and network connectivity.

### Address allocation convention (planned)

Match the last octet of a VM's LAN IP address to its Proxmox VM ID. For example, VM 100 → `192.168.1.100`. Keep permanent addresses reserved on the router. For future LXC containers, IDs 150–179 can match their address octets as well; earlier examples using IDs 200–202 are superseded by this proposed convention. Templates such as 9000 are not running hosts and need no IP reservation.

| Range (last octet) | Proposed purpose |
|---|---|
| 1–19 | Network infrastructure |
| 20–39 | Physical servers and hypervisors |
| 40–99 | Personal devices |
| 100–149 | VMs |
| 150–179 | LXC containers |
| 180–254 | General DHCP / expansion |

This is an addressing plan, not a verified router DHCP configuration. Existing devices do not yet conform to it. Reserve or exclude static addresses as supported by the router and avoid conflicts with DHCP leases. Some routers require reservations to be inside their DHCP pool.

### Previously recorded versus target addresses

This table is historical: Ubuntu now uses `.100`, reserved for its virtual MAC. The previous occupant's new address has not been recorded.

| Device | ID | Current observed IP | Target IP | MAC |
|---|---:|---|---|---|
| Router | — | 192.168.1.1 | unchanged | — |
| Proxmox (`pve`, router label `TLALOCH`) | — | 192.168.1.23 | 192.168.1.23 | 00:D8:61:79:FC:7D (router record; verify bridge MAC) |
| Ubuntu Server | 100 | 192.168.1.39 | 192.168.1.100 | BC:24:11:89:F2:38 |
| HOMEBASE | — | 192.168.1.100 | TBD, move to an unused address first | 0E:C0:00:4D:8B:54 |
| Ubuntu template | 9000 | none | none | no reservation |
| Future Ubuntu dev | 101 | — | 192.168.1.101 | generated when cloned |
| Future Debian lab | 102 | — | 192.168.1.102 | generated when cloned |

The user intends to relocate the device occupying `.100` and assign `.100` to Ubuntu. The router identifies that occupant as HOMEBASE; the user's reference to “n9” has not been independently matched to HOMEBASE. Confirm the intended device before changing it. No new HOMEBASE address has been selected.

### Apply reservations safely

1. Identify the device currently occupying `.100`, move it to an available address, renew its lease and verify it no longer uses `.100`. Update any clients relying on its old address.
2. Verify `.100` is free in the router and not configured statically on another device.
3. Reserve `.100` for Ubuntu's MAC address. Keep Proxmox's `.23` static and reserve/exclude it as appropriate.
4. Reboot the Ubuntu guest or renew its DHCP lease; verify the new address before updating Ansible inventory.

```bash
# Proxmox shell: confirm management MAC and network
cat /sys/class/net/vmbr0/address
ip -br addr
# Reboot the guest only
qm reboot 100
```

If the guest reboot command cannot complete, use a normal `sudo reboot` from the Ubuntu console. In Ubuntu:

```bash
ip -br addr
hostname -I
ip route
```

These show IP addresses and the routing table. The previously observed `tap100i0` is the virtual NIC on the Proxmox side for VM 100.

## 9. Future capacity and maintenance

| Guest | Proposed ID | vCPU | RAM | Disk |
|---|---:|---:|---:|---:|
| Ubuntu Server (existing) | 100 | 2 | 6 GiB | 80 GiB |
| Ubuntu development | 101 | 2 | 4 GiB | 40 GiB |
| Debian lab | 102 | 2 | 2 GiB | 20 GiB |
| DNS / AdGuard Home | 150 | 1 | 512 MiB | 4 GiB |
| Tailscale | 151 | 1 | 512 MiB | 4 GiB |
| Monitoring | 152 | 1 | 1 GiB | 16 GiB |
| Ubuntu template | 9000 | — | 0 while stopped | 3.5 GiB currently |

Reserve approximately 3 GiB for Proxmox. Running all proposed guests would reserve approximately 17 GiB including the host, leaving about 6.41 GiB of the originally reported usable RAM before further overhead. CPU cores are shared; the four-thread CPU is likely to become the first compute bottleneck. Start with the main VM and add guests as needed.

### Backup plan (deferred)

The 1 TB disk is preserved; do not use it for a new backup filesystem. Arrange a separate external drive, NAS or backup server. When a destination is available, configure Datacenter → Backup with snapshot mode, ZSTD compression and retention based on actual capacity (initial proposal: 7 daily, 4 weekly, 2 monthly). Test restores. Back up persistent data and secrets separately where necessary.

### Future infrastructure as code

OpenTofu can provision VMs through a suitably restricted Proxmox API token; cloud-init supplies initial access and Ansible configures the guest. Keep state files and credentials protected. The eventual workflow is `tofu apply` followed by `ansible-playbook playbooks/site.yaml`, once those definitions exist. Neither command is currently a complete deployment workflow.

## References

These are reference links for future verification; this runbook is based on the setup conversation and supplied command output, not a fresh audit of the live host.

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- [Ansible documentation](https://docs.ansible.com/)
- [OpenTofu documentation](https://opentofu.org/docs/)
