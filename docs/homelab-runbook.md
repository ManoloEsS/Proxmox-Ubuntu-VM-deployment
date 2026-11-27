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
| Previous OS | Omarchy Linux, encrypted Btrfs on Lexar SSD |

### Physical disks and storage decisions

| Original device | Model | Capacity | Role |
|---|---|---:|---|
| `/dev/sda` | Lexar 256GB SSD | 238.5 GiB | Proxmox OS, ISO images, secondary VM storage |
| `/dev/sdc` | WD Blue SA510 2.5 500GB SATA SSD | 465.8 GiB | Primary VM storage, `vm-storage` (LVM-thin) |
| `/dev/sdb` | WDC WD10EZEX-07WN4A0 SATA HDD | 931.5 GiB | Existing encrypted personal data; preserved and not added to Proxmox storage |

Device letters can change. Always identify disks by model, capacity and serial before any destructive operation. The 1 TB disk is not a backup destination at present. There is no configured independent VM backup destination yet.

### Hardware discovery commands

Run on the original Linux installation or Proxmox as appropriate. The `pacman` command applies only to Arch/Omarchy, not Proxmox.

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
# Omarchy only, if smartmontools is absent
sudo pacman -S smartmontools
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
2. Select only the Lexar 256 GB SSD, using default ext4/LVM storage. This replaces Omarchy on that disk.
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

### Current versus target addresses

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

## 6. Ubuntu Server creation: reusable cloud-init template

This section records the command sequence used to create the observed template and VM. Individual historical command execution was not logged, but both resulting configurations were supplied and match the sequence. Do not rerun creation commands for existing VM IDs.

### 6.1 Download the cloud image (Proxmox shell)

```bash
mkdir -p /root/cloud-images
cd /root/cloud-images
wget https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-amd64.img
```

`mkdir -p` creates the image directory if needed. `cd` enters it. `wget` downloads Canonical's preinstalled Ubuntu 24.04 LTS AMD64 cloud image, rather than a bootable installation ISO. For future downloads, verify the image against Canonical's published checksums/signatures. The exact image build/checksum used here was not recorded.

### 6.2 Create the template VM

```bash
qm create 9000 \
  --name ubuntu-2404-template \
  --memory 2048 \
  --cores 2 \
  --cpu host \
  --net0 virtio,bridge=vmbr0 \
  --scsihw virtio-scsi-pci
```

| Option | Meaning |
|---|---|
| `qm create 9000` | Create VM with unique ID 9000 |
| `--name` | Human-readable VM name |
| `--memory 2048` | 2 GiB RAM |
| `--cores 2` | Two virtual CPU cores |
| `--cpu host` | Expose host CPU features; may constrain future migration to different CPUs |
| `--net0 virtio,bridge=vmbr0` | Paravirtual network adapter connected to LAN bridge |
| `--scsihw virtio-scsi-pci` | Paravirtual SCSI controller |

### 6.3 Import the Ubuntu disk

```bash
qm set 9000 \
  --scsi0 vm-storage:0,import-from=/root/cloud-images/ubuntu-24.04-server-cloudimg-amd64.img,discard=on,ssd=1
```

Imports the cloud image into `vm-storage` and attaches it as SCSI disk 0. `discard=on` permits guest discard/TRIM requests to reclaim thin-provisioned storage when supported; `ssd=1` presents the disk as non-rotational.

### 6.4 Configure cloud-init, boot and console

```bash
qm set 9000 --ide2 vm-storage:cloudinit
qm set 9000 --boot order=scsi0
qm set 9000 --serial0 socket --vga serial0
qm set 9000 --agent enabled=1
qm set 9000 --ipconfig0 ip=dhcp
```

- `ide2`: creates the cloud-init configuration drive (metadata, user data and network settings).
- `boot`: selects the imported Ubuntu disk as boot device.
- `serial0` / `vga`: configure a serial console suitable for cloud images.
- `agent`: enables Proxmox's guest-agent integration; it does not install the guest package.
- `ipconfig0`: requests DHCP for the first virtual interface.

### 6.5 Convert to template

```bash
qm template 9000
```

Converts VM 9000 into a reusable template. It should remain stopped and unbooted so each clone can perform fresh first-boot initialization. The observed template has a 3.5 GiB base disk, 2 GiB RAM and `template: 1`.

### 6.6 Clone Ubuntu Server (VM 100)

```bash
qm clone 9000 100 \
  --name ubuntu-server \
  --full 1 \
  --storage vm-storage
qm set 100 --memory 6144 --cores 2
qm resize 100 scsi0 80G
```

`qm clone` creates a new VM from the template; `--full 1` creates an independent disk copy. `qm set` allocates 6 GiB RAM and two vCPUs. `qm resize` expands the virtual disk to 80 GiB; verify filesystem expansion inside Ubuntu with `lsblk` and `df -h /` after boot.

### 6.7 Configure SSH and cloud-init

On the main PC:

