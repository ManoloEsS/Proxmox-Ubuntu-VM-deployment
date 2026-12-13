# Proxmox host

The hypervisor layer: Proxmox VE on a physical machine, hosting the Ubuntu
server VMs. This doc describes what the host needs and how it is laid out, in
terms of roles rather than specific models, so it applies to any hardware that
meets the requirements. The commands to build it are in the
[deployment guide](../deployment-guide.md); the build this was developed on is
recorded under [Reference build](#reference-build).

## Requirements

| Need | Minimum | Why |
|---|---|---|
| CPU | x86-64 with virtualization (Intel VT-x / AMD-V) | Proxmox runs KVM VMs |
| RAM | 8 GiB | Proxmox ~2 GiB, server VM 6 GiB |
| OS disk | Any disk, 64 GB or more | Proxmox itself and ISO images |
| VM disk | SSD, 256 GB or more | VM root disk 80 GiB, Samba data 100 GiB, template |
| Backup disk | Separate physical disk; an HDD is fine | Proxmox backups of the VMs |
| Display | A display output during installation | The installer is graphical |
| Network | Wired Ethernet; a router with DHCP reservations | Stable addresses |
| Accounts | A Tailscale account | Remote access and tailnet DNS |

### Disk roles

- **The OS disk and VM disk can be the same SSD.** With one SSD, the installer's
  `local-lvm` pool holds the VM disks; use `local-lvm` wherever the guide says
  `vm-storage`.
- **The backup disk must be a separate physical disk.** A backup on the disk it
  protects is lost with that disk. Its size should at least match the VM data
  being backed up, plus room for the retained copies.
- **Backups on the same host do not survive host-wide loss** (fire, theft,
  power damage). Keep an additional off-host copy of anything important.

## Design decisions

- **Proxmox runs directly on the hardware** and is kept dedicated to
  virtualization; services run in VMs, not on the host.
- **Ubuntu Server 24.04 LTS runs in a KVM VM**, cloned from a reusable cloud
  image template and configured on first boot by cloud-init. Ansible, run from
  the admin PC, does all later configuration.
- **VM disks live on SSD-backed LVM-thin storage** (`vm-storage`), which
  supports snapshots and fast clones. Snapshots are not backups.
- **Backups go to directory storage on the backup disk** (`backup-hdd`),
  unencrypted ext4, used only for backups. See [Backups](backups.md).
- **Guests are bridged to the LAN** through `vmbr0`, a Layer 2 Linux bridge, so
  each VM has its own MAC and IP address and the router treats it as a separate
  device. The VM does not route through the Proxmox host.
- **The management interface stays on the LAN.** It is never exposed to the
  internet; remote administration goes through Tailscale.
- **The storage names `vm-storage` and `backup-hdd` are fixed**, because the
  deployment guide's commands refer to them.

```mermaid
flowchart TD
    PC[Admin PC: Git, SSH, Ansible] --> LAN[Home LAN / router]
    LAN --> BR[Proxmox Linux bridge vmbr0]
    BR --> PVE[Proxmox host, static IP]
    BR --> VM[Ubuntu server VM, reserved IP]
    BR --> FUT[Future VMs and containers]
    T[Ubuntu cloud image template] -. clone .-> VM
```

## Firmware settings

Names and menu locations vary by vendor.

| Setting | Value |
|---|---|
| CPU virtualization (Intel VT-x, AMD SVM) | Enabled |
| IOMMU (VT-d / AMD-Vi) | Only needed for PCIe passthrough |
| Boot mode | UEFI |
| SATA mode | AHCI |
| Fast Boot | Disabled, if available |
| Restore after AC power loss | Power On, so the host restarts by itself |

## Installation

- Install on the OS disk only, with the default ext4/LVM layout. This erases
  that disk.
- Configure management networking on the wired interface, not Wi-Fi.
- Give the host a fully qualified name in the local domain (for example
  `pve.home.arpa`) and a static management address outside the router's
  dynamic DHCP range.
- Use the free no-subscription package repository; no paid subscription is
  needed. The subscription warning at login is expected.
- The web UI (`https://<PROXMOX_IP>:8006`, user `root`, realm Linux PAM) uses a
  self-signed certificate at first; check you are connecting to the right host
  before accepting it.

## Storage layout

| Storage | Type | Disk | Holds |
|---|---|---|---|
| `local` | Directory | OS disk | ISO images, templates (created by the installer) |
| `local-lvm` | LVM-thin | OS disk | Unused unless OS and VM disks are combined |
| `vm-storage` | LVM-thin | VM disk | VM and template disks |
| `backup-hdd` | Directory, ext4 | Backup disk | Proxmox backups only |

LVM-thin allocates physical space only as guests write, so virtual disk sizes
can add up to more than the pool. Monitor the pool's data and metadata usage
and leave headroom for snapshots.

`backup-hdd` is mounted with `nofail` and registered as a mount point in
Proxmox: a failed backup disk does not stop the host from booting, and backups
fail instead of silently filling the root filesystem when it is missing.

Disk device names (`/dev/sdX`) can change between boots. Identify disks by
model, capacity and serial before any destructive step, and never wipe a disk
that already holds a configured pool or backups.

## Networking and addressing

- The LAN is a single IPv4 subnet behind the home router, which provides DHCP
  and is the default gateway.
- `home.arpa` is the local DNS suffix. A suffix alone creates no DNS records;
  Pi-hole will hold them.
- Proxmox has a static management address. Each VM gets its address from the
  router through a DHCP reservation for its virtual MAC.

### Address convention

Match the last octet of a guest's address to its Proxmox ID (VM 100 →
`.100`). Templates such as 9000 are not running hosts and need no address.

