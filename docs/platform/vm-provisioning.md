# Ubuntu Server VM provisioning and access

This document records VM allocation, cloud-init provisioning and initial access
before Ansible configuration. For hypervisor installation and storage, see
[Proxmox](proxmox.md). For the separate Samba test VM and its observed tests,
see [Samba test VM](../../legacy/07_samba-test-vm.md).

## 5. Homelab networking and addressing

### Network design

- LAN: `192.168.1.0/24` (subnet mask `255.255.255.0`).
- Default gateway and initial DNS: `192.168.1.1`.
- Local DNS suffix: `home.arpa` (a suffix alone does not create DNS records).
- Physical Ethernet `nic0` is connected to `vmbr0`, a Layer 2 Linux bridge.
- Proxmox has a static management IP. Ubuntu has a separate virtual MAC address
  and receives its IP from the router via DHCP.
- The VM does not need Proxmox as a gateway, and the host's management IP does
  not determine the VM's address. Both depend on the physical host and network
  connectivity.

### Address allocation convention (planned)

Match the last octet of a VM's LAN IP address to its Proxmox VM ID. For example,
VM 100 → `192.168.1.100`. Keep permanent addresses reserved on the router. For
future LXC containers, IDs 150–179 can match their address octets as well;
earlier examples using IDs 200–202 are superseded by this proposed convention.
Templates such as 9000 are not running hosts and need no IP reservation.

| Range (last octet) | Proposed purpose |
|---|---|
| 1–19 | Network infrastructure |
| 20–39 | Physical servers and hypervisors |
| 40–99 | Personal devices |
| 100–149 | VMs |
| 150–179 | LXC containers |
| 180–254 | General DHCP / expansion |

This is an addressing plan, not a verified router DHCP configuration. Existing
devices do not yet conform to it. Reserve or exclude static addresses as
supported by the router and avoid conflicts with DHCP leases. Some routers
require reservations to be inside their DHCP pool.

### Previously recorded versus target addresses

This table records the earlier state. Ubuntu now uses `.100`, reserved for its
virtual MAC; the previous occupant's new address has not been recorded.

| Device | ID | Current observed IP | Target IP | MAC |
|---|---:|---|---|---|
| Router | — | 192.168.1.1 | unchanged | — |
| Proxmox (`pve`, router label `TLALOCH`) | — | 192.168.1.23 | 192.168.1.23 | 00:D8:61:79:FC:7D (router record; verify bridge MAC) |
| Ubuntu Server | 100 | 192.168.1.39 | 192.168.1.100 | BC:24:11:89:F2:38 |
| HOMEBASE | — | 192.168.1.100 | TBD, move to an unused address first | 0E:C0:00:4D:8B:54 |
| Ubuntu template | 9000 | none | none | no reservation |
| Ubuntu Samba test | 101 | 192.168.1.58, dynamic DHCP at last check | not reserved | BC:24:11:8F:97:78 |
| Future Debian lab | 102 | — | 192.168.1.102 | generated when cloned |

The router identified the previous `.100` occupant as HOMEBASE; the user's
reference to “n9” has not been independently matched to HOMEBASE.

### Reservation procedure (historical)

1. Identify the device currently occupying `.100`, move it to an available
   address, renew its lease and verify it no longer uses `.100`. Update any
   clients relying on its old address.
2. Verify `.100` is free in the router and not configured statically on another
   device.
3. Reserve `.100` for Ubuntu's MAC address. Keep Proxmox's `.23` static and
   reserve/exclude it as appropriate.
4. Reboot the Ubuntu guest or renew its DHCP lease; verify the new address
   before updating Ansible inventory.

```bash
# Proxmox shell: confirm management MAC and network
cat /sys/class/net/vmbr0/address
ip -br addr
# Reboot the guest only
qm reboot 100
```

If the guest reboot command cannot complete, use a normal `sudo reboot` from the
Ubuntu console. In Ubuntu:

```bash
ip -br addr
hostname -I
ip route
```

These show IP addresses and the routing table. The previously observed
`tap100i0` is the virtual NIC on the Proxmox side for VM 100.

## 6. Ubuntu Server creation: reusable cloud-init template

This section records the command sequence used to create the observed template
and VM. Individual historical command execution was not logged, but both
resulting configurations were supplied and match the sequence. Do not rerun
creation commands for existing VM IDs.

### 6.1 Download the cloud image (Proxmox shell)

