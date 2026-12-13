# Firewall

One UFW rule list for every host service; Docker and Tailscale caveats.

Code: `server_setup/tasks/firewall.yml`

## Purpose

Limits incoming traffic to the services this server offers, from the LAN
and the tailnet only. It is the first phase of `server_deployment.yaml`, so
every later service starts behind it.

## What the playbook does

1. Installs `ufw`.
2. For each entry in `firewall_rules`, allows the port from `lan_subnet`.
3. For each entry, allows the port on the `tailscale0` interface.
4. Sets the default policies: deny incoming, allow outgoing.
5. Enables UFW.

## Variables and switches

| Variable | Default | Set in | Effect |
|---|---|---|---|
| `lan_subnet` | your LAN | `group_vars` | Source allowed on the LAN rules |
| `firewall_rules` | see below | `group_vars` | Ports opened on the LAN and the tailnet |
| `pihole_enable_web_access` | `false` | `host_vars` | Adds the Pi-hole web rule |

The rule list:

| Name | Port | Protocol | Condition |
|---|---|---|---|
| `ssh` | 22 | tcp | always |
| `samba` | 445 | tcp | always |
| `dns` | 53 | udp, tcp | always |
| `gitea-web` | 3000 | tcp | always |
| `gitea-ssh` | 222 | tcp | always |
| `pihole-web` | 80 | tcp | `pihole_enable_web_access` |

A rule's `enabled` key turns it off; it defaults to on.

## Decisions and why

- **One list for the desired end state.** Every port is defined in one
  place, not in each service's tasks. A port opens even if its service
  failed; nothing listens on it then, so the fault is the service, not the
  firewall.
- **Rules before enabling.** UFW is enabled only after the SSH rules exist,
  so the run never locks itself out.
- **Source subnet, not interface.** LAN rules match `lan_subnet` only. With
  one network interface, adding the interface name would add nothing.
- **Containers use host networking.** Docker-published ports bypass UFW's
  input rules through Docker's own NAT chains. Pi-hole and Gitea therefore
  run with host networking, so this list controls them like any other
  service. A container with published ports needs its access controlled by
  its bind address instead.
- **Tailscale decides tailnet access.** Tailscale's `ts-input` chain accepts
  `tailscale0` traffic before UFW sees it, so the tailnet access policy is
  the real control there. The `tailscale0` rules stay as defence in depth,
  in case that behaviour changes.

## Manual steps

None.

## Verify

- `sudo ufw status verbose` shows deny incoming, and each rule from the
  list twice: from the LAN subnet and on `tailscale0`.
- SSH from the LAN still works after the run.

## Open questions

- **Rules are only added.** Removing an entry from the list, or turning it
  off, leaves the old rule on the host; delete it by hand with
  `ufw delete`. Rebuilding the rules from scratch on every run would fix
  this, at the cost of a moment where SSH depends on rule order.
- **IPv4 only on the LAN.** LAN rules use an IPv4 subnet, so LAN clients
  using IPv6 cannot reach the services. The `tailscale0` rules cover both.
