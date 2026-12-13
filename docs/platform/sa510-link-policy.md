# WD Blue SA510 SATA link policy

Specific to the [reference build](proxmox.md#reference-build): this step was
added for one SSD model on one machine and is not part of the general
deployment. It is kept as a record of troubleshooting a hardware-specific
fault.

## Purpose and scope

The 500 GB WD Blue SA510, serial `245212A00357`, experienced intermittent
SATA link resets, failed I/O and disconnections while hosting `vm-storage`.
Changing cables and motherboard ports did not eliminate the errors. With the
Linux SATA link policy set to `max_performance`, extended SMART tests passed
and the host was observed overnight without matching kernel errors.

This is a **provisional mitigation**, not proof of the root cause or a
guarantee that the SSD, power connection, controller or firmware is healthy.
Maintain tested backups outside this host and continue monitoring. It changes
Linux SATA link power management, not BIOS settings.

The setting applies to the SATA host/link associated with the identified SSD,
not necessarily to the disk alone. A shared host could affect other devices.
The host number and `/dev/sdX` name may change after reboot or recabling.

## Host configuration

| Host file | Purpose |
|---|---|
| `/usr/local/sbin/sa510-link-policy` | Resolve the serial-based by-id path, derive the current SCSI host and set and verify `max_performance`. |
| `/etc/systemd/system/sa510-link-policy.service` | Run the helper at boot after udev settles, ordered before `pve-guests.service`. |
| `/etc/udev/rules.d/99-sa510-link-policy.rules` | Request the service when a block disk with the matching ATA serial appears. |

The service is enabled. It ran successfully after a controlled reboot and the
effective `host4` policy was `max_performance`. The udev rule matched
`udevadm test`; an actual disk-disappearance/reappearance event has not been
tested. Boot ordering does not guarantee that a failed service blocks guest
startup. The mitigation is applied after device discovery, not necessarily
before the very first disk I/O. It is not continuous enforcement if another
program changes the policy later. `systemd-udev-settle.service` can delay boot
while waiting for device events.

## Ansible deployment

The dedicated playbook and source files are in `proxmox_setup/`. They target
the Ansible host `pve` and this specific SSD serial; do not apply them to other
hosts without reviewing the device identity and configuration. The playbook
checks the by-id device exists, installs the helper, service and rule, enables
the service, reloads systemd or udev when needed, and applies the policy if
the current value differs. It does not reboot or trigger a device event.

From the project root, assuming SSH alias `pve` identifies the intended
Proxmox host and `manoloess` has sudo access:

```bash
mise exec -- ansible-playbook \
  -i 'pve,' -u manoloess --ask-become-pass --check \
  proxmox_setup/sa510-link-policy.yml
```

After reviewing the preview, omit `--check` to apply. Check mode cannot create
a service and then actually enable it, reload systemd or udev, apply the
policy, or prove boot and reappearance behavior. The read-only current-policy
inspection still runs. Review existing host files and proposed changes before
deployment; the copy tasks create backups when replacing files.

## Verification

Identify the SSD by model and serial and resolve its current host:

```bash
lsblk -d -o NAME,PATH,SIZE,MODEL,SERIAL
readlink -f /dev/disk/by-id/ata-WD_Blue_SA510_2.5_500GB_245212A00357
readlink -f /sys/block/<SSD_DEVICE_NAME>/device
```

The device path contains the current `hostN`. Inspect its policy and the boot
service for the current boot:

```bash
cat /sys/class/scsi_host/<hostN>/link_power_management_policy
sudo systemctl is-enabled sa510-link-policy.service
sudo journalctl -b -u sa510-link-policy.service --no-pager
```

The policy should be `max_performance`; the oneshot service can be inactive
after successfully completing. A successful service log must not substitute
for checking the current policy.

The rule can be evaluated against the SSD's current sysfs path:

```bash
sudo udevadm test /sys/class/block/<SSD_DEVICE_NAME> 2>&1 |
  grep -E 'sa510-link-policy|SYSTEMD_WANTS'
```

This is a rule-evaluation test, not proof of a real reconnect. Do not unplug a
live disk in use to test it. After any reboot or cabling change, re-identify the
SSD and its host; don't assume earlier device names remain valid. Check kernel
logs for new SATA errors during representative usage, and restore-test backups.

## Recovery

If this mitigation causes problems, use the Proxmox console. Disabling the
service and removing the rule changes host configuration; review the impact,
back up the files, and reload systemd and udev as appropriate. Removing the
configuration does not itself reset the current kernel policy. Do not wipe or
repair storage based only on a policy failure.
