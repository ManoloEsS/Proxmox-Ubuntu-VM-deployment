# Ubuntu Server Ansible setup

The bootstrap playbook has been implemented and run on VM 100. The application
deployment playbook remains a scaffold. Complete the access checks in
[VM provisioning](vm-provisioning.md) first.

## 8. Ansible configuration management

Ansible runs on the main PC (control node), not the Ubuntu guest. The guest needs network connectivity, SSH authentication, a compatible Python interpreter and appropriate sudo access. Cloud-init handles the initial user, keys and network.

### 8.1 Test connectivity

On the main PC:

```bash
ansible --version
# If Ansible is not installed, use the control machine's apt or dnf package manager.
ansible all -i '192.168.1.100,' -u manoloess -m ansible.builtin.ping
ansible all -i '192.168.1.100,' -u manoloess -b -K -m ansible.builtin.command -a 'whoami'
```

The trailing comma makes the inline inventory a host list. Ansible ping validates SSH and Python execution, not ICMP. `-b` enables privilege escalation; `-K` requests the sudo password (may be unnecessary for passwordless cloud-image sudo). Both tests succeeded at `.100`, returning `pong` and `root`.

### 8.2 Repository structure

```text
ubuntu_server_setup/
├── ansible.cfg                 # Empty scaffold
├── deployments/                # Inventory, bootstrap and deployment scaffold
├── desired_state/              # Service and operations documentation
├── vm-provisioning.md
└── ansible-setup.md
```

The current `deployments/hosts.yaml` targets `ubuntu-server` in the
`ubuntu_servers` group at `192.168.1.100` as user `manoloess`. The Python
interpreter is discovered automatically.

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

Keep Ubuntu automation separate from hypervisor automation. Target `ubuntu_servers` for Ubuntu-specific playbooks.

### 8.3 Run the bootstrap playbook

From the **project root on the control machine**, preview the bootstrap:

```bash
mise exec -- ansible-playbook \
  -i ubuntu_server_setup/deployments/hosts.yaml \
  --check \
  ubuntu_server_setup/deployments/bootstrap.yml
```

After reviewing the preview, run the playbook:

```bash
mise exec -- ansible-playbook \
  -i ubuntu_server_setup/deployments/hosts.yaml \
  ubuntu_server_setup/deployments/bootstrap.yml
```

The playbook prompts privately for the become password in an interactive
session. It assumes SSH, Python 3 and sudo are already available on the VM.
It checks cloud-init, configures the Tailscale repository, refreshes APT
metadata and upgrades packages, installs essential packages and the QEMU guest
agent, starts the agent and Tailscale service, enables the Tailscale SSH
preference and reports whether Ubuntu requests a reboot. It does not reboot.

Check mode is a partial preview. On a fresh VM, the simulated repository and
package installation cannot make Tailscale available to subsequent tasks; the
playbook reports skipped Tailscale checks. Repository file existence alone does
not verify the signing key or APT cache. A simulated package upgrade cannot
predict a reboot marker that the real upgrade might create.

The bootstrap completed successfully on VM 100. Tailscale authentication is a
separate manual step: run `sudo tailscale up` on Ubuntu if it is not already
authenticated, approve the device as needed, and test a new Tailscale SSH
connection against the tailnet policy. Keep LAN SSH available for recovery.

The application deployment playbook and future roles still need implementation.
Keep secrets out of Git; use Ansible Vault or a dedicated secrets manager.

## References

These are reference links for future verification; this runbook is based on the setup conversation and supplied command output, not a fresh audit of the live host.

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- [Ansible documentation](https://docs.ansible.com/)
- [OpenTofu documentation](https://opentofu.org/docs/)
