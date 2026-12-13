# Pi-hole setup

## Purpose and current state

Pi-hole is planned to provide DNS filtering and local records for LAN and
authorized Tailscale clients. The router remains the DHCP server. The user
chose Docker Compose with host networking, consistent with the legacy plan.
A LAN-test Pi-hole container has been started on VM 101. The production
deployment phase is implemented but has not been run. Router and tailnet DNS
settings have not been changed for this work.

The intended final client configuration is for LAN clients to use Pi-hole
as DNS, and for Pi-hole to be configured as DNS for tailnet clients as well,
so both groups benefit from filtering. Router/DHCP and Tailscale DNS changes
are a later migration step, not part of starting the container. Verify actual
client settings, IPv4/IPv6 behavior, tailnet policy and MagicDNS behavior;
merely starting Pi-hole does not redirect clients to it.

Tailscale's [Pi-hole guide](https://tailscale.com/kb/1114/pi-hole) describes
adding the Pi-hole's **Tailscale IP** as a custom global nameserver and
enabling **Override DNS servers** for tailnet clients. Its
[DNS documentation](https://tailscale.com/kb/1054/dns) notes that clients
must accept tailnet DNS settings, that access controls must permit access to
the resolver, and that exit nodes can change which resolver is used. It also
warns that multiple nameservers need not be queried in order: an unfiltered
fallback can bypass Pi-hole. MagicDNS handles tailnet device names separately;
test both MagicDNS and filtering after migration rather than disabling
MagicDNS across the tailnet. Adding another filtered resolver may provide
redundancy, but one Pi-hole alone is a DNS availability dependency.

The selected initial upstream resolvers are Cloudflare `1.1.1.1` and
`1.0.0.1`, configured directly rather than through the router to avoid a
potential forwarding loop during a later DNS migration. Ordinary DNS to
these addresses is not encrypted; encrypted upstream DNS is not part of the
initial decision.

The user chose the legacy Compose restart policy, `restart: unless-stopped`,
for the production Compose file; the VM 101 test continues to use
`restart: "no"`. With the Docker daemon enabled, the
planned policy normally restarts an eligible container after daemon or host
restart, but a manually stopped container remains stopped. A restart policy
alone does not guarantee DNS readiness, correct firewall or resolver state,
or recovery from a persistent configuration or data failure.

The user chose to set the Pi-hole web password manually, rather than maintain
a plaintext Compose secret file, following the same general approach as
Samba account setup. Pi-hole stores the password hash in persistent
configuration; protect that data and its backups. On a fresh start without a
configured password, Pi-hole may generate one and write it to container logs,
so restrict initial web access and treat logs as sensitive. Set the intended
password interactively without placing it in Git, CLI arguments or chat.
The user reported setting the password on VM 101 and successfully logging in
through an SSH tunnel after the port-53 test and subsequent rollback. Login
has not yet been re-tested after the later LAN-test recreation.

The chosen image version is `pihole/pihole:2026.11.0`, the latest published
Docker release checked on 2026-12-08. Docker Hub showed that version tag and
`latest` pointing to the same multi-platform image-index digest at the time:
`sha256:66c798d79a95c2691f280329c3611dba1746117c61c9f331907ca35a06a52778`. The
image was pulled for the VM 101 test; the production deployment has not been
run. A version tag is more predictable than `latest` but is not inherently
immutable; the digest is recorded for verification, not configured as a digest
pin. Review upstream security releases and deliberately update the selected
version. See the [release
notes](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.11.0) and
[Docker tags](https://hub.docker.com/r/pihole/pihole/tags).

The proposed Gitea records are `git.home.arpa` for the server's LAN address
and `git-tail.home.arpa` for its Tailscale address. DNS availability, client
configuration and Gitea's canonical URL still require testing.

The intended production DNS policy allows TCP and UDP 53 from the LAN and
authorized Tailscale peers, denying other sources. The user also chose LAN
and authorized Tailscale access to the Pi-hole web interface, following the
legacy plan's HTTP port 80. LAN HTTP does not encrypt the admin password or
page content; traffic carried through Tailscale is encrypted by its tunnel.
The user chose to test **LAN access only**
on VM 101 and defer Tailscale setup and testing until the production VM
deployment. No router DHCP or tailnet DNS change is part of the VM 101 test.

`deployments/files/pihole/compose.yml` is the production configuration
based on the legacy plan. It is wired into Ansible but has not been deployed.
It uses host networking, the chosen image and upstreams, `unless-stopped`,
DNS listening mode `ALL`, and initially an IPv4 loopback-only HTTP listener
on port 80. A separate `compose.web.yml` overlay enables IPv4/IPv6 network
HTTP listeners after the password and access policy are reviewed. The
configuration does not create the bind source automatically, enable DHCP or
Pi-hole NTP functions, or supply a web password. DNS mode `ALL` accepts all
origins at the application level: the deployment must establish and verify
appropriate host firewall and tailnet restrictions before the service is
exposed. In particular, do not rely on an unverified firewall to prevent an
open resolver. The admin password is to be configured manually; a generated
initial password may appear in sensitive container logs. VM 101's Compose CLI
accepted the configuration with `docker compose config --quiet`; this did not
start a container or verify the listeners. The configuration does not set a
timezone.

### Deployment procedure

Use the [legacy Pi-hole
guide](../../legacy_desired_state/09-pihole-dns-service.md) as the baseline,
with the decisions and safeguards in this document taking precedence. In
particular, do not use the legacy plaintext password file or change the server's
own resolver to Pi-hole as part of initial deployment.

1. Inspect the target's existing resolver, firewall, port 53 and port 80
   listeners, Compose projects and persistent paths. Record the exact
   `/etc/resolv.conf` target and any existing resolver settings for recovery.
   Do not replace an unfamiliar configuration or existing data.
2. Keep a working, independent upstream resolver while releasing the
   `systemd-resolved` stub, as tested on VM 101. Verify ordinary host DNS
   before starting Pi-hole. Have console access and a rollback path available.
3. Prepare persistent storage and the Compose file without replacing existing
   data. Establish and review host firewall restrictions for DNS and web
   access before starting the host-networked service. Include IPv6 and the
   effective Tailscale policy; the `ALL` listening mode is not an access
   control. Restrict initial web access until the password is set.
4. Start Pi-hole, set its web password interactively, then verify health,
   listeners, DNS over UDP and TCP, the web interface, and LAN and Tailscale
   access and restrictions. Treat container logs as sensitive.
5. Only after separate review and approval, configure real DNS records and
   consider changing DHCP or tailnet DNS. Verify clients and recovery from a
   Pi-hole outage first; avoid a resolver forwarding loop.

The Pi-hole phase of `deployments/server_deployment.yaml` is disabled unless
`pihole_deploy_enabled` is explicitly set. It requires Docker to be ready,
`pihole_lan_interface` to name the LAN interface, and explicit
`pihole_access_reviewed` and `pihole_resolver_reviewed` confirmations. These
confirmations are not automated proof of safe firewall or resolver settings.
The phase verifies UFW is active and denies incoming traffic by default, tests
host DNS, checks for conflicting files, existing data, project containers and
listeners, and refuses to replace an unfamiliar Compose file. On a fresh
project it requires ports 53 and 80 to be free.

After preflight, it creates missing directories and Compose file, adds UFW
allows for IPv4 `192.168.1.0/24` on the chosen LAN interface and for
`tailscale0` on UDP and TCP 53, and starts Compose, waiting up to 120 seconds
for health. It does not configure Tailscale access controls, manage the
resolver, or verify reachability from other devices. It never removes
pre-existing firewall rules. UFW status alone does not prove that other rules,
including Tailscale's, cannot bypass the intended restrictions.

The phase creates a missing `/srv/docker/pihole` and its `etc-pihole` data
directory with mode `0750`; it does not change the ownership or mode of an
existing directory. The tested Pi-hole image's startup script recursively
changes ownership inside its `/etc/pihole` bind mount to the container's
`pihole` user. On VM 101 that user mapped to host UID/GID 1000. Treat the
data as sensitive and review UID mapping and ownership before using existing
data; the phase refuses nonempty data without its matching Compose project.

For the initial deployment **do not set** `pihole_enable_web_access`: the
base Compose configuration binds HTTP only to `127.0.0.1:80`, and the phase
does not add TCP 80 allows. Inspect the actual listeners after startup; the
production listener configuration has not yet been runtime-tested.

After setting a password, verifying login through an SSH tunnel and reviewing
the firewall and tailnet policy, rerun with both
`pihole_enable_web_access=true` and `pihole_web_password_configured=true`.
The latter is an operator confirmation, not an automated password check.
The phase requires an existing project, adds the web UFW rules and applies
the network-listening overlay; this recreates the container with its existing
data. Verify IPv4 and IPv6 listeners and access afterward. Omitting
`pihole_enable_web_access` on a later enabled run switches the listener back
to loopback and may recreate the container, but does **not** remove UFW rules
already added. There is no LAN IPv6 allow rule in this phase; Tailscale rules
may include IPv6 and other effective rules may supersede UFW.

Set the password interactively on the target without an argument:

```bash
sudo docker exec -it pihole-pihole-1 pihole setpassword
```

For initial login, use an SSH tunnel to the target's loopback port 80 and
open `/admin/`; check the actual container name with `sudo docker ps` first.
Do not paste the password into a command, Git, logs, or chat.

Before enabling the phase on a target, inspect `resolvectl status`,
`ls -l /etc/resolv.conf`, `systemd-analyze cat-config systemd/resolved.conf`,
`ss -lntu`, and the effective firewall and Tailscale policy. On a host using
the systemd stub, the legacy guide's stub-disable and non-stub symlink
approach was tested on VM 101, but it must be reviewed against the target's
actual configuration. Record the original symlink and existing drop-ins,
verify an independent upstream that cannot loop through Pi-hole, and have
console recovery before making a resolver change. The playbook does not make
or roll back that change.

After those prerequisites and a separate deployment approval, an example
first run from the project root is:

```bash
ansible-playbook -i desired_state/ubuntu_server_setup/deployments/hosts.yaml \
  --limit ubuntu-server --ask-become-pass \
  -e '{"pihole_deploy_enabled":true,"pihole_access_reviewed":true}' \
  -e '{"pihole_lan_interface":"<LAN_INTERFACE>"}' \
  -e '{"pihole_resolver_reviewed":true}' \
  desired_state/ubuntu_server_setup/deployments/server_deployment.yaml
```

Replace `<LAN_INTERFACE>` with the reviewed interface. This is the full
deployment playbook, not a Pi-hole-only run. For the later web-access run, use
the same reviewed variables and add `"pihole_enable_web_access":true` and
`"pihole_web_password_configured":true` to the JSON object. A subsequent enabled
run can start a manually stopped container and can recreate the Compose-managed
container if its configuration differs; the data bind mount is retained. If the
phase fails after making changes, it records the failure but does not
automatically undo firewall rules, files or containers. Inspect the state before
recovery.

The new phase passed syntax checking. A read-only preflight on VM 101
deliberately stopped at its occupied port 53 (`changed=0`). After introducing
the loopback-first web configuration, Compose accepted the base and merged
web-overlay configurations and a separate read-only guard test refused network
web access without an existing production project (`changed=0`). The
production start, actual web listener behavior, transition to the web overlay,
idempotent rerun, firewall additions and failure recovery remain untested.
VM 101 currently has its separate LAN-test container listening on port 53;
do not start the production configuration over it or replace its test data.

### VM 100 read-only inspection

On inspection, VM 100 had `eth0` at `192.168.1.100/24` and an active
`tailscale0`. The systemd stub owned UDP and TCP 53 on `127.0.0.53` and
`127.0.0.54`; no port-80 listener appeared. `/etc/resolv.conf` pointed to
`../run/systemd/resolve/stub-resolv.conf`, and no active stub override appeared
in `systemd-analyze cat-config systemd/resolved.conf`.

Unlike VM 101, VM 100's `resolvectl status` showed both router DNS
`192.168.1.1` and Tailscale DNS with the `~.` default-route domain. A registry
query used `tailscale0`. Its non-stub resolver file listed Tailscale DNS
addresses before the router. Switching to that file would change how
applications use per-link DNS and may introduce a loop if tailnet DNS later
points to Pi-hole, depending on the eventual forwarding configuration. The
server's own startup, outage and recovery DNS needs review separately from
the intended tailnet client DNS. Do not disable Tailscale DNS on the server
without considering MagicDNS; no decision to do so has been made. No resolver
or Tailscale changes were made. A read-only `getent` query also resolved the
server's MagicDNS name. Test both that name and an external name when preparing
the resolver and again after changing tailnet DNS.

The non-privileged inspection found no `/srv/docker` or resolver drop-in
directory at that time. The user subsequently supplied privileged firewall
output from `ubuntu-server`: UFW was active and denied incoming traffic by
default, with LAN and Tailscale SSH allows and no Pi-hole rules listed.
However, both IPv4 and IPv6 INPUT chains jumped to Tailscale's `ts-input`
before UFW, and that chain accepted traffic arriving on `tailscale0` without
port restrictions. Thus UFW's displayed rules do **not** restrict those
Tailscale packets; access depends on the effective tailnet policy. This also
applies to other services, not just Pi-hole. The actual tailnet policy has not
been verified. The user chose to review and document the effective tailnet
access policy manually during production deployment, not before that stage.
Recheck all observations at deployment time; do not flush or reorder existing
firewall chains.

`deployments/files/pihole/compose.lan-test.yml` is a VM 101
overlay for the existing test configuration. It selects DNS port 53 and
Pi-hole `BIND` mode on `eth0`; the existing test configuration keeps web
administration on IPv4 loopback and disables DHCP and Pi-hole NTP functions.
This is a LAN-only test configuration, not the later LAN-plus-Tailscale
production configuration.

Before this LAN test, VM 101 had `eth0` at `192.168.1.58/24`, UFW active with
incoming denied by default and no DNS allow rule, and its original
`systemd-resolved` stub configuration restored. Its IPv4 and IPv6 iptables
INPUT policies both showed DROP. The main PC had a route to VM 101 from
`192.168.1.40`; addresses can change. Docker Compose accepted the merged
test configuration.

With user approval, the LAN test reapplied the resolver preparation, added
only LAN-scoped TCP and UDP port-53 UFW rules on `eth0`, and recreated the
test container with its existing persistent data and the LAN overlay. No
router DHCP, tailnet DNS or client default-resolver settings were changed.
The actual test state remains in place: the two UFW rules are present,
`/etc/systemd/resolved.conf.d/90-pihole-test.conf` disables the stub,
`/etc/resolv.conf` points at the systemd non-stub uplink file, and Pi-hole is
running the LAN overlay on port 53. The VM continues to use the router
`192.168.1.1` for its own DNS.

`ss` showed DNS listeners on `127.0.0.1`, `192.168.1.58`, `::1` and the
`eth0` IPv6 link-local address. The web listener remained on
`127.0.0.1:8081`. The main PC queried `example.com` over IPv4 UDP and TCP.
A temporary exact deny rule returned `0.0.0.0` with `Blocked (denylist)`
over both protocols; the rule was removed and the name returned NXDOMAIN.
A temporary local record returned `192.0.2.20` over both protocols, then was
removed and returned NXDOMAIN. The existing exact denylist and local-record
list were empty before and after the respective tests.

The main PC reached VM 101's IPv6 link-local address with ICMPv6, but DNS
queries to that address timed out over UDP and TCP. This is consistent with
the current IPv6 default-deny firewall but does not establish behavior for
all IPv6 or off-LAN sources. No disallowed IPv4 network or Tailscale client
was tested. The container reported healthy and its web endpoint returned
HTTP 302; web login has not yet been re-tested after this recreation.
The LAN test is not the production network-facing configuration.

The user chose to defer further test and network configuration work until the
production deployment. At that time, review actual Tailscale and LAN access,
IPv4 and IPv6 firewall behavior, web administration exposure, local DNS
records, restart/readiness behavior, and backup/restore. Before changing router
DHCP or tailnet DNS, confirm Pi-hole's upstream and the server's own resolver
cannot form a loop, have a recovery path and verify real clients. The current
VM 101 test was not a full production migration or a test of third-party
adlists, an unauthorized IPv4 network, or an actual resolver outage.

## VM 101 baseline

A read-only inspection of `ubuntu-samba-test` found:

- DHCP-provided DNS server `192.168.1.1` on `eth0`.
- `/etc/resolv.conf` resolves to `/run/systemd/resolve/stub-resolv.conf`;
  `resolvectl` reports stub mode.
- TCP and UDP port 53 are listening on loopback addresses `127.0.0.53` and
  `127.0.0.54`. A wildcard listener on port 53 may conflict with these.
- No TCP port 80 listener appeared in the `ss` output at that time.
- `/srv/docker/pihole` exists as `root:root` mode `0755` and was empty when
  inspected before the test. Recheck before deployment; do not overwrite
  existing data without review.
- A later listener inspection showed no TCP or UDP listener on port 1053
  and no TCP listener on port 8081. This is a point-in-time check, not a
  reservation of those ports.
- `resolvectl query example.com` succeeded through the current DNS setup.
  `docker ps -a` listed no containers. Neither check proves the future
  Pi-hole deployment works.

The initial test must not change router DHCP, tailnet-wide DNS or the VM's own
resolver to Pi-hole. Host-network port ownership, resolver continuity, upstream
DNS, firewall exposure and rollback need a deliberate plan before deployment.
No network-wide DNS migration is authorized by this document.

## Staged port test

The user approved first running Pi-hole on an unused **test DNS port**, such as
TCP/UDP 1053, leaving Ubuntu's port-53 stub and resolver configuration
unchanged. Pi-hole documents `FTLCONF_dns_port` for this purpose. Query the
test port explicitly from VM 101 and inspect actual listeners and firewall
behavior. A nonstandard DNS port is for diagnostics only: ordinary DHCP DNS
clients expect port 53. Verify port availability before starting.

With host networking, Pi-hole's defaults can also create web and NTP
listeners. Plan explicit loopback-only web binding for the isolated test and
disable unused Pi-hole NTP service and time synchronization; do not assume
changing the DNS port alone makes the container private. Inspect IPv4 and
IPv6 listeners and effective firewall behavior. Pi-hole's documented default
DNS binding can be wildcard, so access restrictions must be verified rather
than inferred from its listening mode.

The review-only Compose file is
`deployments/files/pihole/compose.test.yml`. It uses the selected image and
Cloudflare upstreams, host networking, DNS port 1053 and Pi-hole's `BIND`
mode on `lo`, and an IPv4 loopback-only web listener on port 8081. DHCP and
Pi-hole's NTP server and synchronization functions are disabled. The
test-specific bind source `/srv/docker/pihole/etc-pihole-test` must exist
before running; the Compose file asks Docker not to create it implicitly.
The configuration does not supply a web password and uses no added
capabilities. VM 101's Docker Compose CLI accepted the file with
`docker compose config --quiet`. It is not wired into the deployment
playbook. A generated initial password may be in the container logs.

With user approval, an isolated test was started on VM 101 after checking the
test ports, existing data paths and containers. The Compose file was copied to
`/srv/docker/pihole/compose.test.yml`, the test-only bind source was created,
and the image was pulled and started as `pihole-test-pihole-1`. No existing
test paths or containers were replaced. The test uses `restart: "no"`; do not
assume it will restart automatically.

Observed after startup:

- Docker reported the container running and later healthy; health status alone
  is not proof that the custom DNS port works.
- `ss` showed DNS on `127.0.0.1:1053` and `[::1]:1053` over UDP and TCP,
  and HTTP on `127.0.0.1:8081`. It showed no listeners on the inspected
  port 123, 80 or 443. This is a point-in-time observation, not a complete
  network security audit.
- `dig @127.0.0.1 -p 1053 example.com` succeeded over UDP and TCP.
- A loopback request to `/admin/` returned HTTP 302. The user subsequently
  confirmed a successful web login through an SSH tunnel.
- `resolvectl status` still showed stub mode and `192.168.1.1` as the VM's
  upstream DNS server. No router or tailnet DNS setting was changed.

With user approval, a local-record test inspected `dns.hosts` and found an
empty list. A temporary `pihole-test.home.arpa` record pointing to the
documentation-only address `192.0.2.10` was added with Pi-hole's
`pihole-FTL --config dns.hosts` command. Direct queries on port 1053 returned
that address over both UDP and TCP. The record list was checked to contain
only the test entry before it was removed; afterward the list was empty and
the test name returned NXDOMAIN. The VM's normal resolver still resolved
`example.com`.

`dns.hosts` is an array: replacing it without reviewing its existing entries
would overwrite those records. Do not repeat the empty-list cleanup on a
Pi-hole containing other records. The real Gitea records and network-wide
DNS are not yet configured.

With user approval, an isolated blocking test confirmed the exact allow- and
denylists were empty, then added only `pihole-block-test.invalid` to the
exact denylist. Queries to port 1053 over UDP and TCP returned `0.0.0.0`
with the `Blocked (denylist)` extended DNS error; `example.com` continued
to resolve. The specific test rule was removed, the exact denylist returned
to empty, and the test name again returned NXDOMAIN. The VM's ordinary
resolver also continued to resolve `example.com`. This tested an explicit
deny rule, not a third-party adlist or network-wide client filtering.

The test container and data remain on VM 101. Preserve them until deliberately
reviewing cleanup; do not remove them merely because this is a test. The
initial logs may contain a generated password and have not been examined.
The user reported setting the intended web password manually and confirmed
login via an SSH tunnel after the earlier loopback-only tests.

## Port-53 transition on VM 101

The user chose the general resolver approach from the legacy plan. A read-only
check found `systemd-resolved` active, `/etc/resolv.conf` pointing to
`../run/systemd/resolve/stub-resolv.conf`, and the non-stub
`/run/systemd/resolve/resolv.conf` listing `192.168.1.1`. The effective
`resolved.conf` output showed no active DNS stub override, and
`registry-1.docker.io` resolved successfully before the change.

The test-only transition is:

1. Recheck and record the resolver configuration and upstream reachability;
   inspect any existing drop-ins and retain the exact original symlink target.
2. **Completed on VM 101:** add a dedicated `DNSStubListener=no` drop-in without
   overwriting existing files, and switch `/etc/resolv.conf` from its verified
   original symlink to the non-stub file. Restart `systemd-resolved`, verify the
   port-53 listeners are released and confirm both normal application DNS and
   `resolvectl` still work through the router. Stop and roll back if either
   check fails.
3. **Completed on VM 101:** separately adapt the test container from DNS port
   1053 to 53, initially retaining loopback-only DNS and web access. Preserve
   the test data and manually configured password. Check port ownership before
   recreating anything, then verify TCP and UDP queries on port 53.
4. **Tested on VM 101:** to roll back, first free port 53 by returning the test
   container to 1053. Then remove only the drop-in created for the test, restore
   the recorded original `/etc/resolv.conf` symlink and restart
   `systemd-resolved`. Verify the stub listeners and normal DNS. Back up or
   inspect files before changing them; never replace an unexpected resolver
   configuration blindly.

This deliberately differs from the later legacy step: the test VM will keep
an **independent upstream resolver**, not point its own DNS to Pi-hole.
Applications that read the non-stub `/etc/resolv.conf` use its listed upstream
servers directly; do not assume that all applications continue using
`systemd-resolved`'s local stub or per-link routing in this mode. Runtime
`resolvectl dns` changes may not persist across network events.

With user approval, step 2 ran on VM 101 using a one-off Ansible play, not the
project deployment playbook. It created
`/etc/systemd/resolved.conf.d/90-pihole-test.conf` containing:

```ini
[Resolve]
DNSStubListener=no
```

It changed `/etc/resolv.conf` from the recorded original relative symlink
`../run/systemd/resolve/stub-resolv.conf` to
`/run/systemd/resolve/resolv.conf`, then restarted `systemd-resolved`.
Afterward `resolvectl status` reported `uplink` mode and router DNS
`192.168.1.1`; port 53 had no listeners; direct router DNS, `getent`,
`resolvectl query`, and Pi-hole's separate port-1053 query succeeded. A
subsequent `getent` check also succeeded. Automatic failure recovery was
prepared for this run but was not needed or tested. The temporary resolver
configuration was later rolled back, then reapplied for the LAN test; it is
not managed by the project deployment playbook.

With separate user approval, the test container was recreated using a new
`deployments/files/pihole/compose.port53-test.yml` overlay, copied to
`/srv/docker/pihole/compose.port53-test.yml` on VM 101. The overlay changes
only `FTLCONF_dns_port` to 53; the original `compose.test.yml` remains at 1053
for a potential rollback. Preflight checks verified the original Compose file,
container identity and bind mount, independent DNS, and that port 53 was free.
The existing `/srv/docker/pihole/etc-pihole-test` bind mount was reused.

After recreation, the container reported healthy; `ss` showed TCP and UDP DNS
listeners only at `127.0.0.1:53` and `[::1]:53`, and the web listener remained
at `127.0.0.1:8081`. UDP and TCP Pi-hole queries for `example.com` succeeded,
as did normal VM name resolution. `resolvectl` continued to report uplink mode
and router DNS `192.168.1.1`. The web endpoint returned HTTP 302, but the
manually configured password was subsequently confirmed to work through the
SSH tunnel after recreation.
No LAN or Tailscale DNS access was configured or tested.

On VM 101, the test data directory is owned by UID/GID 1000, displayed as
`manoloess:manoloess`; `pihole.toml` was mode `0640` with the same owner.
Review the host/container UID mapping and access model before production;
do not blindly change ownership of Pi-hole's existing data.

With user approval, a separate one-off Ansible run tested the rollback:

- It verified both Compose files, the test container's identity and bind
  mount, the original drop-in contents and resolver symlink, and free port
  1053. It recreated only the test container on port 1053, keeping the same
  persistent data.
- After confirming port 53 was free, it removed the unchanged test drop-in,
  restored the original `../run/systemd/resolve/stub-resolv.conf` symlink and
  restarted `systemd-resolved`. The existing drop-in directory was retained.
- The original port-53 stub listeners returned, normal `getent` and
  `resolvectl` queries succeeded, and Pi-hole answered on port 1053 over UDP
  and TCP. The service reported `stub` mode with router DNS `192.168.1.1`;
  the loopback web endpoint returned HTTP 302.
- The same Pi-hole data mount remains in use, and the user confirmed web
  login after this second recreation. The container initially reported health
  `starting`; health was not independently rechecked for this run. Automatic
  fallback on a failure during rollback was not exercised.

This was an intentional rollback from a working state, not a test of actual
resolver or host failure. The later LAN test reapplied the resolver changes
and currently runs on port 53; that LAN-enabled state has not itself been
rolled back yet. Only later, after further recovery planning, consider
changing LAN DHCP or tailnet DNS.

References: [Pi-hole FTL
configuration](https://docs.pi-hole.net/ftldns/configfile/) and [interface
binding behavior](https://docs.pi-hole.net/ftldns/interfaces/).

See the historical [Pi-hole
plan](../../legacy_desired_state/09-pihole-dns-service.md) for context. Its
resolver and router changes must be reviewed and tested against the current
environment rather than applied blindly.
