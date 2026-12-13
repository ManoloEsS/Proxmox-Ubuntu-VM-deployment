# Deployment guide

Every command and manual step, in order, to go from bare hardware to a running
server. Explanations live in the module docs; this guide only links to them.

<!-- Commands are run from server_setup/ unless stated. -->

## Before you start

*Where:* admin PC.

*Steps:*

1. Check the hardware against the
   [requirements](platform/proxmox.md#requirements).
2. Install Git and [mise](https://mise.jdx.dev), clone this repository and
   install its tools (Ansible, with the collections the playbooks use, and the
   Markdown linter):

   ```bash
   git clone <REPO_URL> server_ansible
   cd server_ansible
   mise install
   ```

3. Create an SSH key pair if you have none; cloud-init installs the public key
   on the VM in step 2:

   ```bash
   ssh-keygen -t ed25519
   ```

4. Have ready: the [Proxmox VE ISO](https://www.proxmox.com/en/downloads)
   on a USB stick, a Tailscale account, and admin access to your router.
5. Copy the [worksheet](templates/worksheet.md) and fill in values as you go.

Conventions for the rest of the guide:

- Ansible commands run from `server_setup/` and start with `mise exec --`.
- `-K` prompts for the sudo password.
- Every Ansible run is done twice: with `--check --diff` first, then for real.

*Done when:* `mise exec -- ansible --version` reports ansible-core 2.22, an
SSH key exists, and the worksheet has the LAN subnet and gateway.

## 1. Prepare the Proxmox host
<!-- Link to docs/platform/proxmox.md and sa510-link-policy.md. -->

*Where:*

*Steps:*

*Done when:*

## 2. Create the VM
<!-- Link to docs/platform/vm-provisioning.md. -->

*Where:*

*Steps:*

*Done when:*

## 3. Attach the data disk
<!-- Add the Samba data disk to the VM, format it ext4 and record its UUID;
link to docs/platform/storage.md. Must happen before the deployment run. -->

*Where:*

*Steps:*

*Done when:*

## 4. Add the host to the inventory
<!-- hosts.yaml group (prod/test), host_vars file: samba_disk_uuid and per-host
switches. -->

*Where:*

*Steps:*

*Done when:*

## 5. Bootstrap
<!-- bootstrap.yml with --check --diff, then a real run. -->

*Where:*

*Steps:*

*Done when:*

## 6. Join the tailnet
<!-- Manual: sudo tailscale up, approve the device, test Tailscale SSH. -->

*Where:*

*Steps:*

*Done when:*

## 7. Deploy the services
<!-- server_deployment.yaml: check run first, then real run; --tags and --limit.
Runs firewall, Samba, Docker, Pi-hole, then Gitea. -->

*Where:*

*Steps:*

*Done when:*

## 8. Pi-hole first login and web access
<!-- Set the web password over an SSH tunnel, then set
pihole_web_password_configured and pihole_enable_web_access and rerun. -->

*Where:*

*Steps:*

*Done when:*

## 9. Point the network at Pi-hole
<!-- Manual: router DHCP DNS server, Tailscale admin console DNS. -->

*Where:*

*Steps:*

*Done when:*

## 10. Gitea first-run setup
<!-- Wizard: keep SQLite and the prefilled URLs, create the admin account. -->

*Where:*

*Steps:*

*Done when:*

## 11. Backups
<!-- Proxmox backup job for the VMs and the data disk, plus a restore test;
link to docs/platform/backups.md. -->

*Where:*

*Steps:*

*Done when:*

## 12. Final checks
<!-- Short checklist across all services, linking to each module's Verify
section. -->

*Where:*

*Steps:*

*Done when:*
