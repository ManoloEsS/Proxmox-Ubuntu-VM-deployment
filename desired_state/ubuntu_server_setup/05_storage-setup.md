# Ubuntu server storage plan

## Purpose

Keep the Ubuntu operating system and application data on the existing root
disk, while giving Samba files a separate virtual disk. Both virtual disks
will use Proxmox's `vm-storage` pool on the 500 GB SSD.

## Planned layout

| Data | Ubuntu location | Virtual disk | Proxmox storage |
|---|---|---|---|
| Ubuntu, Docker and Docker-managed data | Root filesystem, including Docker's default `/var/lib/docker` | Existing 80 GiB disk | `vm-storage` |
| Gitea persistent data | `/srv/docker/gitea/` | Existing root disk | `vm-storage` |
| Pi-hole persistent data | `/srv/docker/pihole/` | Existing root disk | `vm-storage` |
| Samba shared files | `/srv/files/` | Separate 100 GiB disk, attached | `vm-storage` |

Creating directories under `/srv/docker` does not relocate Docker's own data
directory. The intended Compose configurations must explicitly mount the
appropriate persistent application directories.

The 100 GiB Samba disk has been attached to VM 100 as `scsi1` and formatted
inside Ubuntu as ext4 with label `samba-data` and UUID
`a782e476-84fb-4c12-b067-08b985a74ef5`. It was observed as `/dev/sdb`, but
device names can change. It is **not yet mounted**. The user confirmed that
**Backup** is enabled for `scsi1` in the
Proxmox hardware configuration; backup job selection and restore still need
verification. A separate virtual disk protects the
root filesystem from being filled directly by Samba data, but both disks still
share the SSD's physical capacity and failure risks.

## Planned sequence

1. Select the Samba disk size and confirm available space and headroom on
   `vm-storage`. Thin provisioning does not eliminate physical capacity limits.
2. The new virtual disk has been added to VM 100. Reconfirm its identity inside
   Ubuntu before creating a filesystem; never format an existing disk by
   assumption.
3. Mount the ext4 filesystem persistently by UUID at `/srv/files`. Verify the mount
   before storing data there: mounting over a populated directory hides its
   existing contents while mounted.
4. Ensure Samba cannot silently write to the underlying root filesystem if the
   intended mount is unavailable.
5. Create Gitea and Pi-hole directories on the root filesystem with
   service-appropriate ownership and permissions, then deploy the services.
6. Confirm the new Samba virtual disk is included in Proxmox backups. Run a
   backup and restore test that checks both service data and shared files.

## Backup and limitations

The 1 TB `backup-hdd` stores Proxmox backups; it does not provide live Samba
storage. VM backups must include both virtual disks to protect Samba data.
They remain in the same physical host, so important data also needs an
independent off-host copy. Monitor `vm-storage`, the guest filesystems and
backup capacity as the data grows.
