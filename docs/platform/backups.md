# Backups

Proxmox backs up whole VMs, including the Samba data disk, to the `backup-hdd`
storage on a separate physical disk. The commands are in the
[deployment guide](../deployment-guide.md), step 11; the backup disk itself is
created in step 1.

## Design decisions

- **Whole-VM backups with Proxmox's built-in job** (vzdump), not file-level
  backups inside the guest. A restore gives back a complete, bootable VM.
- **Every disk of each VM is included**, in particular the Samba data disk.
  Check this whenever a disk is added; a disk with backup turned off is skipped
  silently.
- **Snapshot mode with the QEMU guest agent**, so running VMs are backed up
  without downtime and with filesystems frozen during the snapshot. This is
  crash-consistent for applications; services with databases may need their
  own dumps later.
- **Retention is set on the storage** (Keep Last), so every job writing to
  `backup-hdd` follows it unless a job overrides it.
- **Backups are unencrypted.** They contain all guest data, so access to the
  Proxmox host and the backup disk must be restricted.
- **A backup counts only once it has been restored.** Restores are tested to an
  unused VM ID with its network disconnected, so the copy cannot conflict with
  the running server.

## Settings

| Setting | Value |
|---|---|
| Storage | `backup-hdd` (content: backup only) |
| Guests | The server VM (add others as needed) |
| Schedule | Twice a week at night, e.g. `mon,thu 02:00` |
| Mode | Snapshot |
| Compression | ZSTD |
| Repeat missed | Enabled |
| Retention | Keep Last 2 |

## Verify

- The job's last run ends with `TASK OK`.
- A restore to a spare VM ID boots, and the services and Samba files are
  present.
- `backup-hdd` has room for the retained backups of every guest; retention is
  per guest, so usage grows as guests are added.

## Limitations

- The backup disk is in the same host as the VMs. Fire, theft or a power surge
  can take both, so keep an off-host copy of anything important.
- Backups are not monitored or alerted on yet; failed jobs are only visible in
  the Proxmox task log.

## Reference build

- Backup disk: 1 TB WD HDD, ext4, `/mnt/pve/backup-hdd`.
- Job: VM 100, `mon,thu 02:00`, the settings above.
- First test: a manual backup completed with `TASK OK` and was restored as VM
  110 with its network disconnected; it booted. That test predates the
  services, so a full restore test (services and Samba data) is still due.