| Last octet | Purpose |
|---|---|
| 1–19 | Network infrastructure |
| 20–39 | Physical servers and hypervisors |
| 40–99 | Personal devices |
| 100–149 | VMs |
| 150–179 | LXC containers |
| 180–254 | General DHCP |

Some routers require reservations to be inside their DHCP pool; others require
them outside it. Check that an address is free before reserving it.

## Capacity

Reserve about 2–3 GiB of RAM for Proxmox itself. CPU cores are shared between
guests, so on a small CPU, cores are usually the first limit. Start with the
server VM and add guests as needed.

## Reference build

The hardware this project was developed and tested on. It is one example that
meets the requirements, not a requirement itself.

| Component | Model |
|---|---|
| Motherboard | MSI MS-7B84 (2.0) |
| CPU | AMD Ryzen 3 2300X, 4 cores / 4 threads |
| RAM | 24 GB |
| GPU | AMD Radeon RX 570, needed only because the CPU has no integrated graphics |
| Network | Realtek Ethernet (`nic0`, r8169) |

| Role | Disk | Capacity | Storage |
|---|---|---:|---|
| OS disk | Lexar 256 GB SSD | 238.5 GiB | `local`, `local-lvm` |
| VM disk | WD Blue SA510 500 GB SATA SSD | 465.8 GiB | `vm-storage` (~452 GiB) |
| Backup disk | WDC WD10EZEX 1 TB HDD | 931.5 GiB | `backup-hdd` |

- **Firmware:** on this MSI board, SVM is under Overclocking → CPU Features.
  F10 saves; F11 opens the boot menu for the USB installer.
- **Host:** `pve.home.arpa` at `192.168.1.23/24`, gateway and initial DNS
  `192.168.1.1`, bridge `vmbr0`.
- **Guests:** VM 100 (`ubuntu-server`, 2 vCPU, 6 GiB RAM, 80 GiB root disk,
  100 GiB data disk) and VM 101 (`ubuntu-test`). Template 9000.

### Capacity plan for this build

| Guest | ID | vCPU | RAM | Disk |
|---|---:|---:|---:|---:|
| Ubuntu server | 100 | 2 | 6 GiB | 80 GiB + 100 GiB data |
| Ubuntu test | 101 | 2 | 2 GiB | 16 GiB + 2 GiB data |
| Debian lab (planned) | 102 | 2 | 2 GiB | 20 GiB |
| Monitoring (planned) | 152 | 1 | 1 GiB | 16 GiB |
| Ubuntu template | 9000 | — | none while stopped | 3.5 GiB |

With about 3 GiB for Proxmox, all of these together reserve about 14 GiB of
the 24 GB; the four-thread CPU is the likely bottleneck first.

## Hardware notes

Issues specific to the reference build. They are not part of the general
deployment and do not apply to other hardware.

### WD Blue SA510 SATA link resets

The SA510 had intermittent SATA link resets and I/O errors under Linux's
default link power management. Keeping the SATA link at `max_performance`
stopped them. The fix is a small boot-time service, deployed by its own
playbook in `proxmox_setup/`; see [SA510 link policy](sa510-link-policy.md).

It was added for this one disk. Its value to the project is the
troubleshooting it took: reading kernel logs, ruling out cables and ports,
running SMART tests, and finding and applying a targeted mitigation. Check the
[SA510 firmware
advisory](https://support-en.sandisk.com/app/answers/detailweb/a_id/50208/~/wd-blue-sa510-sata-ssd-critical-firmware-update)
before relying on this model for important data.

## Future

OpenTofu could later create VMs through a restricted Proxmox API token, with
cloud-init and Ansible continuing from there. It is not part of the current
deployment.

## References

- [Proxmox VE administration
  guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Proxmox ISO downloads](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
