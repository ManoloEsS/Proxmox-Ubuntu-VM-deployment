# Ubuntu Server Ansible bootstrap

The bootstrap playbook has been implemented and run on VM 100. The application
deployment playbook has partial firewall and Samba storage tasks; the services
are not fully configured. Complete the access checks in
[VM provisioning](../../docs/platform/vm-provisioning.md) first.

## 8. Ansible configuration management

Ansible runs on the main PC (control node), not the Ubuntu guest. The guest
needs network connectivity, SSH authentication, a compatible Python interpreter
and appropriate sudo access. Cloud-init handles the initial user, keys and
network.

### 8.1 Test connectivity

On the main PC:

```bash
ansible --version
# If Ansible is not installed, use the control machine's apt or dnf
# package manager.
ansible all -i '192.168.1.100,' -u manoloess -m ansible.builtin.ping
ansible all -i '192.168.1.100,' -u manoloess -b -K \
  -m ansible.builtin.command -a 'whoami'
```

The trailing comma makes the inline inventory a host list. Ansible ping
validates SSH and Python execution, not ICMP. `-b` enables privilege escalation;
`-K` requests the sudo password (may be unnecessary for passwordless cloud-image
sudo). Both tests succeeded at `.100`, returning `pong` and `root`.

### 8.2 Repository structure

```text
ubuntu_server_setup/
├── 04_ansible-bootstrap.md
├── 05_storage-setup.md
├── 06_vm-provisioning.md
├── 07_samba-test-vm.md
├── 08_docker-setup.md
├── 09_gitea-setup.md
├── 10_pihole-setup.md
└── deployments/
    ├── hosts.yaml
    ├── bootstrap.yml
    ├── firewall_inspection.yml
    ├── gitea_test.yml
    ├── server_deployment.yaml
    └── tasks/
        ├── firewall.yml
        ├── samba.yml
        ├── docker.yml
        ├── gitea.yml
        ├── pihole.yml
        └── pihole_deploy.yml
```

`server_deployment.yaml` is the deployment entry point: it statically imports
the task files in order and reports recorded Samba, Docker, Gitea and Pi-hole
failures at the end. It uses Ansible's standard `--ask-become-pass` option for
interactive sudo, or `--become-password-file` for an approved unattended run; it
no longer prompts by itself. The separate bootstrap playbook still has its own
prompt. Application tasks run only after Docker is verified ready. Gitea
deployment for production remains unimplemented; the separate `gitea_test.yml`
manages only the isolated VM 101 test. Pi-hole deployment is opt-in and has
manual resolver and firewall-review prerequisites; see [Pi-hole
setup](10_pihole-setup.md). The application blocks record errors separately.
Check mode does not verify Docker and skips application deployment. These task
files are not standalone playbooks; individual component runs and their
prerequisites have not been defined. Firewall failures, unreachable hosts or
other unrescued failures can stop the play before the final summary.

The current `deployments/hosts.yaml` includes both `ubuntu-server` (VM 100)
and `ubuntu-samba-test` (VM 101) in `ubuntu_servers`. Use `--limit` to select
the intended VM and verify its address before running a playbook. The test
VM's address was dynamically assigned. The Python interpreter is discovered
automatically.

Example configuration for `ansible.cfg` (not yet applied):

```ini
[defaults]
inventory = deployments/hosts.yaml
roles_path = roles
host_key_checking = True
retry_files_enabled = False

[privilege_escalation]
become_method = sudo
become_user = root
```

Keep Ubuntu automation separate from hypervisor automation. Target
`ubuntu_servers` for Ubuntu-specific playbooks.

### 8.3 Run the bootstrap playbook

From the **project root on the control machine**, preview the bootstrap:

```bash
mise exec -- ansible-playbook \
  -i desired_state/ubuntu_server_setup/deployments/hosts.yaml \
  --limit ubuntu-server --check \
  desired_state/ubuntu_server_setup/deployments/bootstrap.yml
```

After reviewing the preview, run the playbook:

```bash
mise exec -- ansible-playbook \
  -i desired_state/ubuntu_server_setup/deployments/hosts.yaml \
  --limit ubuntu-server \
  desired_state/ubuntu_server_setup/deployments/bootstrap.yml
```

The playbook prompts privately for the become password in an interactive
session. It assumes SSH, Python 3 and sudo are already available on the VM. It
checks cloud-init, configures the Tailscale repository, refreshes APT metadata
and upgrades packages, installs essential packages including `smbclient` for
SMB diagnostics and the QEMU guest agent,
starts the agent and Tailscale service, enables the Tailscale SSH preference and
reports whether Ubuntu requests a reboot. It does not reboot.

Check mode is a partial preview. On a fresh VM, the simulated repository and
package installation cannot make Tailscale available to subsequent tasks; the
playbook reports skipped Tailscale checks. Repository file existence alone does
not verify the signing key or APT cache. A simulated package upgrade cannot
predict a reboot marker that the real upgrade might create.

The bootstrap completed successfully on VM 100. Tailscale authentication is a
separate manual step: run `sudo tailscale up` on Ubuntu if it is not already
authenticated, approve the device as needed, and test a new Tailscale SSH
connection against the tailnet policy. Keep LAN SSH available for recovery.

The application deployment playbook and future roles still need implementation;
see [Samba test VM](07_samba-test-vm.md) for the current test results.
Keep secrets out of Git; use Ansible Vault or a dedicated secrets manager.

## References

These are reference links for future verification; this runbook is based on the
setup conversation and supplied command output, not a fresh audit of the live
host.

- [Proxmox VE administration
  guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- [Ansible documentation](https://docs.ansible.com/)
- [OpenTofu documentation](https://opentofu.org/docs/)
