# Docker and Compose setup

## Decisions and current state

Docker Engine and the Compose plugin will be installed from Docker's official
Ubuntu repository. Docker will run rootful; routine administration will use
`sudo` rather than adding users to the root-equivalent `docker` group.
Persistent application data will remain under `/srv/docker`; Docker's own data
directory is not relocated by creating those paths.

The deployment currently inspects installed package facts for potential
conflicts, including Ubuntu's `docker.io`, `docker-compose-v2`, `containerd` and
`runc` packages. If found, it reports them for manual review; it does not remove
packages, existing containers or data. An inspection failure is recorded for the
final play result. These checks are conservative: a listed package may be needed
by another workload and must not be removed blindly. The package installation
task has run on VM 101. On VM 101, a check-mode run gathered package facts and
found none of the listed conflicts; the play reported `changed=0` and
`failed=0`. After that test, `docker-buildx` was added to the conflict list to
match Docker's current documentation; a subsequent normal VM 101 run also passed
the updated inspection. Neither run exercised the conflict or rescue path or
installed Docker.

Repository setup tasks now target Ubuntu 24.04 (`noble`) using the host's
package architecture and a Docker-specific `Signed-By` key. They download
Docker's key over HTTPS, as in Docker's published installation procedure.
This relies on HTTPS and its certificate trust; it is **not** an independent
fingerprint verification. The tasks stop for manual review if another Docker
Ubuntu source is found, the intended source file differs, or the existing key
differs from the HTTPS download. They do not silently replace those files.
Matching an existing key to the same HTTPS endpoint is not an independent
verification. Other repository URL forms and unusual APT configurations still
require manual review.

The repository tasks run only outside check mode. They can create APT source and
key files, contact Docker and refresh APT metadata. A normal run on VM 101,
before the installation task was added, found no listed package conflicts,
installed the key and repository file, refreshed APT metadata and completed
successfully. `apt-cache policy docker-ce docker-compose-plugin` subsequently
showed both packages uninstalled with candidates from Docker's `noble/stable`
repository. A second normal run on VM 101 accepted the existing key and source
and reported `changed=0`, `failed=0`. The subsequent package task installs
`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin` and
`docker-compose-plugin` using APT's candidate versions and `state: present`. It
refuses package removals, but installation can start the daemon and change host
networking and firewall rules. A normal VM 101 run reported the package
installation task changed and finished successfully. Docker reported active and
enabled, Docker version 29.10.1 and Compose v5.8.1. The user ran `sudo docker
run --rm hello-world` on VM 101: it pulled an image and printed Docker's success
message. The stopped test container was removed by `--rm`; the downloaded image
remains. A subsequent deployment rerun passed the package conflict check and
reported the Docker package task `ok`, with `changed=0` and `failed=0` overall.
The playbook now explicitly enables and starts `docker.service`, then checks
`docker version` and `docker compose version`. A VM 101 deployment run reported
all three tasks `ok` and finished with `changed=0`, `failed=0`. They do not run
a container, and they are skipped in check mode. Ansible records their failures
in the Docker phase's final result; the failure path has not been tested. After
the deployment was split into task files, another normal run limited to VM 101
completed with `changed=0`, `failed=0`; Docker and Compose verification tasks
again reported `ok`.

Docker readiness is marked true only after a normal run verifies the daemon
and Compose commands. If Docker fails, Gitea and Pi-hole preparation is
skipped; if one application's preparation fails, its failure is recorded and
the other can continue. The final assertion includes recorded application
failures. In check mode Docker is not verified and application preparation is
skipped without treating that as a Docker failure. The actual application
deployments are placeholders. A local fixture with simulated Docker
unavailability confirmed both application directory tasks were skipped; a
check-mode fixture with simulated readiness previewed both tasks. These
fixtures did not exercise an actual Docker failure or application rescue.

On VM 101, a full check-mode run used an extra variable to simulate a package
conflict without installing or removing anything. The Docker assertion failed,
its rescue recorded the failure, both application directory tasks were skipped,
and the final assertion failed with the Docker message (`failed=1`,
`rescued=1`, exit code 2), as expected. A subsequent normal run without the
override marked Docker ready, prepared both existing directories and finished
with `changed=0`, `failed=0`. This simulates the Docker failure branch; it
does not prove actual package, daemon or application-rescue failures. The
application deployments remain placeholders. Unreachable hosts and failures
outside the rescue blocks can still prevent the final summary.
The broader deployment also contains real Samba, firewall and
directory tasks, so always use `--limit` and review the full scope before a
normal run.

Docker-published ports can interact with UFW differently from host services.
Review and test the effective firewall before publishing application ports;
do not assume a UFW allow/deny rule alone controls Docker traffic. The planned
Pi-hole host-network configuration has different port and firewall behavior.
Neither application should be deployed based solely on this document.

## Test VM network baseline

Before installing Docker on VM 101, `ip -br address` showed only `lo` and
`eth0` (`192.168.1.58/24`); the default route used `192.168.1.1`. UFW was
active with incoming denied, outgoing allowed and routed traffic disabled. It
listed LAN and `tailscale0` rules for SSH and SMB. The IPv4 `iptables -S`
output showed UFW chains with INPUT and FORWARD policies set to DROP; the
IPv4 NAT table had no added rules. No `docker0` interface or Docker iptables
chains appeared in the recorded output.

This is a point-in-time IPv4 baseline, not a complete IPv6, nftables or
Tailscale policy audit. Repeat `ip -br address`, `ip route`,
`sudo ufw status verbose`, `sudo iptables -S` and
`sudo iptables -t nat -S` after installation to compare. Published-port
exposure needs a separate real traffic test before applications are deployed.

After installation on VM 101, `docker0` appeared at `172.17.0.1/16` with
state DOWN; the route for `172.17.0.0/16` was marked `linkdown`. IPv4
iptables showed Docker chains and FORWARD jumps to `DOCKER-USER` and
`DOCKER-FORWARD` before the UFW forwarding chains. The NAT table showed Docker
hooks and masquerading for the Docker bridge subnet. UFW still displayed the
SSH and SMB rules, but its routed default display changed from `disabled` to
`deny`. These observations do not establish how a published port will behave
or audit every IPv6, nftables or Tailscale rule.

See the historical [Docker host
plan](../../legacy_desired_state/06-docker-host.md) for context; its
package-removal commands require manual review and are not authorization to
remove anything.
