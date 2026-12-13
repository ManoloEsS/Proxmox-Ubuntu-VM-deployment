# VM provisioning

How the Ubuntu server VMs are created on Proxmox, up to the point where Ansible
takes over. The commands are in the [deployment guide](../deployment-guide.md),
step 2; host networking and the address convention are in
[Proxmox host](proxmox.md#networking-and-addressing).

## Design decisions

- **VMs are cloned from a template built from Ubuntu's cloud image**, not
  installed from an ISO. The image is preinstalled and configured on first boot
  by cloud-init, so a new VM is ready in about a minute and every VM starts
  identical.
- **The template is never booted.** Booting it would run cloud-init once and
  bake that state into every clone. Its ID (9000) is outside the VM range.
- **Clones are full clones** on `vm-storage`, so each VM is independent of the
  template.
- **Cloud-init does only first access**: the admin user, SSH public key,
  password, DNS search domain and DHCP. Everything else is Ansible's job.
- **Addresses come from DHCP reservations** on the router, not static
  configuration in the guest, so the router remains the single source of
  addresses.
- **Sudo requires a password.** Ubuntu's cloud image grants the cloud-init user
  passwordless sudo; that is changed by hand right after first boot, before
  Ansible runs. Ansible then uses `-K`.

### Template hardware

| Setting | Value | Why |
|---|---|---|
| Disk controller | VirtIO SCSI | Paravirtualized, fastest option |
| Boot disk | Imported cloud image, `discard=on`, `ssd=1` | TRIM reaches the thin pool; guest sees an SSD |
| Network | VirtIO on `vmbr0` | Paravirtualized NIC on the LAN bridge |
| CPU type | `host` | Full host CPU features; limits live migration to other CPU models |
| Console | Serial | Cloud images expect a serial console |
| QEMU guest agent | Enabled | Clean shutdowns and consistent snapshot backups |
| Cloud-init drive | Attached | Carries the first-boot user, key and network settings |

### Server VM sizing

| Resource | Value |
|---|---|
| vCPU | 2 |
| RAM | 6 GiB |
| Root disk | 80 GiB (OS, Docker, Gitea and Pi-hole data) |
| Data disk | Separate disk for Samba; see [Disk layout](#disk-layout) |

## Disk layout

| Data | Location in the VM | Virtual disk |
|---|---|---|
| OS, Docker images and volumes | Root filesystem (`/var/lib/docker`) | Root disk |
| Gitea and Pi-hole data | `/srv/docker/<service>/` | Root disk |
| Samba shared files | `/srv/files/` | Data disk, ext4 |

Both disks live on `vm-storage`. The separate data disk keeps Samba from
filling the root filesystem and can be resized or restored on its own; it still
shares the SSD's capacity and failure risk. Ansible mounts it by UUID at
`/srv/files` and ties Samba to that mount, so Samba never writes to the root
disk if the data disk is missing (see [Samba](../modules/samba.md)). Backups
must include both disks.

## Ready for Ansible when

- Cloud-init has finished and the root filesystem has grown to the disk size.
- The VM has its reserved address, and SSH works with the key.
- Sudo prompts for the password and succeeds; non-interactive sudo fails.
- Python 3 is present (it is in the cloud image).

## Open questions

- Whether the server VM should start automatically with the host
  (`onboot`).
- Recording and verifying the cloud image checksum for each download.
- Provisioning with OpenTofu instead of manual `qm` commands.

## Reference build

| ID | Name | vCPU | RAM | Disks |
|---|---|---:|---:|---|
| 9000 | `ubuntu-2404-template` | 2 | 2 GiB | 3.5 GiB (image) |
| 100 | `ubuntu-server` | 2 | 6 GiB | 80 GiB root, 100 GiB data |
| 101 | `ubuntu-test` | 2 | 2 GiB | 16 GiB root, 2 GiB data |

VM 100's cloud-init settings: user `manoloess`, search domain `home.arpa`,
DNS server `192.168.1.1`, DHCP, reserved address `192.168.1.100`.
