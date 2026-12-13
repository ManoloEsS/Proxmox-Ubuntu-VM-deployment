# Pi-hole

LAN and tailnet DNS filtering, the host resolver design and web access.

Code: `server_setup/tasks/pihole.yml`,
`server_setup/templates/pihole/compose.yml.j2`

## Purpose

The DNS server for the LAN and the tailnet: it answers clients, blocks ad
and tracking domains, and forwards the rest to Cloudflare. The router hands
it out through DHCP, and the tailnet uses it as its DNS server.

## What the playbook does

Runs only where `pihole_enabled` is true.

1. **Host resolver.** Turns off Tailscale DNS on the server, writes a static
   `/etc/resolv.conf` with the upstream servers, turns off the
   `systemd-resolved` stub listener to free port 53, and checks that the
   host can still resolve names.
2. **Guards.**
   - Web access requires `pihole_web_password_configured`.
   - UFW must be active with deny incoming, because Pi-hole accepts DNS
     from any source and the firewall is the only access control.
   - Before the first start, ports 53 and 80 must be free.
3. **Deploy.** Creates `/srv/docker/pihole`, renders the Compose file and
   starts the container.

The container runs with host networking. Settings come from environment
variables: listening mode `ALL`, the upstream servers, the web listener,
and Pi-hole's DHCP and NTP servers off.

## Variables and switches

| Variable | Default | Set in | Effect |
|---|---|---|---|
| `pihole_enabled` | `false` | `host_vars` | Runs this phase |
| `pihole_image` | pinned tag | `group_vars` | Pi-hole image and version |
| `pihole_upstreams` | `[1.1.1.1, 1.0.0.1]` | `group_vars` | Pi-hole's upstreams, and the server's own resolvers |
| `pihole_dir` | `/srv/docker/pihole` | `group_vars` | Compose project directory |
| `pihole_data_dir` | `<pihole_dir>/etc-pihole` | `group_vars` | Pi-hole's data, mounted at `/etc/pihole` |
| `pihole_web_password_configured` | `false` | `host_vars` | Confirms the web password is set |
| `pihole_enable_web_access` | `false` | `host_vars` | Web UI on all addresses and port 80 open; otherwise loopback only |

## Decisions and why

- **The server does not use its own Pi-hole.** It resolves through
  Cloudflare directly, so `apt`, image pulls and a fresh deployment work
  while Pi-hole is down. Tailscale DNS is off on the server only; every
  other device uses Pi-hole. The cost is that the server's own lookups are
  not filtered.
- **Stub listener off, not `systemd-resolved` removed.** Only port 53 is
  needed; the service itself stays.
- **Host networking.** Pi-hole sees real client addresses, and the firewall
  rules apply to it; see [Firewall](firewall.md).
- **Listening mode `ALL`.** Answers queries from the LAN and from
  `tailscale0`. The firewall limits who can reach it.
- **Web UI loopback-only until a password exists.** Pi-hole starts with a
  random password, so the UI is not exposed until you set your own.
- **Configuration through environment variables.** The settings Ansible
  manages live in the Compose file, and Pi-hole shows them as read-only in
  the web UI. Blocklists and other UI settings stay in Pi-hole's data.
- **Pi-hole's DHCP and NTP off.** The router keeps serving DHCP.
- **Pinned image tag.** Upgrades are deliberate: change `pihole_image`,
  preview, run.

## Manual steps

In the [deployment guide](../deployment-guide.md):

1. **Set the web password** through the container, then check the login
   over an SSH tunnel to the loopback-only UI.
2. **Open the web UI:** set `pihole_web_password_configured` and
   `pihole_enable_web_access` in `host_vars` and run the playbook again.
3. **Point the network at Pi-hole:** the router's DHCP DNS server, and the
   tailnet's DNS server in the Tailscale admin console.

## Verify

- `dig @<SERVER_IP> example.com` answers over UDP and TCP.
- A known ad domain returns `0.0.0.0`.
- The web UI answers at `http://<SERVER_IP>/admin` once enabled.
- On the server, `/etc/resolv.conf` lists the upstreams and nothing listens
  on `127.0.0.53`.

## Open questions

- **Single DNS server.** When the VM is down, LAN and tailnet clients lose
  DNS unless the router or the tailnet has a fallback.
- **IPv6.** The LAN firewall rules are IPv4 only, so IPv6 clients on the
  LAN cannot reach Pi-hole.
- **Local DNS records** (for example `git.home.arpa`) are not managed yet.
