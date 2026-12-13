# Deployment guide

Every command and manual step, in order, to go from bare hardware to a running
server. Explanations live in the module docs; this guide only links to them.

<!-- Commands are run from server_setup/ unless stated. -->

## Before you start

<!-- Tools on the admin PC (mise, Ansible), SSH keys, Tailscale account, what
you need to know (IPs, disk UUIDs). -->

## 1. Prepare the Proxmox host

<!-- Link to docs/platform/proxmox.md and sa510-link-policy.md. -->

## 2. Create the VM

<!-- Link to docs/platform/vm-provisioning.md. -->

## 3. Attach the data disk

<!-- Add the Samba data disk to the VM, format it ext4 and record its UUID;
link to docs/platform/storage.md. Must happen before the deployment run. -->

## 4. Add the host to the inventory

<!-- hosts.yaml group (prod/test), host_vars file: samba_disk_uuid and per-host
switches. -->

## 5. Bootstrap

<!-- bootstrap.yml with --check --diff, then a real run. -->

## 6. Join the tailnet

<!-- Manual: sudo tailscale up, approve the device, test Tailscale SSH. -->

## 7. Deploy the services

<!-- server_deployment.yaml: check run first, then real run; --tags and --limit.
Runs firewall, Samba, Docker, Pi-hole, then Gitea. -->

## 8. Pi-hole first login and web access

<!-- Set the web password over an SSH tunnel, then set
pihole_web_password_configured and pihole_enable_web_access and rerun. -->

## 9. Point the network at Pi-hole

<!-- Manual: router DHCP DNS server, Tailscale admin console DNS. -->

## 10. Gitea first-run setup

<!-- Wizard: keep SQLite and the prefilled URLs, create the admin account. -->

## 11. Backups

<!-- Proxmox backup job for the VMs and the data disk, plus a restore test;
link to docs/platform/backups.md. -->

## 12. Final checks

<!-- Short checklist across all services, linking to each module's Verify
section. -->
