# Samba deployment: test VM and troubleshooting

This is a record of manual steps and observed results, not a finished
end-to-end production installation guide. The test VM is separate from VM 100.
The application playbook is incomplete: Samba shares and accounts, Docker,
Gitea and Pi-hole are not yet deployed. These instructions describe the
observed environment; verify IDs, paths, addresses and storage before reuse.

## Test environment

| Item | Observed configuration |
|---|---|
| Template | VM 9000, `ubuntu-2404-template` |
| Test guest | VM 101, `ubuntu-samba-test`; 2 cores, 2 GiB RAM, `onboot=0` |
| Network | `vmbr0`, MAC `BC:24:11:8F:97:78`, DHCP `192.168.1.58` at testing; not a reservation |
| Root disk | `vm-storage:vm-101-disk-0`, `scsi0`, 16 GiB |
| Test disk | `vm-storage:vm-101-disk-1`, `scsi1`, 2 GiB; ext4 label `samba-test`, UUID `f405bec6-27aa-49c8-9cb4-08d587d57b7a` |
| Account | `manoloess`, main-PC SSH public key; password-required sudo manually verified |

The production VM is 100, with its own Samba disk UUID. Never assume a
guest's `/dev/sdX` name persists, and do not use the production disk or UUID
to perform these destructive test scenarios. Thin-provisioned disks share
physical storage; monitor capacity.

## Manual test VM provisioning

1. On Proxmox, inspect `sudo /usr/sbin/qm list`,
   `sudo /usr/sbin/pvesm status`, `sudo /usr/sbin/qm config 9000` and
   `sudo /usr/sbin/pvesm list vm-storage`. Confirm the template, free ID,
   existing volumes and storage capacity. The Proxmox user needed `sudo` and
   full `/usr/sbin/` paths because `qm` and `pvesm` were not in its PATH.
2. From the main PC, copy **only** the existing public SSH key and compare
   fingerprints. Confirm the destination before overwriting an existing file:

   ```bash
   scp ~/.ssh/id_ed25519.pub pve:~/vm-101-ssh-key.pub
   ssh-keygen -lf ~/.ssh/id_ed25519.pub
   ssh pve 'ssh-keygen -lf ~/vm-101-ssh-key.pub'
   ```

3. On Proxmox, with VM ID 101 confirmed unused, create and configure the
   full clone before its first boot:

   ```bash
   sudo /usr/sbin/qm clone 9000 101 --name ubuntu-samba-test --full 1 \
     --storage vm-storage
   sudo /usr/sbin/qm set 101 --ciuser manoloess \
     --sshkeys /home/manoloess/vm-101-ssh-key.pub \
     --ipconfig0 ip=dhcp --onboot 0
   sudo /usr/sbin/qm resize 101 scsi0 16G
   sudo /usr/sbin/qm set 101 --scsi1 vm-storage:2
   sudo /usr/sbin/qm config 101
   sudo /usr/sbin/qm start 101
   ```

   `vm-storage:2` allocates a **new** 2 GiB disk; do not repeat it when
   reattaching an existing disk. Verify `scsi0` and `scsi1` before boot.
   In the guest, `hostname`, `ip -br address`, `lsblk` and `df -h /`
   confirmed the test VM, DHCP address, disks and expanded root filesystem.
4. Set an account password privately with `sudo passwd manoloess`. Inspect
   `/etc/sudoers` and `/etc/sudoers.d`; this image had
   `/etc/sudoers.d/90-cloud-init-users` granting passwordless sudo. With the
   password known and a recovery console available, the following override was
   added on this test VM:

   ```bash
   echo 'manoloess ALL=(ALL:ALL) PASSWD:ALL' |
     sudo tee /etc/sudoers.d/99-manoloess-password >/dev/null
   sudo chmod 0440 /etc/sudoers.d/99-manoloess-password
   sudo visudo -cf /etc/sudoers
   sudo -k
   sudo -v
   ```

   Validation passed, and a fresh SSH session prompted for and accepted the
   password. Keep a working session and Proxmox console available when changing
   sudo; investigate any validation error before closing the session. A
   non-interactive sudo denial was not separately recorded for this VM.
   Automating this policy in bootstrap was discussed but deferred; there is
   initial passwordless-sudo exposure until the manual change is made.
