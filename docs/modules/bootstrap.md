# Bootstrap

Base packages, QEMU guest agent and Tailscale, before any service is deployed.

Code: `server_setup/bootstrap.yml`

## Purpose

Brings a freshly cloned VM to a known baseline: packages up to date, the
tools the deployment playbook needs, the guest agent Proxmox uses for backups
and shutdown, and Tailscale for remote administration. It runs once per new
VM, before `server_deployment.yaml`, and is safe to rerun.

## What the playbook does

1. Waits for cloud-init to finish, so APT is not locked by first-boot jobs.
2. Upgrades installed packages (`safe` upgrade: nothing is removed and no new
   dependencies are pulled in).
3. Installs the base packages:
   - `qemu-guest-agent`: lets Proxmox freeze the filesystem for backups and
     shut the VM down cleanly;
   - `python3-apt`, `python3-debian`: needed by Ansible's `apt` and
     `deb822_repository` modules;
   - `ca-certificates`, `curl`, `git`: general administration;
   - `smbclient`: tests the Samba share from the server itself.
4. Starts the guest agent.
5. If `tailscale_enabled`:
   - downloads Tailscale's signing key and checks it against a pinned
     checksum;
   - removes the one-line `tailscale.list` that Tailscale's install script
     writes, so the repository is not listed twice;
   - adds the Tailscale repository for the VM's Ubuntu release;
   - installs Tailscale, starts `tailscaled`, and turns on Tailscale SSH.
6. Reports when the upgrade left a reboot pending.

## Variables and switches

| Variable | Default | Set in | Effect |
|---|---|---|---|
| `tailscale_enabled` | `true` | `group_vars`; `false` for the test VM in its `host_vars` | Installs and configures Tailscale |
| `tailscale_gpg_sha256` | pinned hash | `group_vars` | Expected SHA-256 of Tailscale's signing key |

## Decisions and why

- **A separate playbook.** The base layer changes rarely and touches the
  whole system (upgrades, reboots), so it is not rerun with every service
  change.
- **No automatic reboot.** The playbook only reports a pending reboot. A
  reboot interrupts DNS and file sharing, so its timing is left to you.
- **`safe` upgrade, not `dist`.** Upgrades that remove packages or add new
  dependencies are left for a deliberate, manual `apt full-upgrade`.
- **Pinned signing key.** Same as Docker: if Tailscale rotates its key, the
  run fails with a checksum mismatch instead of trusting the new key
  silently. Review the change, then update `tailscale_gpg_sha256`.
- **Release read from facts.** The repository follows the VM's Ubuntu
  release, so a newer release needs no code change.
- **Tailscale SSH on.** Tailnet SSH is authenticated by your tailnet
  identity and access policy, so remote administration does not depend on
  copying keys. On the LAN, OpenSSH with your key is unchanged.
- **The server's own DNS is not set here.** Turning off Tailscale DNS on the
  server belongs to the Pi-hole phase, since it only matters where Pi-hole
  runs; see [Pi-hole](pihole.md).

## Manual steps

- **Join the tailnet** after the first run: `sudo tailscale up` on the VM,
  then approve the device in the Tailscale admin console. Ansible does not
  hold a Tailscale auth key.
- **Reboot** when the run reports one.

Both are steps in the [deployment guide](../deployment-guide.md).

## Verify

- A second run reports no changes, apart from new package updates.
- Proxmox shows the VM's IP addresses on its **Summary** page, which means
  the guest agent answers.
- `tailscale status` on the VM lists it as connected.

## Open questions

- `unattended-upgrades` is Ubuntu's default and stays as is: security
  updates install on their own, but reboots are not scheduled.
- In check mode, a newly added Tailscale repository cannot be used yet, so
  the install tasks are skipped on the first preview of a new VM.
