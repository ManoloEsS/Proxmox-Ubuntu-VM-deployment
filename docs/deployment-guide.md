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
5. Copy the [worksheet](templates/worksheet.md) and fill in values as you go;
   the [glossary](glossary.md) explains each placeholder.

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
4. Reference build only: apply the SA510 SATA link policy before the VMs
   use the SSD. It is a separate playbook in `proxmox_setup/`, run from the
   repo root against the host over SSH with a sudo-capable user. See
   [SA510 link policy: Ansible deployment](platform/sa510-link-policy.md#ansible-deployment)
   for the commands, and skip this item on other hardware.
5. Install Tailscale on the host for remote administration, then approve it
   in the Tailscale admin console:

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   tailscale up
   ```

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
     [ -f "$f" ] || continue
     sed -i '/^Enabled:/d' "$f" && echo 'Enabled: false' >> "$f"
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

*Done when:* `pvesm status` shows `vm-storage` and `backup-hdd` active, the
web UI answers at `https://<PROXMOX_IP>:8006`, and the host is in the tailnet
(`tailscale status`).

## 2. Create the VM

*Where:* Proxmox shell and web UI, the router, then the new VM. Background:
[VM provisioning](platform/vm-provisioning.md).

*Steps:*

1. Build the template, once per host (shell only, as root). Skip this if
   template 9000 already exists.

   ```bash
   IMG=ubuntu-24.04-server-cloudimg-amd64.img
   URL=https://cloud-images.ubuntu.com/releases/24.04/release
   mkdir -p /root/cloud-images && cd /root/cloud-images
   wget "$URL/$IMG" "$URL/SHA256SUMS"
   sha256sum --check --ignore-missing SHA256SUMS
   qm create 9000 --name ubuntu-2404-template --memory 2048 --cores 2 \
     --cpu host --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci \
     --scsi0 "vm-storage:0,import-from=$PWD/$IMG,discard=on,ssd=1" \
     --ide2 vm-storage:cloudinit --boot order=scsi0 \
     --serial0 socket --vga serial0 --agent enabled=1 --ipconfig0 ip=dhcp
   qm template 9000
   ```

2. Clone the server VM and set its size and cloud-init values, using either
   the web UI or the shell below. Do not start it yet.
3. On the router, reserve `<SERVER_IP>` for the VM's MAC address (shown on
   the VM's **Hardware → Network Device**, or by `qm config <VM_ID>`).
4. Start the VM (**Start**, or `qm start <VM_ID>`), log in and make sudo
   require the password:

   ```bash
   ssh <ADMIN_USER>@<SERVER_IP>
   cloud-init status --wait
   echo '<ADMIN_USER> ALL=(ALL:ALL) PASSWD:ALL' |
     sudo tee /etc/sudoers.d/99-sudo-password >/dev/null
   sudo chmod 0440 /etc/sudoers.d/99-sudo-password && sudo visudo -c
   sudo -k; sudo -n true   # must fail
   sudo whoami             # must prompt, then print root
   ```

### Option A: web UI

1. Right-click template 9000 → **Clone**: mode **Full Clone**, target storage
   `vm-storage`, VM ID `<VM_ID>`, name `<VM_NAME>`.
2. **Hardware:** memory 6144 MiB; select the hard disk → **Disk Action →
   Resize** to 80 GiB.
3. **Cloud-Init:** user `<ADMIN_USER>`, a password, DNS domain `<DOMAIN>`, DNS
   server `<GATEWAY_IP>`, your SSH public key, IP config DHCP. Then
   **Regenerate Image**.

### Option B: shell

As root, with your public key copied to the host (here `/root/admin.pub`):

```bash
qm clone 9000 <VM_ID> --name <VM_NAME> --full 1 --storage vm-storage
qm resize <VM_ID> scsi0 80G
read -rsp 'VM password: ' PW; echo
qm set <VM_ID> --memory 6144 --cores 2 --ciuser <ADMIN_USER> \
  --cipassword "$PW" --sshkeys /root/admin.pub \
  --searchdomain <DOMAIN> --nameserver <GATEWAY_IP>
unset PW
```

*Done when:* the VM meets
[Ready for Ansible](platform/vm-provisioning.md#ready-for-ansible-when): it
answers SSH at `<SERVER_IP>` with your key, the root filesystem is about
80 GiB (`df -h /`), and sudo asks for the password.

## 3. Attach the data disk

*Where:* Proxmox web UI or shell, then the VM. Background:
[Disk layout](platform/vm-provisioning.md#disk-layout).

*Steps:*

1. Add a `<DATA_DISK_SIZE>` GiB disk to the VM as `scsi1` on `vm-storage`,
   with backup enabled. The VM can stay running.
   - **Web UI:** VM → **Hardware → Add → Hard Disk**: bus SCSI 1, storage
     `vm-storage`, `<DATA_DISK_SIZE>` GiB, **Discard** and **SSD emulation**
     on, **Backup** on.
   - **Shell** (as root):

     ```bash
     qm set <VM_ID> --scsi1 vm-storage:<DATA_DISK_SIZE>,discard=on,ssd=1
     ```

2. In the VM, format the new disk as ext4 and read its UUID. The by-id name
   always points at `scsi1`, so no other disk can be formatted by mistake:

   ```bash
   DISK=/dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi1
   lsblk -o NAME,SIZE,FSTYPE "$DISK"   # expected size, no filesystem
   sudo mkfs.ext4 -L samba-data "$DISK"
   sudo blkid -s UUID -o value "$DISK"
   ```

3. Record the UUID in the worksheet as `<DATA_DISK_UUID>`. Do not mount the
   disk; Ansible mounts it in step 7.

*Done when:* `lsblk -f` in the VM shows the disk as ext4, labelled
`samba-data`, not mounted, and its UUID is in the worksheet.

## 4. Add the host to the inventory

*Where:* admin PC, in `server_setup/`.

*Steps:*

1. In `hosts.yaml`, set the server's address under `prod`:

   ```yaml
   prod:
     hosts:
       ubuntu-server:
         ansible_host: <SERVER_IP>
   ```

   The later steps use the name `ubuntu-server`. Remove the `test` host if
   you have no test VM.
2. In `group_vars/ubuntu_servers.yml`, set the values shared by all hosts:

   ```yaml
   admin_user: <ADMIN_USER>
   lan_subnet: <LAN_CIDR>
   ```

   `<ADMIN_USER>` is the non-root account from step 2, never root. Ansible
   connects as it over SSH (`ansible_user` follows `admin_user`) and runs
   tasks as root through sudo, with the password from step 2.4 (`-K`). Samba
   access and Gitea's file ownership are also set up for this account.

3. In `host_vars/ubuntu-server.yml`, set the data disk and the services to
   deploy:

   ```yaml
   samba_disk_uuid: <DATA_DISK_UUID>
   pihole_enabled: true
   gitea_enabled: true
   ```

   Tailscale is on by default (`tailscale_enabled`). Pi-hole web access is
   turned on later, in step 8.

These are the only values you must set. Everything else (images, ports,
upstream DNS, paths) has a working default in `group_vars`; change it only
to customise, using the variables table in each
[module doc](modules/). The Compose templates in `templates/` are filled
from these variables by Ansible and are not edited by hand.

*Done when:* both commands succeed. `ansible.cfg` checks host keys, so the
server's key must already be known from the login in step 2.

```bash
mise exec -- ansible-inventory --graph
mise exec -- ansible ubuntu-server -m ping
```

## 5. Bootstrap

*Where:* admin PC, in `server_setup/`. Details:
[Bootstrap](modules/bootstrap.md).

*Steps:*

1. Preview, then run:

   ```bash
   mise exec -- ansible-playbook --limit ubuntu-server -K bootstrap.yml \
     --check --diff
   mise exec -- ansible-playbook --limit ubuntu-server -K bootstrap.yml
   ```

   On a new VM the preview skips the Tailscale install, because the
   repository it adds does not exist yet.
2. If the run reports a pending reboot, reboot the VM and wait for SSH:

   ```bash
   ssh -t <ADMIN_USER>@<SERVER_IP> sudo reboot
   ```

*Done when:* a second run reports `changed=0`, and the VM's **Summary** page
in Proxmox shows its IP addresses (the guest agent answers).

## 6. Join the tailnet

*Where:* the VM over SSH, then the Tailscale admin console.

*Steps:*

1. Log the VM in to your tailnet and open the URL it prints:

   ```bash
   ssh -t <ADMIN_USER>@<SERVER_IP> sudo tailscale up
   ```

2. In the admin console, approve the device if your tailnet requires it.
   Consider disabling key expiry for the server, so it does not drop off the
   tailnet after the key's lifetime.
3. From the admin PC, connect over the tailnet. With MagicDNS, the device's
   name is the VM's hostname, `<VM_NAME>`:

   ```bash
   ssh <ADMIN_USER>@<VM_NAME>
   ```

   This uses Tailscale SSH, so your tailnet policy must allow it. The
   default policy allows it for your own devices, after a browser check.

*Done when:* `tailscale status` on the VM shows it connected, and SSH over
the tailnet works.

## 7. Deploy the services

*Where:* admin PC, in `server_setup/`, then the VM over SSH. Details: the
[module docs](modules/), one per phase.

*Steps:*

1. Preview, then run. The phases run in order: firewall, Samba, Docker,
   Pi-hole, Gitea.

   ```bash
   mise exec -- ansible-playbook --limit ubuntu-server -K \
     server_deployment.yaml --check --diff
   mise exec -- ansible-playbook --limit ubuntu-server -K \
     server_deployment.yaml
   ```

   On a new VM the preview skips what depends on packages it would install
   (Samba's share, Docker and the containers). A run stops at the first
   failure; after fixing it, run again. To run one phase, add
   `--tags firewall`, `samba`, `docker`, `pihole` or `gitea`.
2. Set the Samba password for the admin account; Samba keeps its own:

   ```bash
   ssh -t <ADMIN_USER>@<SERVER_IP> sudo smbpasswd -a <ADMIN_USER>
   ```

Gitea's setup page is open to anyone who can reach it until step 10 is
done; do it soon after this step.

*Done when:* a second run reports `changed=0`, `\\<SERVER_IP>\files`
accepts the Samba login from a client, and
`dig @<SERVER_IP> example.com` answers.

## 8. Pi-hole first login and web access

*Where:* admin PC, then the VM over SSH. Details:
[Pi-hole](modules/pihole.md).

*Steps:*

1. Set your web password. Pi-hole starts with a random one, and the UI
   listens on loopback only until this is done:

   ```bash
   ssh -t <ADMIN_USER>@<SERVER_IP> \
     sudo docker exec -it pihole-pihole-1 pihole setpassword
   ```

2. Check the login through a tunnel, at `http://localhost:8080/admin`:

   ```bash
   ssh -L 8080:127.0.0.1:80 <ADMIN_USER>@<SERVER_IP>
   ```

3. In `host_vars/ubuntu-server.yml`, open the web UI to the LAN and the
   tailnet:

   ```yaml
   pihole_web_password_configured: true
   pihole_enable_web_access: true
   ```

4. Apply it; the firewall phase opens port 80:

   ```bash
   mise exec -- ansible-playbook --limit ubuntu-server -K \
     server_deployment.yaml --tags firewall,pihole --check --diff
   mise exec -- ansible-playbook --limit ubuntu-server -K \
     server_deployment.yaml --tags firewall,pihole
   ```

*Done when:* `http://<SERVER_IP>/admin` accepts your password from another
machine on the LAN.

## 9. Point the network at Pi-hole

*Where:* the router's admin page and the Tailscale admin console.

*Steps:*

1. On the router, set the DHCP DNS server to `<SERVER_IP>`. Do not add a
   public DNS server as the second entry: clients would use it at random and
   skip filtering.
2. Find the server's tailnet address:

   ```bash
   ssh <ADMIN_USER>@<SERVER_IP> tailscale ip -4
   ```

3. In the Tailscale admin console, under **DNS → Nameservers**, add that
   address as a custom global nameserver and turn on **Override local DNS**.
4. Renew the DHCP lease on a LAN client, or reconnect it.

*Done when:* a LAN client and a tailnet client away from the LAN both get
`0.0.0.0` for a blocked domain, and both appear in Pi-hole's query log.

## 10. Gitea first-run setup

*Where:* browser on the LAN. Details: [Gitea](modules/gitea.md).

*Steps:*

1. Open `http://<SERVER_IP>:3000`. Keep SQLite and the prefilled server
   settings: the domain `<SERVER_IP>`, SSH port `222`, and the base URL.
2. Expand **Administrator Account Settings** and create your admin account
   there; otherwise the first account to register becomes admin.
3. After installing, add your public key under **Settings → SSH / GPG
   Keys**.

*Done when:* the page shows Gitea's home, not the installation page, and
cloning a test repository works over SSH:

```bash
git clone ssh://git@<SERVER_IP>:222/<user>/<repo>.git
```

## 11. Backups

*Where:* Proxmox web UI or shell (as root), then the VM console. Details:
[Backups](platform/backups.md).

*Steps:*

1. Set retention on the backup storage and create the job, with either
   option.
   - **Web UI:** **Datacenter → Storage → `backup-hdd` → Edit → Backup
     Retention**: Keep Last 2. Then **Datacenter → Backup → Add**: storage
     `backup-hdd`, schedule `mon,thu 02:00`, the server VM, mode Snapshot,
     compression ZSTD, **Repeat missed** on.
   - **Shell:**

     ```bash
     pvesm set backup-hdd --prune-backups keep-last=2
     pvesh create /cluster/backup --storage backup-hdd \
       --schedule 'mon,thu 02:00' --vmid <VM_ID> --mode snapshot \
       --compress zstd --repeat-missed 1
     ```

2. Run the job once by hand (**Run now** in the web UI) and wait for
   `TASK OK`.
3. Test a restore to a spare VM ID. The copy has the same Tailscale identity
   and services as the server, so disconnect its network before starting
   it, and check it from the Proxmox console:

   ```bash
   pvesm list backup-hdd --vmid <VM_ID>
   qmrestore <ARCHIVE> <RESTORE_ID> --storage vm-storage --unique 1
   NET=$(qm config <RESTORE_ID> | sed -n 's/^net0: //p')
   qm set <RESTORE_ID> --net0 "$NET,link_down=1"
   qm start <RESTORE_ID>
   ```

   In the console, check that `smbd` and the containers run and that the
   files under `/srv/files/shared` are there. Then remove the copy:

   ```bash
   qm stop <RESTORE_ID> && qm destroy <RESTORE_ID> --purge
   ```

*Done when:* the job's first run ends with `TASK OK`, and the restored copy
booted with its services and Samba files.

## 12. Final checks

*Where:* admin PC and a LAN client.

*Steps:* run through each module's **Verify** list:

- [Bootstrap](modules/bootstrap.md#verify): guest agent, Tailscale
- [Firewall](modules/firewall.md#verify): rules and default deny
- [Samba](modules/samba.md#verify): mount, `smbd`, client access
- [Docker](modules/docker.md#verify): Engine and Compose
- [Pi-hole](modules/pihole.md#verify): DNS, blocking, web UI, host resolver
- [Gitea](modules/gitea.md#verify): web UI, clone over SSH and HTTP
- [Backups](platform/backups.md#verify): scheduled job, restore tested

Then reboot the VM once and repeat the Samba, Pi-hole and Gitea checks:
every service must come back without manual steps.

*Done when:* every list passes, including after the reboot, and both
deployment playbooks report `changed=0`.