5. Inside VM 101, inspect disks with
   `lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINTS` and
   `sudo wipefs -n /dev/sdb`. The observed 2 GiB `/dev/sdb` had no signatures
   and was not mounted. After verifying its identity, it was formatted:

   ```bash
   sudo mkfs.ext4 -L samba-test /dev/sdb
   lsblk -f /dev/sdb
   ```

   **Formatting erases data.** The device name above is historical, not an
   instruction to format `/dev/sdb` on another system. Confirm the VM, disk,
   size, signatures and absence of needed data before any format.

## Deployment and observed tests

Inventory `deployments/hosts.yaml` contains both VMs in `ubuntu_servers`.
The test VM's DHCP address may change: verify the address and SSH host identity
before use. Always restrict test playbook runs with `--limit ubuntu-samba-test`;
without it, the play targets both hosts. Confirm that the host-specific
`samba_disk_uuid` matches the test filesystem.

From the project root on the main PC:

```bash
ansible -i desired_state/ubuntu_server_setup/deployments/hosts.yaml \
  ubuntu-samba-test -m ping
ansible-playbook -i desired_state/ubuntu_server_setup/deployments/hosts.yaml \
  --limit ubuntu-samba-test --check --ask-become-pass \
  desired_state/ubuntu_server_setup/deployments/server_deployment.yaml
ansible-playbook -i desired_state/ubuntu_server_setup/deployments/hosts.yaml \
  --limit ubuntu-samba-test --ask-become-pass \
  desired_state/ubuntu_server_setup/deployments/server_deployment.yaml
```

The `--ask-become-pass` option prompts for the VM's sudo password; the
deployment playbook no longer prompts on its own. Alternatively, for an approved
unattended run, Ansible can read a temporary protected password file with
`--become-password-file`. Never put the password in Git or CLI arguments; remove
the file immediately after the approved run. The bootstrap playbook has its own
existing prompt and has not been changed. Check mode is a partial preview: it
did not create and mount `/srv/files`, install Samba, or test the service
override. A normal run also configures/enables UFW and creates Gitea/Pi-hole
data directories. Keep an existing SSH session and the Proxmox console
available; verify a new connection after firewall changes.