```bash
ls -la ~/.ssh/
cat ~/.ssh/id_ed25519.pub
# Only if an appropriate key does not already exist:
ssh-keygen -t ed25519
```

The public key is installed in Ubuntu via cloud-init. Keep the private key on the main PC; protect it with a passphrase and SSH agent where practical. Never overwrite an existing key accidentally.

In Proxmox: **VM 100 → Cloud-Init**:

| Setting | Configured value |
|---|---|
| User | `manoloess` |
| Password | Configured; not recorded here |
| SSH public key | Ed25519 key configured; key material omitted |
| DNS domain | `home.arpa` |
| DNS server | `192.168.1.1` |
| IP config | DHCP |
| Upgrade packages | Previously recommended; actual setting not verified |

Regenerate Image before first boot, then start the VM using the web interface (or `qm start 100` for a stopped VM). Cloud-init applies initial settings inside the guest. Changing first-boot user/key settings after initialization may require additional guest-side configuration.

### 6.8 Verify the created VM and template

```bash
qm list
qm config 100
qm config 9000
```

`qm list` displays VM status and resource allocation; `qm config` displays persistent VM configuration. Recorded state:

| VM ID | Name | Status | Memory | Boot disk |
|---|---|---|---:|---:|
| 100 | ubuntu-server | running | 6144 MiB | 80 GiB |
| 9000 | ubuntu-2404-template | stopped/template | 2048 MiB | 3.5 GiB |

Relevant verified VM 100 configuration (password, key material and generated identifiers omitted):

```yaml
agent: enabled=1
boot: order=scsi0
ciuser: manoloess
cores: 2
cpu: host
ide2: vm-storage:vm-100-cloudinit,media=cdrom,size=4M
ipconfig0: ip=dhcp
memory: 6144
name: ubuntu-server
nameserver: 192.168.1.1
net0: virtio=BC:24:11:89:F2:38,bridge=vmbr0
scsi0: vm-storage:vm-100-disk-0,discard=on,size=80G,ssd=1
scsihw: virtio-scsi-pci
searchdomain: home.arpa
serial0: socket
vga: serial0
```

Ubuntu was observed in the router at `.39`, confirming LAN presence. SSH authentication, cloud-init completion, filesystem expansion and the guest agent are not yet verified.

## 7. Connecting from the main PC

Once the reservation is applied and `.100` is confirmed to belong to Ubuntu:

```bash
ssh root@192.168.1.23
ssh manoloess@192.168.1.100
```

The first connects to Proxmox; the second directly to Ubuntu. Until the migration is complete, use Ubuntu's observed address `.39` instead. Verify SSH host fingerprints on first connection (from the corresponding trusted console, `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`). An old host key associated with `.100` may trigger a warning after the address is reassigned; verify the new fingerprint before removing any stale known_hosts entry.

Optional main PC SSH configuration (`~/.ssh/config`), after migration:

```sshconfig
Host pve
    HostName 192.168.1.23
    User root

Host ubuntu-server
    HostName 192.168.1.100
    User manoloess
```

Then connect using `ssh ubuntu-server` or `ssh pve`. This is a proposed convenience, not an existing configuration.

Inside Ubuntu, verify initial provisioning:

```bash
cloud-init status --wait
python3 --version
lsblk
df -h /
sudo whoami
```

These confirm cloud-init completion, Python availability, disk/filesystem sizing and sudo privileges. Expected sudo output: `root`.

## 8. Ansible configuration management

Ansible runs on the main PC (control node), not the Ubuntu guest. The guest needs network connectivity, SSH authentication, a compatible Python interpreter and appropriate sudo access. Cloud-init handles the initial user, keys and network.

### 8.1 Test connectivity

On the main PC:

```bash
ansible --version
# Arch/Omarchy only, if not installed:
sudo pacman -S ansible
ansible all -i '192.168.1.100,' -u manoloess -m ansible.builtin.ping
ansible all -i '192.168.1.100,' -u manoloess -b -K -m ansible.builtin.command -a 'whoami'
```

The trailing comma makes the inline inventory a host list. Ansible ping validates SSH and Python execution, not ICMP. `-b` enables privilege escalation; `-K` requests the sudo password (may be unnecessary for passwordless cloud-image sudo). Expected results: `pong` and `root`. Use `.39` until the address change is verified.

### 8.2 Proposed repository structure

```text
homelab/
├── infrastructure/proxmox/     # Future OpenTofu configuration
├── cloud-init/                 # Initial provisioning definitions
├── ansible/
│   ├── ansible.cfg
│   ├── requirements.yml
│   ├── inventories/homelab/
│   │   ├── hosts.yaml
│   │   ├── group_vars/
│   │   └── host_vars/
│   ├── playbooks/
│   │   ├── bootstrap.yaml
│   │   └── site.yaml
│   └── roles/                  # common, users, ssh, security, docker, monitoring, backups
├── services/                   # Compose files and application configuration
├── docs/
│   └── homelab-runbook.md
├── .gitignore
└── README.md
```

