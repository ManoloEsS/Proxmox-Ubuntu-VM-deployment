# Deployment worksheet

Copy this file and fill it in as you follow the
[deployment guide](../deployment-guide.md). The [glossary](../glossary.md)
explains each value. Each value is decided at the step
shown and then used where listed.

Reference only: nothing reads this file. Ansible reads `hosts.yaml`,
`group_vars` and `host_vars`, filled in step 4; after that, those files are
the source of truth.

| Value | Example | Yours | Decided in | Used in |
|---|---|---|---|---|
| `<LAN_CIDR>` | `192.168.1.0/24` | | Before you start | `group_vars`: `lan_subnet` |
| `<GATEWAY_IP>` | `192.168.1.1` | | Before you start | Step 1 |
| `<PROXMOX_IP>` | `192.168.1.23` | | Step 1 | Steps 1–3 |
| `<DOMAIN>` | `home.arpa` | | Step 1 | Proxmox hostname |
| `<VM_DISK_ID>` | `ata-<MODEL>_<SERIAL>` | | Step 1 | Step 1 (shell) |
| `<BACKUP_DISK_ID>` | `ata-<MODEL>_<SERIAL>` | | Step 1 | Step 1 (shell) |
| `<VM_ID>` | `100` | | Step 2 | Steps 2–3 |
| `<VM_NAME>` | `ubuntu-server` | | Step 2 | Proxmox VM name |
| `<SERVER_IP>` | `192.168.1.100` | | Step 2 | `hosts.yaml` |
| `<ADMIN_USER>` | `admin` | | Step 2 | `group_vars`: `admin_user` |
| `<DATA_DISK_SIZE>` | `100` | | Step 3 | Step 3 |
| `<DATA_DISK_UUID>` | — | | Step 3 | `host_vars`: `samba_disk_uuid` |
| `<RESTORE_ID>` | `110` | | Step 11 | Step 11 |