| Test | Observed result |
|---|---|
| Initial deployment | Correct ext4 UUID mounted at `/srv/files`; Samba installed and startup override loaded. Fresh LAN SSH worked after UFW activation. |
| Repeat with disk mounted | `changed=0`, `failed=0` before the later `nofail` change. |
| Start Samba with correct mount | `smbd` active; `ExecStartPre` UUID/type check succeeded. |
| Stop mount with `systemctl stop srv-files.mount` | Mount disappeared and `smbd` became inactive; starting `smbd` remounted the disk and started it. |
| Missing disk, original fstab options | Guest entered emergency mode; mount and Samba jobs failed by dependency. |
| Missing disk, `defaults,nofail` | Guest reached `running` and SSH worked; mount and `smbd` remained inactive. Startup was initially `starting` and settled after the missing-device timeout, roughly 90 seconds. |
| Playbook with disk missing | Samba setup skipped, later directory task ran, final assertion failed as intended. |
| Hidden file in unmounted directory | Playbook refused to hide it, rescued and reported the Samba failure, continued to the later directory task, then failed overall. |
| Recovery | Reattached original disk, verified expected UUID mounted and `smbd` active; after the hidden-file test removed only the disposable file and verified recovery again. |
| Shared directory and local access | Deployment added `manoloess` to the existing `sambashare` group and created `/srv/files/shared` on the test disk as `root:sambashare`, mode `2770`. In a fresh SSH session, `manoloess` created a file that inherited the group; the disposable file was then removed. |
| Repeat with shared directory present | The playbook accepted the existing directory and group membership; recap reported `changed=0`, `failed=0`. |
| Manual Samba account | `smbpasswd -a manoloess` reported the account added; `pdbedit -L -u manoloess` listed it. |
| Existing Samba configuration | `testparm -s` loaded the configuration successfully and displayed the default printer shares. It warned that the test VM's NetBIOS name was too long and that GnuTLS allowed weak crypto; the warnings are accepted for now and have not been investigated or changed. |
| Share block deployment | The playbook validated and added the managed `files` share block on VM 101; recap reported `changed=1`, `failed=0`. |
| Effective share configuration | `testparm -s` displayed the intended path, valid group and creation modes, with the printer shares still present. A direct query returned `guest ok = No`. |
| Repeat with share configured | The managed share task reported `ok`; recap reported `changed=0`, `failed=0`. |
| Local SMB login and listing | Installed `smbclient` manually on VM 101 and connected to `//127.0.0.1/files` as `manoloess`, entering the password at the prompt. An interactive `ls` succeeded. |
| Local SMB directory creation | `manoloess` created `.samba-write-test` via SMB; `stat` showed `manoloess:sambashare`, mode `2770`. A second user's access remains untested. |
| Local SMB file creation | Uploaded `/etc/hostname` to a new disposable directory using `smbclient`; the resulting file was `manoloess:sambashare`, mode `0660`. |
| LAN firewall task | The playbook's LAN TCP 445 UFW task reported `changed` on VM 101; a subsequent `ufw status verbose` showed TCP 445 allowed from `192.168.1.0/24`. |
| LAN SMB login and listing | From the main PC's toolbox, `flatpak-spawn --host smbclient //192.168.1.58/files -U manoloess` authenticated and listed the share. |
| LAN SMB file creation | Uploaded the main PC's hostname file to a new test directory via SMB; on VM 101 the file was `manoloess:sambashare`, mode `0660`. Tailscale access remains untested. |
| Service and Tailscale firewall tasks | A later deployment run reported the `smbd` enable/start task as `ok` and the `tailscale0` TCP 445 UFW task as `changed`. A subsequent UFW report showed IPv4 and IPv6 TCP 445 rules on `tailscale0`; Tailscale was not connected on VM 101 and SMB access was not tested. |

`nofail` has been tested on VM 101, not deployed to VM 100 by these tests.
Docker installation has been tested on VM 101; Gitea and Pi-hole deployments
remain placeholders. A simulated Docker conflict on VM 101 verified that their
preparation is skipped and the final play fails; actual application rescue
paths have not been tested. Wrong-existing-mount and conflicting
fstab scenarios were not tested. The playbook's empty-directory check applies
when the playbook performs its preflight, not to an automatic boot-time mount.
The service UUID check runs at startup, not continuously; a real disk failure
or all possible runtime replacement scenarios have not been validated.
`nmbd` was observed running in the missing-disk boot; it is separate from
`smbd`. Tailscale access and a second user's ability to edit files remain
untested. Existing SSH sessions must reconnect to pick up new group membership.

### Manual Samba account setup

For now, creating Samba accounts and changing their passwords are manual
operations, separate from the deployment playbook. Each user needs an existing
Linux account and a Samba password. On the intended VM, inspect the account
database first:

```bash
sudo pdbedit -L
sudo pdbedit -L -u manoloess
```

Investigate database errors rather than assuming an account is absent. On
VM 101, the successful listing was empty, and the individual lookup said
`Username not found!` with exit code 255. Only after confirming the account
was absent, it was created interactively:

```bash
sudo smbpasswd -a manoloess
sudo pdbedit -L -u manoloess
```

Enter the Samba password privately, preferably different from the Linux sudo
password; don't put it in the repository or command arguments. The listing
verifies the account exists, not that network authentication works. Do not
rerun account creation blindly for an existing account: password changes
should be deliberate.

The chosen test account uses the same password for Linux and Samba. These are
still separate password databases. The existing `unix password sync = yes`
setting can synchronize some Samba-initiated changes; changing the Linux
password directly does not automatically update the Samba password. Sharing a
password also means a compromised Samba password can compromise Linux access.

