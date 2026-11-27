# Ubuntu Server Ansible setup

This is the planned automation workflow; the existing deployment scaffold is not yet implemented. Complete the access checks in [VM provisioning](vm-provisioning.md) first.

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

### 8.2 Proposed repository structure

```text
ubuntu_server_setup/
├── ansible.cfg                 # Empty scaffold
├── deployments/                # Inventory, requirements and playbook scaffolds
├── desired_state/              # Service and operations documentation
├── vm-provisioning.md
└── ansible-setup.md
```

The following is an example of a future inventory, not the current empty `deployments/hosts.yaml`:

```yaml
---
all:
  children:
    ubuntu_servers:
      hosts:
        ubuntu-server:
          ansible_host: 192.168.1.100
          ansible_user: manoloess
          ansible_python_interpreter: /usr/bin/python3
```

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

### 8.3 Initial bootstrap playbook (proposed, not executed)

`ansible/playbooks/bootstrap.yaml`:

```yaml
---
- name: Bootstrap Ubuntu Server
  hosts: ubuntu_servers
  become: true
  gather_facts: false
  tasks:
    - name: Ensure Python is installed
      ansible.builtin.raw: |
        if command -v python3 >/dev/null 2>&1; then
          echo PYTHON_PRESENT
        else
          apt-get update &&
          apt-get install -y python3 python3-apt &&
          echo PYTHON_INSTALLED
        fi
      register: python_bootstrap
      changed_when: "'PYTHON_INSTALLED' in python_bootstrap.stdout"

    - name: Gather facts
      ansible.builtin.setup:

    - name: Install essential packages and guest agent
      ansible.builtin.apt:
        name:
          - python3
          - python3-apt
          - sudo
          - curl
          - git
          - ca-certificates
          - qemu-guest-agent
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Enable and start QEMU guest agent
      ansible.builtin.systemd_service:
        name: qemu-guest-agent
        enabled: true
        state: started
```

`raw` works without remote Python; normal Ansible modules generally require it. The Ubuntu cloud image should already have Python. The guest agent enables IP reporting and guest integration in Proxmox. Wait for cloud-init package operations to finish before running the playbook.

The following commands illustrate a future layout; the referenced playbooks do not yet exist:

```bash
ansible ubuntu_servers -m ansible.builtin.ping
ansible-playbook playbooks/bootstrap.yaml -K
ansible-playbook playbooks/site.yaml -K --check --diff
ansible-playbook playbooks/site.yaml -K
```

The site playbook and roles need to be implemented first; these commands are the planned workflow. Check mode is not fully supported by every module; avoid exposing secrets in diff output. Rerun deployments to verify idempotency. Keep networking, SSH and firewall changes staged to avoid locking yourself out.

Future roles can manage packages, users, sudo, SSH hardening, firewall, updates, Docker/Compose, systemd services, monitoring and backups. Keep secrets out of Git; use Ansible Vault or a dedicated secrets manager.

## References

These are reference links for future verification; this runbook is based on the setup conversation and supplied command output, not a fresh audit of the live host.

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox cloud-init support](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com/)
- [Cloud-init documentation](https://cloudinit.readthedocs.io/en/latest/)
- [Ansible documentation](https://docs.ansible.com/)
- [OpenTofu documentation](https://opentofu.org/docs/)
