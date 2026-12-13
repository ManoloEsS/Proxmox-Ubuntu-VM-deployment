# Glossary

What each placeholder and fixed name in the
[deployment guide](deployment-guide.md) stands for. Record your own values in
the [worksheet](templates/worksheet.md).

## Placeholders

- **`<LAN_CIDR>`:** The home network's IPv4 subnet, e.g. `192.168.1.0/24`. The
  firewall allows services from it (`lan_subnet` in `group_vars`).
- **`<GATEWAY_IP>`:** The router, which is the default gateway and DHCP server.
  It is also each new VM's first DNS server, until the Pi-hole phase of step 7
  points the server at Pi-hole's upstreams instead.
- **`<PROXMOX_IP>`:** The Proxmox host's static management address. The web UI
  is at `https://<PROXMOX_IP>:8006`.
- **`<DOMAIN>`:** The local DNS suffix, used in the Proxmox hostname and set as
  each VM's search domain, so a short name like `git` is looked up as
  `git.home.arpa`. `home.arpa` is the name reserved for home networks (RFC
  8375).
- **`<VM_DISK_ID>`, `<BACKUP_DISK_ID>`:** The stable `/dev/disk/by-id/` names of
  the VM disk and the backup disk, usually `ata-<MODEL>_<SERIAL>`. Unlike
  `/dev/sdX`, they do not change between boots.
- **`<VM_ID>`:** The VM's Proxmox ID, unique on the host. By the [address
  convention](platform/proxmox.md#address-convention) it is also the last octet
  of the VM's address.
- **`<VM_NAME>`:** The VM's name in Proxmox. Nothing else depends on it; Ansible
  uses the inventory name.
- **`<SERVER_IP>`:** The address the router gives the VM through a DHCP
  reservation, so it never changes. Ansible connects to it (`hosts.yaml`).
- **`<ADMIN_USER>`:** The Linux account cloud-init creates on first boot, with
  your SSH key. You log in as this user, and Ansible uses it (`admin_user`,
  `ansible_user`).
- **`<DATA_DISK_SIZE>`:** Size in GiB of the VM's Samba data disk. It comes
  out of `vm-storage`, so leave room for the root disks of every VM.
- **`<DATA_DISK_UUID>`:** The filesystem UUID of the VM's Samba data disk. The
  playbook mounts only this filesystem and refuses any other (`samba_disk_uuid`
  in `host_vars`).
- **`<RESTORE_ID>`:** A free VM ID used only for the restore test in step
  11, then destroyed.
- **`<ARCHIVE>`:** The backup volume to restore, as `pvesm list` shows it
  (`backup-hdd:backup/vzdump-qemu-...`).
- **`<REPO_URL>`:** Where you clone this repository from.

## Fixed names

The guide's commands use these names as they are.

- **`9000`:** The template's VM ID, outside the VM range so it never takes a
  VM's ID or address.
- **`vm-storage`:** The LVM-thin pool for VM disks. With one SSD for both OS and
  VMs, use `local-lvm` in its place.
- **`backup-hdd`:** The directory storage on the backup disk, mounted at
  `/mnt/pve/backup-hdd`.
- **`vmbr0`:** The Linux bridge that connects VMs to the LAN, created by the
  installer.
