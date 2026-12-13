# Docker

Docker's apt repository with a pinned key, and the Engine packages.

Code: `server_setup/tasks/docker.yml`

## Purpose

Provides Docker Engine and Compose for the containerised services (Pi-hole,
Gitea). Each service keeps its Compose file and data under
`/srv/docker/<service>` on the root disk.

## What the playbook does

1. Fails if a package that conflicts with Docker's official packages is
   installed (`docker.io`, `podman-docker`, `containerd`, `runc` and
   similar). Nothing is removed.
2. Installs Docker's signing key to `/etc/apt/keyrings/docker.asc` and
   checks it against a pinned checksum.
3. Adds Docker's repository for the VM's Ubuntu release.
4. Installs Docker Engine, the CLI, containerd, Buildx and the Compose
   plugin.
5. Enables and starts Docker, and checks that `docker compose` works.

## Variables and switches

| Variable | Default | Set in | Effect |
|---|---|---|---|
| `docker_gpg_sha256` | pinned hash | `group_vars` | Expected SHA-256 of Docker's signing key |
| `docker_root` | `/srv/docker` | `group_vars` | Parent directory of each service's Compose project |

## Decisions and why

- **Docker's packages, not Ubuntu's.** Docker's repository tracks current
  Engine and Compose releases; Ubuntu's `docker.io` lags behind and mixing
  the two breaks installs.
- **Refuse conflicts, do not remove them.** A conflicting package may
  belong to something else on the host, so the run stops and leaves the
  decision to you.
- **Pinned signing key.** A key rotation fails the run with a checksum
  mismatch instead of being trusted silently. Review it, then update
  `docker_gpg_sha256`.
- **Release read from facts.** The repository follows the VM's Ubuntu
  release.
- **No `docker` group for the admin user.** Membership is equivalent to
  root without a password, so Docker commands go through `sudo`.

## Manual steps

None.

## Verify

- `sudo docker version` shows both client and server.
- `sudo docker compose version` works.
- A second run reports no changes.

## Open questions

- Docker's own data (`/var/lib/docker`: images, container layers) stays on
  the root disk with the default settings; there is no log rotation or
  image pruning yet.
- In check mode on a new VM, the install is skipped, because the
  repository it adds does not exist yet.