### Planned share configuration

The agreed share is `files`, backed by `/srv/files/shared`, for authenticated
members of `sambashare`, initially `manoloess`. Guest access to this share is
disabled. The deployment has a managed share block validated using `testparm`
and is intended to leave the existing printer shares in place. The share block
was added on VM 101 and its effective settings inspected. Local SMB
authentication, listing, directory creation and file creation succeeded;
group-write behavior across users has not yet been verified. The playbook's
LAN TCP 445 rule was applied on VM 101; LAN SMB login, listing and upload
succeeded. The TCP 445 `tailscale0` UFW task reported a change on VM 101,
and a later UFW report showed the rule. Tailscale access has not been tested.
VM 101 has not run the bootstrap and its
Tailscale connection has not been verified. Tailnet access policy and guest
firewall behavior both require separate verification. The Samba service may
reload configuration while running; configuration deployment is not a firewall.

### Production deployment deferred

The user chose to finish Samba's current implementation and defer deployment
to VM 100. LAN and local access worked on VM 101; Tailscale access remains an
untested assumption, not a verified result. The playbook now explicitly enables
and starts `smbd` after the mount and share checks, reloads it when the managed
share block changes, then configures LAN and `tailscale0` TCP 445 UFW rules.
Those service-management and firewall tasks ran successfully on VM 101, and
the post-run Tailscale UFW rules were displayed; actual Tailscale access was
not tested. Check mode skips these service and firewall tasks.

The `testparm` warnings about VM 101's long NetBIOS name and GnuTLS permitting
weak crypto are accepted for now, not resolved. The GnuTLS message does not
identify the authentication actually negotiated by a client. Samba's existing
`[printers]` and `[print$]` shares and global guest-related defaults were
preserved. `guest ok = no` was verified for `files` only. The TCP 445 rules
allow clients to reach the Samba listener, not just this one share; Samba and
filesystem permissions still control access to each share. The Tailscale rule
allows inbound TCP 445 on `tailscale0`; tailnet policy also controls access.
Neither rule forwards ports from the public internet. Existing firewall rules
are not removed if a later Samba phase fails.

When ready to deploy to VM 100:

1. Confirm VM 100's SSH and sudo access, `/srv/files` state, the identity and
   UUID of its attached 100 GiB disk, the existing Samba configuration and
   membership of `sambashare`. Do not reuse VM 101's UUID or assume device
   names.
2. Review the playbook and inventory, preview where practical, and target only
   `ubuntu-server`. The normal run changes UFW, mounts storage, installs Samba,
   prepares the share and explicitly enables/starts `smbd`. It also creates
   application data directories. Keep console access and a working SSH session.
3. Create the Samba account manually only after checking it does not already
   exist; use the account procedure above. Confirm the intended passwords
   privately. The playbook does not provision or reset Samba passwords.
4. Verify the mounted UUID, `smbd` status, effective share settings and
   firewall; test an authenticated LAN connection and file access. Confirm the
   intended Tailscale policy and test it when practical; until then it is
   unverified.
5. At the first production backups, confirm both `scsi0` and `scsi1` are
   included and perform an isolated restore test of the VM and shared files.
   Keep an independent off-host copy of important data. A backup job or a
   successful archive alone does not prove recovery works.

The startup mount identity check is not continuous monitoring. The playbook's
empty-directory preflight is not performed for automatic boot-time mounting,
and `nofail` was tested only for a missing disk on VM 101. Those limitations,
the untested second-user collaboration and the accepted warnings remain
documented rather than assumed resolved.

### Manual share verification performed on VM 101

After the playbook created the directory and share, the following checks were
run inside `ubuntu-samba-test`:

```bash
findmnt -T /srv/files/shared -o TARGET,SOURCE,UUID,FSTYPE
stat -c '%A %a %U:%G %n' /srv/files/shared
getent group sambashare
sudo testparm -s
sudo testparm -s --section-name=files --parameter-name='guest ok'
sudo ufw status verbose
```

