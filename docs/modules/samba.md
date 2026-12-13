# Samba

Data disk guards, mount, the [files] share and tying smbd to the mount.

Code: `server_setup/tasks/samba.yml`

## Purpose

Shares files with LAN and tailnet clients from a dedicated data disk. Files
live on their own virtual disk, so they can be sized and backed up apart
from the OS; see [Disk layout](../platform/vm-provisioning.md#disk-layout).

## What the playbook does

1. Checks the data disk: `samba_disk_uuid` is a valid UUID, the filesystem
   exists, and it is ext4.
2. Refuses to mount if `samba_mount` is already mounted from another
   filesystem, or if it is unmounted but not empty.
3. Mounts the disk by UUID at `samba_mount` (`/srv/files`) through
   `/etc/fstab`, with `nofail`.
4. Installs Samba without starting it.
5. Adds a systemd override that ties `smbd` to the mount: it starts only
   after the mount, stops if the mount goes away, and checks the mounted
   UUID and filesystem type before starting.
6. Creates the `sambashare` group and adds `admin_user` to it.
7. Creates `/srv/files/shared` as `root:sambashare`, mode `2770`.
8. Adds the `[files]` share to `smb.conf`, validated with `testparm`, and
   starts `smbd`.

## Variables and switches

| Variable | Default | Set in | Effect |
|---|---|---|---|
| `samba_disk_uuid` | none, required | `host_vars` | The only filesystem the playbook mounts |
| `samba_mount` | `/srv/files` | `group_vars` | Mount point; the share is its `shared/` subdirectory |
| `admin_user` | your account | `group_vars` | Added to `sambashare` |

## Decisions and why

- **Guards on the data disk only.** These checks protect data that a
  wrong UUID, a missing disk or a mount over existing files could hide or
  overwrite. Other settings are simply enforced, and `--check --diff` shows
  changes first.
- **`nofail` mount.** A missing data disk does not stop the VM from
  booting, so SSH and the other services stay reachable to fix it.
- **`smbd` bound to the mount.** Without the disk, `smbd` does not start,
  so clients never write into the empty mount point on the root disk.
- **Install without starting.** The package would otherwise start `smbd`
  before the override exists.
- **One share, group access.** Access goes through the `sambashare` group;
  the setgid directory and the masks keep new files group-owned and
  group-writable, so members can edit each other's files. Guests are not
  allowed.
- **Only the share is managed.** The `[files]` block is managed inside
  Ubuntu's `smb.conf`; the global defaults are left as shipped.

## Manual steps

- **Set a Samba password** for each user. Samba keeps its own password
  database, separate from the Linux login, and Ansible holds no passwords:
  `sudo smbpasswd -a <ADMIN_USER>` on the server.
- **Add other users** by creating the Linux account, adding it to
  `sambashare` and setting its Samba password.

## Verify

- `findmnt /srv/files` shows the data disk's UUID.
- `systemctl status smbd` is active.
- From a client, `\\<SERVER_IP>\files` (or `smb://<SERVER_IP>/files`)
  accepts the Samba user and password, and a new file is writable.

## Open questions

- Only `smbd` is managed. `nmbd` (NetBIOS name discovery) is still enabled
  as installed, but its ports are not open in the firewall, so the server
  does not show up in network browsing. Clients connect by address.
- The server has no DNS name yet; a Pi-hole record would let clients use
  one instead of the address.
