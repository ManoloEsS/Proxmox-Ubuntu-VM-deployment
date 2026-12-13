# Linux Server & Network Infrastructure Lab

A homelab that turns one small machine into a self-hosted server: a Proxmox
VE host running an Ubuntu Server VM with file sharing, Git hosting and
network-wide DNS filtering, reachable from the LAN and over Tailscale. The
server is built and maintained with Ansible, and every step, decision and
limitation is documented so it can be rebuilt on any hardware that meets
the requirements.

It demonstrates Linux administration, networking, service deployment,
security and documentation:

| Area | Shown by |
|---|---|
| Virtualisation | Proxmox host, LVM-thin storage, cloud-init VM templates, scheduled backups with a restore test |
| Linux administration | Packages, users and groups, systemd units and overrides, mounts, sudo |
| Networking | Addressing plan, DHCP reservations, DNS, host firewall, Tailscale tailnet |
| Services | Samba, Docker Compose, Pi-hole, Gitea |
| Automation | Idempotent Ansible playbooks, check mode, per-host switches, templates |
| Security | Key-based SSH, deny-by-default firewall, pinned repository keys and images, no exposure to the internet |

## Architecture

```mermaid
flowchart TB
  internet((Internet)) --- router[Router: DHCP, NAT]
  router --- lan[LAN]
  lan --- pve
  lan --- clients[LAN clients]
  tailnet[Tailscale tailnet] --- remote[Remote clients]
  subgraph pve[Proxmox VE host]
    vm[Ubuntu Server VM]
  end
  tailnet --- vm
  vm --- samba[Samba]
  vm --- docker[Docker]
  docker --- pihole[Pi-hole]
  docker --- gitea[Gitea]
```

Clients on the LAN and the tailnet use Pi-hole for DNS, which forwards to
Cloudflare. The server itself resolves through Cloudflare directly, so it
keeps working when Pi-hole is down. Nothing is published to the internet.

## Services

| Service | Port | Reached from | Details |
|---|---|---|---|
| SSH | 22/tcp | LAN, tailnet (Tailscale SSH) | [Bootstrap](docs/modules/bootstrap.md) |
| Samba | 445/tcp | LAN, tailnet | [Samba](docs/modules/samba.md) |
| Pi-hole DNS | 53/udp, 53/tcp | LAN, tailnet | [Pi-hole](docs/modules/pihole.md) |
| Pi-hole web UI | 80/tcp | LAN, tailnet, once enabled | [Pi-hole](docs/modules/pihole.md) |
| Gitea web | 3000/tcp | LAN, tailnet | [Gitea](docs/modules/gitea.md) |
| Gitea SSH | 222/tcp | LAN, tailnet | [Gitea](docs/modules/gitea.md) |

All ports are controlled by one firewall rule list; see
[Firewall](docs/modules/firewall.md). Pi-hole and Gitea run on
[Docker](docs/modules/docker.md) with host networking.

## Repository layout

```text
proxmox_setup/       Host playbook specific to the reference build (SA510)
server_setup/        Ansible for the Ubuntu VM
  ansible.cfg, hosts.yaml, group_vars/, host_vars/
  bootstrap.yml        Base packages, guest agent, Tailscale
  server_deployment.yaml   Firewall, Samba, Docker, Pi-hole, Gitea
  tasks/, templates/
docs/
  deployment-guide.md  Every step, in order
  glossary.md          Placeholders and fixed names
  modules/             One doc per playbook phase
  platform/            Proxmox host, VM provisioning, backups
  templates/           Worksheet to fill in while deploying
```

## Where to start

Follow the [deployment guide](docs/deployment-guide.md). It starts with the
hardware requirements and the tools on the admin PC, and ends with a
verified, backed-up server. The [glossary](docs/glossary.md) explains every
placeholder, and the [worksheet](docs/templates/worksheet.md) records your
values.

## Status and roadmap

The deployment is automated, and the production VM has been rebuilt from
scratch by following the deployment guide. Planned next:

- DNS names for the services (`git.home.arpa`) through Pi-hole local
  records, so Gitea's URLs work from the tailnet too.
- IPv6 on the LAN firewall rules.
- An off-host copy of the backups, and alerts on failed backup jobs.
- A second DNS server, so clients keep DNS when the VM is down.
- Provisioning the VMs with OpenTofu.

This is a single-server homelab, not a production environment: no high
availability, redundant storage or monitoring.
