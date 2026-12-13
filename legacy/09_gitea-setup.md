# Gitea setup

## Decisions and current state

Gitea is planned as a Docker Compose application, with persistent data under
`/srv/docker/gitea` on the Ubuntu root filesystem. Deployment is not yet
implemented. Docker must be verified ready before Gitea preparation runs.
The planned production Compose configuration uses the legacy
`restart: unless-stopped` policy. This requires the Docker daemon to start
and does not guarantee application readiness; a manually stopped container
remains stopped. The policy has not yet been implemented or tested for Gitea.

The selected host ports are:

| Purpose | Host port | Notes |
|---|---:|---|
| Gitea web interface | TCP 3000 | HTTP initially; no TLS at the Gitea web endpoint |
| Git over SSH | TCP 222 | Separate from Ubuntu administration SSH on TCP 22 |

The user chose HTTP initially rather than a private certificate authority.
HTTP credentials and content are not encrypted on the LAN; Tailscale encrypts
traffic carried through its tunnel. HTTPS can be revisited later. Do not treat
Tailscale encryption as protection for a direct LAN HTTP connection.

Both the web and Git SSH interfaces are intended for the LAN and authorized
Tailscale clients, with no public internet exposure or router port forwarding.
The chosen DNS approach uses two names in Pi-hole: `git.home.arpa` for the
server's LAN address and `git-tail.home.arpa` for its Tailscale address.
Clients must use a name appropriate to their network and a resolver that can
query Pi-hole. These are planned address records, not yet configured.

Gitea has a configured `ROOT_URL` and an advertised SSH domain; neither has
been selected yet. Current Gitea documentation also describes
`PUBLIC_URL_DETECTION=auto`, which can use request headers for public URLs.
That does not by itself establish that redirects, background links and SSH
clone URLs work correctly with both names. Test those behaviors before relying
on the two-name design.

The legacy Compose example publishes ports on all interfaces. Docker's
forwarding rules can bypass ordinary UFW restrictions; do not deploy that
example without a reviewed and tested binding and firewall strategy. IPv6
handling and behavior when Tailscale is unavailable remain to be decided.

## Isolated VM 101 test preparation

`deployments/files/gitea/compose.test.yml` is a **test-only configuration**,
managed separately from the production deployment playbook. It follows the
legacy rootful Docker image, SQLite and bind-mounted `/data` approach, but
publishes web and SSH only on IPv4 loopback at host ports 13000 and 12222. Web
setup would use an SSH tunnel; the test deliberately does not establish LAN or
Tailscale access.

The candidate image is `gitea/gitea:28.4.0`: GitHub listed `v28.4.0` as the
latest Gitea release, and Docker Hub listed the matching multi-platform tag
when checked on 2026-12-08. The image-index digest reported by Docker Hub was
`sha256:aa90e8f00b755b0d665214ab9c14447ea44d3190dbe6b6d0cb46cd9c4f55d309`;
the Compose file uses the version tag, not an immutable digest pin. Recheck
supported versions and security updates before production.

The test specifies UID/GID 1000, which a read-only check showed belongs to
`manoloess` on VM 101. The separate bind source
`/srv/docker/gitea/data-test` must be created explicitly with suitable
ownership before starting; do not adopt or change existing data without
inspection. The test container uses `restart: "no"` and configures the
advertised SSH port as 12222; production is still planned for port 222 and
`unless-stopped`. No administrator password or key is included. The
installation wizard and database create persistent data, so preserve it until
the user approves cleanup.

A read-only listener check on VM 101 found no TCP listeners on ports 3000, 222,
13000 or 12222 at that time; this does not reserve them. VM 101's Compose CLI
accepted the test configuration, but that does not validate startup or
isolation. The existing `/srv/docker/gitea` was empty, the `data-test` directory
was absent, and no `gitea-test` Compose containers were listed. Recheck before
making changes. Docker documents that localhost-published ports could be
accessible from the same layer-2 network in versions older than 28.0.0; VM 101's
daemon reported Docker 29.10.1 on this check. Loopback publication is not a
substitute for checking Docker direct-routing and firewall configuration.

