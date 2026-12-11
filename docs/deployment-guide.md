# Deployment guide

Every command and manual step, in order, to go from bare hardware to a
running server. Explanations live in the module docs; this guide only links to them.

<!-- Commands are run from desired_state/ubuntu_server_setup/deployments unless stated. -->

## Before you start

<!-- Tools on the admin PC (mise, Ansible), SSH keys, Tailscale account, what you need to know (IPs, disk UUIDs). -->

## 1. Prepare the Proxmox host

<!-- Link to docs/platform/proxmox.md, storage.md, sa510-link-policy.md, backups.md. -->

## 2. Create the VM

<!-- Link to docs/platform/vm-provisioning.md. -->

## 3. Add the host to the inventory

<!-- hosts.yaml group (prod/test), host_vars file: samba_disk_uuid and per-host switches. -->

## 4. Bootstrap

<!-- bootstrap.yml with --check --diff, then a real run. -->

## 5. Join the tailnet

<!-- Manual: sudo tailscale up, approve the device, test Tailscale SSH. -->

## 6. Deploy the services

<!-- server_deployment.yaml: check run first, then real run; --tags and --limit. -->

## 7. Pi-hole first login and web access

<!-- Set the web password over an SSH tunnel, then set pihole_web_password_configured and pihole_enable_web_access and rerun. -->

## 8. Gitea first-run setup

<!-- Wizard: keep SQLite and the prefilled URLs, create the admin account. -->

## 9. Point the network at Pi-hole

<!-- Manual: router DHCP DNS server, Tailscale admin console DNS. -->

## 10. Final checks

<!-- Short checklist across all services, linking to each module's Verify section. -->
