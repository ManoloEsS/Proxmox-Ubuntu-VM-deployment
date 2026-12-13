# Deployment guide

Every command and manual step, in order, to go from bare hardware to a running
server. Explanations live in the module docs; this guide only links to them.

<!-- Commands are run from server_setup/ unless stated. -->

## Before you start

*Where:* admin PC.

*Steps:*

1. Check the hardware against the
   [requirements](platform/proxmox.md#requirements).
2. Install Git and [mise](https://mise.jdx.dev), clone this repository and
   install its tools (Ansible, with the collections the playbooks use):

   ```bash
   git clone <REPO_URL> server_ansible
   cd server_ansible
   mise install
   ```

3. Create an SSH key pair if you have none; cloud-init installs the public key
   on the VM in step 2:

   ```bash
   ssh-keygen -t ed25519
   ```

4. Have ready: the [Proxmox VE ISO](https://www.proxmox.com/en/downloads)
   on a USB stick, a Tailscale account, and admin access to your router.
5. Copy the [worksheet](templates/worksheet.md) and fill in values as you go.

Conventions for the rest of the guide:

- Ansible commands run from `server_setup/` and start with `mise exec --`.
- `-K` prompts for the sudo password.
- Every Ansible run is done twice: with `--check --diff` first, then for real.

*Done when:* `mise exec -- ansible --version` reports ansible-core 2.22, an
SSH key exists, and the worksheet has the LAN subnet and gateway.

## 1. Prepare the Proxmox host

*Where:* host console, then the Proxmox web UI or shell. Background:
[Proxmox host](platform/proxmox.md).

*Steps:*

1. Apply the [firmware settings](platform/proxmox.md#firmware-settings).
2. Install Proxmox VE on the OS disk: wired interface, hostname
   `pve.<DOMAIN>`, static `<PROXMOX_IP>`, gateway `<GATEWAY_IP>`.
3. Switch to the free repository, upgrade, and create the storage, using
   either the web UI or the shell below.
4. Reference build only: apply the
   [SA510 link policy](platform/sa510-link-policy.md).

### Option A: web UI

1. **Node → Updates → Repositories:** disable the PVE and Ceph enterprise
   repositories and add **No-Subscription**. Then, in the shell:

   ```bash
   apt update && apt full-upgrade
   reboot
   ```

2. **Node → Disks:** wipe the VM disk, then **LVM-Thin → Create: Thinpool**
   named `vm-storage`. Skip this if the OS and VM disks are the same; use
   `local-lvm` instead.
3. **Node → Disks → Directory → Create:** format the backup disk as ext4,
   named `backup-hdd`, with content **VZDump backup file** only.

### Option B: shell

As root on the Proxmox host. The repository files are for Proxmox VE 9
(Debian 13 "trixie"); other versions use different file names and suites.

1. Disable the enterprise repositories, add the no-subscription one, and
   upgrade:

   ```bash
   for f in /etc/apt/sources.list.d/{pve-enterprise,ceph}.sources; do
     [ -f "$f" ] && ! grep -q '^Enabled:' "$f" && echo 'Enabled: no' >> "$f"
   done
   cat > /etc/apt/sources.list.d/proxmox.sources <<'SOURCES'
   Types: deb
   URIs: http://download.proxmox.com/debian/pve
   Suites: trixie
   Components: pve-no-subscription
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   SOURCES
   apt update && apt full-upgrade
   reboot
   ```

2. Find the VM and backup disks by model and serial, and use their
   `/dev/disk/by-id/` names, which do not change between boots:

   ```bash
   lsblk -d -o NAME,SIZE,MODEL,SERIAL
   ls -l /dev/disk/by-id/ | grep -v -- -part
   ```

3. Create `vm-storage` on the VM disk. This erases it. Skip this if the OS and
   VM disks are the same; use `local-lvm` instead.

   ```bash
   DISK=/dev/disk/by-id/<VM_DISK_ID>
   sgdisk --zap-all "$DISK" && wipefs --all "$DISK"
   pvcreate "$DISK"
   vgcreate vm-storage "$DISK"
   lvcreate --type thin-pool -l 95%FREE -n vm-storage vm-storage
   pvesm add lvmthin vm-storage --vgname vm-storage --thinpool vm-storage \
     --content images,rootdir
   ```

4. Create `backup-hdd` on the backup disk. This erases it.

   ```bash
   DISK=/dev/disk/by-id/<BACKUP_DISK_ID>
   sgdisk --zap-all "$DISK" && wipefs --all "$DISK"
   sgdisk --new=1:0:0 "$DISK" && udevadm settle
   mkfs.ext4 -L backup-hdd "$DISK-part1"
   mkdir -p /mnt/pve/backup-hdd
   echo "UUID=$(blkid -s UUID -o value "$DISK-part1") /mnt/pve/backup-hdd \
   ext4 defaults,nofail 0 2" >> /etc/fstab
   systemctl daemon-reload && mount /mnt/pve/backup-hdd
   pvesm add dir backup-hdd --path /mnt/pve/backup-hdd --content backup \
     --is_mountpoint yes
   ```

*Done when:* `pvesm status` shows `vm-storage` and `backup-hdd` active, and
the web UI answers at `https://<PROXMOX_IP>:8006`.

## 2. Create the VM
<!-- Link to docs/platform/vm-provisioning.md. -->

*Where:*

*Steps:*

*Done when:*

## 3. Attach the data disk
<!-- Add the Samba data disk to the VM, format it ext4 and record its UUID;
link to docs/platform/vm-provisioning.md#disk-layout. Must happen before the
deployment run. -->

*Where:*

*Steps:*

*Done when:*

## 4. Add the host to the inventory
<!-- hosts.yaml group (prod/test), host_vars file: samba_disk_uuid and per-host
switches. -->

*Where:*

*Steps:*

*Done when:*

## 5. Bootstrap
<!-- bootstrap.yml with --check --diff, then a real run. -->

*Where:*

*Steps:*

*Done when:*

## 6. Join the tailnet
<!-- Manual: sudo tailscale up, approve the device, test Tailscale SSH. -->

*Where:*

*Steps:*

*Done when:*

## 7. Deploy the services
<!-- server_deployment.yaml: check run first, then real run; --tags and --limit.
Runs firewall, Samba, Docker, Pi-hole, then Gitea. -->

*Where:*

*Steps:*

*Done when:*

## 8. Pi-hole first login and web access
<!-- Set the web password over an SSH tunnel, then set
pihole_web_password_configured and pihole_enable_web_access and rerun. -->

*Where:*

*Steps:*

*Done when:*

## 9. Point the network at Pi-hole
<!-- Manual: router DHCP DNS server, Tailscale admin console DNS. -->

*Where:*

*Steps:*

*Done when:*

## 10. Gitea first-run setup
<!-- Wizard: keep SQLite and the prefilled URLs, create the admin account. -->

*Where:*

*Steps:*

*Done when:*

## 11. Backups
<!-- Proxmox backup job for the VMs and the data disk, plus a restore test;
link to docs/platform/backups.md. -->

*Where:*

*Steps:*

*Done when:*

## 12. Final checks
<!-- Short checklist across all services, linking to each module's Verify
section. -->

*Where:*

*Steps:*

*Done when:*