```bash
IMG=ubuntu-24.04-server-cloudimg-amd64.img
mkdir -p /root/cloud-images
cd /root/cloud-images
wget "https://cloud-images.ubuntu.com/releases/24.04/release/$IMG"
```

`mkdir -p` creates the image directory if needed. `cd` enters it. `wget`
downloads Canonical's preinstalled Ubuntu 24.04 LTS AMD64 cloud image, rather
than a bootable installation ISO. For future downloads, verify the image against
Canonical's published checksums/signatures. The exact image build/checksum used
here was not recorded.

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
IMG_PATH=/root/cloud-images/ubuntu-24.04-server-cloudimg-amd64.img
qm set 9000 \
  --scsi0 "vm-storage:0,import-from=$IMG_PATH,discard=on,ssd=1"
```

Imports the cloud image into `vm-storage` and attaches it as SCSI disk 0.
`discard=on` permits guest discard/TRIM requests to reclaim thin-provisioned
storage when supported; `ssd=1` presents the disk as non-rotational.

### 6.4 Configure cloud-init, boot and console

```bash
qm set 9000 --ide2 vm-storage:cloudinit
qm set 9000 --boot order=scsi0
qm set 9000 --serial0 socket --vga serial0
qm set 9000 --agent enabled=1
qm set 9000 --ipconfig0 ip=dhcp
```

- `ide2`: creates the cloud-init configuration drive (metadata, user data and
  network settings).
- `boot`: selects the imported Ubuntu disk as boot device.
- `serial0` / `vga`: configure a serial console suitable for cloud images.
- `agent`: enables Proxmox's guest-agent integration; it does not install the
  guest package.
- `ipconfig0`: requests DHCP for the first virtual interface.

### 6.5 Convert to template

```bash
qm template 9000
```

Converts VM 9000 into a reusable template. It should remain stopped and unbooted
so each clone can perform fresh first-boot initialization. The observed template
has a 3.5 GiB base disk, 2 GiB RAM and `template: 1`.

### 6.6 Clone Ubuntu Server (VM 100)

```bash
qm clone 9000 100 \
  --name ubuntu-server \
  --full 1 \
  --storage vm-storage
qm set 100 --memory 6144 --cores 2
qm resize 100 scsi0 80G
```

`qm clone` creates a new VM from the template; `--full 1` creates an independent
disk copy. `qm set` allocates 6 GiB RAM and two vCPUs. `qm resize` expands the
virtual disk to 80 GiB; verify filesystem expansion inside Ubuntu with `lsblk`
and `df -h /` after boot.

### 6.7 Configure SSH and cloud-init

On the main PC:

```bash
ls -la ~/.ssh/
cat ~/.ssh/id_ed25519.pub
# Only if an appropriate key does not already exist:
ssh-keygen -t ed25519
```

The public key is installed in Ubuntu via cloud-init. Keep the private key on
the main PC; protect it with a passphrase and SSH agent where practical. Never
overwrite an existing key accidentally.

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

Regenerate Image before first boot, then start the VM using the web interface
(or `qm start 100` for a stopped VM). Cloud-init applies initial settings inside
the guest. Changing first-boot user/key settings after initialization may
require additional guest-side configuration.

### Future Linux VMs: password-required sudo

Proxmox's generated cloud-init configuration for VM 100 granted `manoloess`
passwordless sudo. A later sudoers rule was added inside VM 100 to require a
password; both password-required sudo and interactive access were verified.
This guest-side change does not alter template 9000 or future clones.

For future Linux VMs, require interactive administrative users to authenticate
for sudo. Passwordless exceptions require an explicit, documented decision.
Configure and verify this manually immediately after creating each VM, before
running Ansible or deploying services:

1. Create the VM with a named administrative user, SSH public key and a usable
   account password. Future Ubuntu VMs will use `manoloess` and the existing
   main PC public key; password choice and secure storage are separate
   decisions.
2. Confirm SSH and Proxmox console access. Keep a working session open as a
   recovery path and verify that the account password is known.
3. Inspect the effective sudo policy and relevant sudoers files; do not assume
   the image requires a password. If needed, make a validated sudoers change
   that requires authentication without removing the user's intended access.
4. From a fresh session, confirm non-interactive sudo fails. Separately, verify
   interactive sudo prompts for the account password and succeeds.
5. Proceed with bootstrap only after both checks pass. SSH password login is a
   separate policy choice and need not be enabled for password-required sudo.

Some cloud images grant passwordless sudo at first boot. Keep the new VM on a
trusted network and perform this check immediately; this manual approach does
not prevent that initial exposure. Do not publish passwords, hashes or private
keys. Other guest operating systems need equivalent administrative-access
policies appropriate to their access mechanisms.

Proxmox's `local` storage has been enabled for Snippets, but custom cloud-init
user data is not required by this manual process.

### 6.8 Verify the created VM and template

```bash
qm list
qm config 100
qm config 9000
```

`qm list` displays VM status and resource allocation; `qm config` displays
persistent VM configuration. Recorded state:

| VM ID | Name | Status | Memory | Boot disk |
|---|---|---|---:|---:|
| 100 | ubuntu-server | running | 6144 MiB | 80 GiB |
| 9000 | ubuntu-2404-template | stopped/template | 2048 MiB | 3.5 GiB |

Relevant verified VM 100 configuration (password, key material and generated
identifiers omitted):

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

Ubuntu was initially observed in the router at `.39`. The VM now uses reserved
address `.100`; SSH, cloud-init, Python, filesystem expansion and initial sudo
access were verified. Proxmox guest-agent communication was also verified.

## 7. Connecting from the main PC

Ubuntu's `.100` reservation and SSH access have been confirmed:

```bash
ssh root@192.168.1.23
ssh manoloess@192.168.1.100
```

The first connects to Proxmox; the second directly to Ubuntu. Verify SSH host
fingerprints on first connection (from the corresponding trusted console,
`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`). An old host key associated
with `.100` may trigger a warning after the address is reassigned; verify the
new fingerprint before removing any stale known_hosts entry.

Optional main PC SSH configuration (`~/.ssh/config`), after migration:

```sshconfig
Host pve
    HostName 192.168.1.23
    User root