`ansible/inventories/homelab/hosts.yaml` (target address, not yet verified):

```yaml
---
all:
  children:
    hypervisors:
      hosts:
        pve:
          ansible_host: 192.168.1.23
          ansible_user: root
    ubuntu_servers:
      hosts:
        ubuntu-server:
          ansible_host: 192.168.1.100
          ansible_user: manoloess
          ansible_python_interpreter: /usr/bin/python3
```

`ansible/ansible.cfg`:

```ini
[defaults]
inventory = inventories/homelab/hosts.yaml
roles_path = roles
host_key_checking = True
retry_files_enabled = False

[privilege_escalation]
become_method = sudo
become_user = root
```

Keep hypervisor and guest groups separate. Target `ubuntu_servers`, not `all`, for Ubuntu-specific playbooks.

### 8.3 Initial bootstrap playbook (proposed, not executed)

`ansible/playbooks/bootstrap.yaml`:

```yaml
---
- name: Bootstrap Ubuntu Server
  hosts: ubuntu_servers
  become: true
  gather_facts: false
  tasks:
    - name: Ensure Python is installed
      ansible.builtin.raw: |
        if command -v python3 >/dev/null 2>&1; then
          echo PYTHON_PRESENT
        else
          apt-get update &&
          apt-get install -y python3 python3-apt &&
          echo PYTHON_INSTALLED
        fi
      register: python_bootstrap
      changed_when: "'PYTHON_INSTALLED' in python_bootstrap.stdout"

    - name: Gather facts
      ansible.builtin.setup:

    - name: Install essential packages and guest agent
      ansible.builtin.apt:
        name:
          - python3
          - python3-apt
          - sudo
          - curl
          - git
          - ca-certificates
          - qemu-guest-agent
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Enable and start QEMU guest agent
      ansible.builtin.systemd_service:
        name: qemu-guest-agent
        enabled: true
        state: started
```

`raw` works without remote Python; normal Ansible modules generally require it. The Ubuntu cloud image should already have Python. The guest agent enables IP reporting and guest integration in Proxmox. Wait for cloud-init package operations to finish before running the playbook.

From `homelab/ansible/`:

```bash
ansible ubuntu_servers -m ansible.builtin.ping
ansible-playbook playbooks/bootstrap.yaml -K
ansible-playbook playbooks/site.yaml -K --check --diff
ansible-playbook playbooks/site.yaml -K
```

The site playbook and roles need to be implemented first; these commands are the planned workflow. Check mode is not fully supported by every module; avoid exposing secrets in diff output. Rerun deployments to verify idempotency. Keep networking, SSH and firewall changes staged to avoid locking yourself out.

Future roles can manage packages, users, sudo, SSH hardening, firewall, updates, Docker/Compose, systemd services, monitoring and backups. Keep secrets out of Git; use Ansible Vault or a dedicated secrets manager.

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

## 10. Deployment checklist

- [x] Select physical hardware and Proxmox architecture.
- [x] Prepare BIOS and install Proxmox on Lexar SSD (reported complete).
- [x] Establish management network at 192.168.1.23.
- [x] Configure free repositories (user proceeded to storage; exact final repository/update output not supplied).
- [x] Create SSD-backed `vm-storage` and verify active pools.
- [x] Preserve encrypted 1 TB HDD; defer backup storage.
- [x] Create Ubuntu 24.04 template 9000 and full clone VM 100.
- [x] Configure cloud-init user, SSH public key and DHCP.
- [x] Start VM; initially observed at 192.168.1.39 and now at 192.168.1.100.
- [ ] Verify SA510 firmware and full SMART health.
- [x] Assign 192.168.1.100 to Ubuntu; the user reports that the router reserves it for the VM's MAC address.
- [ ] Verify that Proxmox .23 is reserved or excluded from the router's DHCP allocation.
- [x] Verify SSH from the main PC, cloud-init completion, Python, disk expansion and sudo.
- [x] Test Ansible ping and Ansible sudo access from the main PC.
- [ ] Implement and run the bootstrap playbook.
- [ ] Confirm QEMU guest agent works (`qm agent 100 ping` on Proxmox).
- [ ] Decide whether Ubuntu should start automatically with host (`qm set 100 --onboot 1` if desired).
- [ ] Implement application/security roles and validate idempotency.
- [ ] Configure independent backups and test restoration.
- [ ] Introduce OpenTofu provisioning and version-control the infrastructure.

Latest verification: cloud-init reported `done`, Python 3.12.3 is available,
and the root filesystem has 77 GiB total with 75 GiB available on the 80 GiB
virtual disk. Ansible returned `pong`, and its sudo test returned `root`.
The previous .100 occupant's new address has not been recorded.

## References

These are reference links for future verification; this runbook is based on the setup conversation and supplied command output, not a fresh audit of the live host.

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- [Ansible documentation](https://docs.ansible.com/)
- [OpenTofu documentation](https://opentofu.org/docs/)