The mount matched the test UUID, the directory was `root:sambashare` mode
`2770`, `manoloess` was a supplementary group member, and the effective guest
setting was `No`. UFW showed TCP 445 allowed from `192.168.1.0/24`. A fresh
SSH session picked up the new group membership; the user created
`/srv/files/shared/.write-test`, confirmed it inherited `sambashare`, and
removed that disposable file.

For local SMB testing, `smbclient` was installed manually with
`sudo apt update` and `sudo apt install smbclient`. It is now included in the
bootstrap playbook for future runs, but the changed bootstrap has not been run
on VM 101. The following command was run inside VM 101; the password was
entered at the prompt:

```bash
smbclient //127.0.0.1/files -U manoloess
```

At the interactive `smb: \>` prompt, `ls` listed the share. A disposable
directory was created with `mkdir .samba-write-test`; its on-disk mode was
verified as `2770`, then it was removed with `rmdir`. A separate new directory
`.samba-file-test` was used to upload `/etc/hostname` as
`.samba-file-test/hostname`; the resulting file had mode `0660` and group
`sambashare`.

For the LAN test, the main PC used its **host** `smbclient` from the toolbox:

```bash
flatpak-spawn --host smbclient //192.168.1.58/files -U manoloess
```

After authenticating, `ls` succeeded; a new `.samba-lan-test` directory was
created and the main PC host's `/etc/hostname` was uploaded into it as
`hostname`. On VM 101, `stat` showed mode `0660`, owner `manoloess` and group
`sambashare`. An earlier upload attempt failed because the directory had not
yet been created.

Cleanup of the `.samba-write-test` directory and the LAN test file and
directory was confirmed. Cleanup of the local `.samba-file-test` upload and
directory was suggested but **not confirmed** in the recorded output. Before
cleanup, verify the expected test VM and inspect the exact files; never remove
unrelated data. If it is the disposable file created above, remove that exact
file and then its empty directory:

```bash
rm /srv/files/shared/.samba-file-test/hostname
rmdir /srv/files/shared/.samba-file-test
```

## Troubleshooting and recovery

- **Guest agent not running:** Proxmox's guest-agent query did not respond on
  first boot. The agent reports guest information such as addresses; it does
  not provide networking. Use the VM console or router DHCP list and match the
  VM MAC to find the guest. Guest-agent recovery was not investigated here.
- **Console login / SSH:** An SSH public key alone is not a console password.
  Set a guest password privately after obtaining access; don't put credentials
  or private keys in documentation. Verify SSH host fingerprints separately.
- **Missing-disk diagnosis:** `findmnt -M /srv/files`,
  `systemctl is-system-running`, and
  `systemctl status srv-files.mount smbd.service --no-pager -l` reveal mount
  and service state. Dependency jobs can fail even if `systemctl --failed`
  shows no failed units.
- **Restore the VM 101 disk:** Shut down VM 101 cleanly; confirm
  `sudo /usr/sbin/qm status 101` says `stopped`. When testing absence,
  `sudo /usr/sbin/qm set 101 --delete scsi1` detached the disk and
  `qm config 101` showed `unused0: vm-storage:vm-101-disk-1`. Do **not**
  delete the unused volume. To restore this exact disk:

  ```bash
  sudo /usr/sbin/qm set 101 --scsi1 vm-storage:vm-101-disk-1
  sudo /usr/sbin/qm config 101
  sudo /usr/sbin/qm start 101
  ```

  Verify the exact volume before reattaching; then in the guest check
  `findmnt -M /srv/files -o TARGET,SOURCE,UUID,FSTYPE` and
  `systemctl is-active smbd.service`. Never format as a recovery step.
- **Hidden-file test cleanup:** With the test disk unmounted and confirmed by
  `findmnt -M /srv/files`, the test created only
  `/srv/files/.samba-mount-test`. After the expected refusal, that exact
  disposable file was removed, the directory checked empty, and `smbd`
  started to remount the test disk. Do not delete real files to make a
  deployment pass; investigate and preserve them instead.