Host ubuntu-server
    HostName 192.168.1.100
    User manoloess
```

Then connect using `ssh ubuntu-server` or `ssh pve`. This is a proposed
convenience, not an existing configuration.

Inside Ubuntu, verify initial provisioning:

```bash
cloud-init status --wait
python3 --version
lsblk
df -h /
sudo whoami
```

These confirm cloud-init completion, Python availability, disk/filesystem sizing
and sudo privileges. Expected sudo output: `root`.

## 10. Deployment checklist

- [x] Select physical hardware and Proxmox architecture.
- [x] Prepare BIOS and install Proxmox on Lexar SSD (reported complete).
- [x] Establish management network at 192.168.1.23.
- [x] Configure free repositories (user proceeded to storage; exact final
  repository/update output not supplied).
- [x] Create SSD-backed `vm-storage` and verify active pools.
- [x] Preserve encrypted 1 TB HDD; defer backup storage.
- [x] Create Ubuntu 24.04 template 9000 and full clone VM 100.
- [x] Configure cloud-init user, SSH public key and DHCP.
- [x] Start VM; initially observed at 192.168.1.39 and now at 192.168.1.100.
- [ ] Verify SA510 firmware and full SMART health.
- [x] Assign 192.168.1.100 to Ubuntu; the user reports that the router reserves
  it for the VM's MAC address.
- [ ] Verify that Proxmox .23 is reserved or excluded from the router's DHCP
  allocation.
- [x] Verify SSH from the main PC, cloud-init completion, Python, disk expansion
  and sudo.
- [x] Test Ansible ping and Ansible sudo access from the main PC.
- [ ] Implement and run the bootstrap playbook.
- [ ] Confirm QEMU guest agent works (`qm agent 100 ping` on Proxmox).
- [ ] Decide whether Ubuntu should start automatically with host (`qm set 100
  --onboot 1` if desired).
- [ ] Implement application/security roles and validate idempotency.
- [ ] Configure independent backups and test restoration.
- [ ] Introduce OpenTofu provisioning and version-control the infrastructure.

Latest verification: cloud-init reported `done`, Python 3.12.3 is available,
and the root filesystem has 77 GiB total with 75 GiB available on the 80 GiB
virtual disk. Ansible returned `pong`, and its sudo test returned `root`.
The previous .100 occupant's new address has not been recorded.

## References

These are reference links for future verification; this runbook is based on the
setup conversation and supplied command output, not a fresh audit of the live
host.

- [Proxmox VE administration
  guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- [Ansible documentation](https://docs.ansible.com/)
- [OpenTofu documentation](https://opentofu.org/docs/)