With user approval, a one-off Ansible run on VM 101 rechecked the VM and UID,
unoccupied ports, absent test project and paths, Docker daemon version and
configuration, normal DNS and existing Pi-hole DNS. It created only the
`data-test` directory and `compose.test.yml`, then pulled and started the
test project (`ok=25`, `changed=3`, `failed=0`). Docker created the
`gitea-test_default` bridge network, with IPv4 subnet `172.18.0.0/16`; the
container was named `gitea-test-gitea-1`. The source Compose file remains
in the repository and the copied file is root-owned.

After startup, Docker reported the container running with restart policy
`no` and the intended writable `/srv/docker/gitea/data-test` bind mount.
`docker port` and `ss` showed web and SSH only at `127.0.0.1:13000` and
`127.0.0.1:12222`. The local HTTP root returned 200 and the Gitea installation
page title; the local SSH port presented an OpenSSH banner. From the main PC,
TCP attempts to VM 101's LAN address on each test port timed out. These
checks do not establish isolation from every network or container. Existing
Pi-hole answered LAN DNS over UDP and TCP, and VM 101's host DNS continued
using router `192.168.1.1`.

The user completed the installation wizard and confirmed administrator login
through the SSH tunnel. Repository operations have not yet been tested. The
container, bridge network, image and persistent test data remain on VM 101;
do not remove them without user approval.

The user confirmed the wizard opens through the SSH tunnel. A read-only check
of non-secret fields found SQLite database path `/data/gitea/gitea.db`,
run user `git`, internal HTTP port `3000`, advertised SSH port `12222`, and
an initial application URL of `http://localhost:3000/`. For this isolated
test, use `http://127.0.0.1:13000/` as the application URL so it matches the
tunnel; this is not the production canonical URL. Create the test
administrator interactively and do not record its password. Disabling open
registration during setup requires completing the administrator fields. A
subsequent read-only check confirmed SQLite, the test URL and SSH port,
`INSTALL_LOCK = true`, and `DISABLE_REGISTRATION = false`: self-registration
is still enabled on this loopback-only test instance. The user chose to leave
it enabled for this test and handle registration during production
deployment. Review and verify the setting before any broader exposure.

The test SSH service's ED25519 host-key fingerprint was checked against both
the container's persistent `/data/ssh/ssh_host_ed25519_key.pub` and its
loopback listener; both showed
`SHA256:xk5b+MlS9AK5tk0a/7Q/Dv6gcCr2UcIW48uzZUqdlWA`. This is the test
instance's host key, not VM 100's future Gitea key.

### Test playbook

`deployments/gitea_test.yml` is a standalone **VM 101-only** playbook for the
isolated Compose project. It requires the existing `/srv/docker` and
`/srv/docker/gitea` parent directories and UID/GID 1000, and checks the
reviewed Docker settings and loopback bindings. It refuses to replace a
different Compose file, adopt populated data without the matching project,
or recreate a service whose Compose configuration hash has changed. It does
not remove existing data, networks or containers. A normal run can pull the
test image, create missing test resources, or start a stopped test container;
check mode only verifies the VM hostname and skips deployment.

The existing test service was started by the earlier one-off run. A subsequent
normal run of `gitea_test.yml` checked the existing project and returned
`ok=22 changed=0 failed=0`; the same container ID remained running, HTTP
returned 200 and Pi-hole still resolved a LAN query. A check-mode run
returned `ok=3 changed=0 failed=0`, with deployment skipped. The playbook's
fresh-resource creation and failure paths have not been exercised. It is
not a production Gitea deployment and does not configure production firewall,
URLs or registration.

References: [Gitea Docker
installation](https://docs.gitea.com/installation/install-with-docker), [Gitea
server
settings](https://docs.gitea.com/administration/config-cheat-sheet#server-server),
and [Docker port
publishing](https://docs.docker.com/engine/network/port-publishing/).

The historical [Gitea plan](../../legacy_desired_state/08-gitea-git-service.md)
is a reference, not a verified deployment.
