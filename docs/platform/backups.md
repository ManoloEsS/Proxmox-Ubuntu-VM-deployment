# Proxmox backup setup

## Purpose and storage

The 1 TB WDC WD10EZEX-07WN4A0 HDD is dedicated to Proxmox backup storage.
It was wiped and formatted as ext4 after selected files from its previous
encrypted filesystem were copied to the N9 and verified. The copy excluded
`timeshift`, `.cache`, `.docker`, `.local`, `.var` and `.snapshots` directories;
it was a file copy, not a complete Btrfs or metadata backup.

| Setting | Value |
|---|---|
| Proxmox storage ID | `backup-hdd` |
| Mount point | `/mnt/pve/backup-hdd` |
| Filesystem | ext4 |
| Encryption | None |
| Content | Backup |
| Capacity | Approximately 931.5 GiB |

The disk was `/dev/sdb` during setup, but device names can change. Identify a
disk by model, capacity and serial before any destructive operation.
Unencrypted backup archives can contain sensitive guest data; restrict access
to the Proxmox host and its backup storage.

## Backup job

The job was configured in **Datacenter → Backup**:

| Setting | Value |
|---|---|
| Guest selection | VM 100 (`ubuntu-server`) |
| Storage | `backup-hdd` |
| Schedule | `mon,thu 02:00`, in the Proxmox host's time zone |
| Mode | Snapshot |
| Compression | ZSTD |
| Repeat missed | Enabled |
| Fleecing | Disabled |

The storage's backup retention policy is **Keep Last: 2**, with the other
retention fields empty. This keeps the two most recent backups per guest when
the job uses the storage default; job-specific retention can override it.
Review retention when adding guests or creating other jobs.

Snapshot mode and the QEMU guest agent help coordinate a running VM backup,
but they do not guarantee application-level consistency for every workload.
Review backup procedures for databases and other stateful applications as
services are added.

## Initial backup and restore test

The job was run manually for VM 100 and completed with **`TASK OK`**.
The backup was restored as a separate VM, ID **110**, without overwriting VM
100. Its network was disconnected to prevent conflicts with the running
server. The restored VM booted and appeared as expected during inspection.
The test VM was subsequently removed along with its virtual disks.

This was an initial restore-and-boot test, not a documented application-level
recovery test. Repeat it after deploying services and verify login, filesystem
contents, service operation and application data. Restore to an unused VM ID
and keep the test guest isolated from the production network until its identity
and addressing are safe.

## Limitations and ongoing checks

- The backup HDD is a separate physical disk from the primary VM SSD, but both
  are in the same host. It does not protect against every host-wide incident.
- A backup is not validated until it can be restored. Periodically test
  restores.
- Confirm backup jobs complete successfully and monitor disk capacity and disk
  health. Retention applies per guest, so total usage grows as guests are added.
- Review that every intended guest disk is included in backups, especially after
  adding disks or changing storage.
- Maintain a separate off-host copy of important data and backups. The N9 copy
  of selected old files is not a backup of future VM or Samba data.
- The WDC disk's full SMART health has not been recorded.
