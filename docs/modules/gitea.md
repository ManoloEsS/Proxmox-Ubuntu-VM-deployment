# Gitea

Git hosting with host networking, web on 3000 and Git SSH on 222.

Code: `server_setup/tasks/gitea.yml`,
`server_setup/templates/gitea/compose.yml.j2`

## Purpose

Private Git hosting for the LAN and the tailnet: a web UI on port 3000 and
Git over SSH on port 222. Nothing is exposed to the internet.

## What the playbook does

Runs only where `gitea_enabled` is true.

1. Looks up `admin_user`'s UID and GID; the container runs as that account.
2. Before the first start, requires ports 3000 and 222 to be free.
3. Creates `/srv/docker/gitea`, and the data directory owned by
   `admin_user` with mode `0750`.
4. Renders the Compose file and starts the container.

The container runs with host networking and SQLite. Settings come from
environment variables: the ports, the database, and the domain used in web
and clone URLs.

## Variables and switches

| Variable | Default | Set in | Effect |
|---|---|---|---|
| `gitea_enabled` | `false` | `host_vars` | Runs this phase |
| `gitea_image` | pinned tag | `group_vars` | Gitea image and version |
| `gitea_http_port` | `3000` | `group_vars` | Web UI and HTTP Git |
| `gitea_ssh_port` | `222` | `group_vars` | Git over SSH |
| `gitea_domain` | the host's `ansible_host` | `group_vars` | Host name in web and clone URLs |
| `gitea_dir` | `/srv/docker/gitea` | `group_vars` | Compose project directory |
| `gitea_data_dir` | `<gitea_dir>/data` | `group_vars` | Repositories, database and config, mounted at `/data` |

The firewall rules for 3000 and 222 are in `firewall_rules`; see
[Firewall](firewall.md).

## Decisions and why

- **Host networking.** Docker-published ports would bypass UFW; with host
  networking the firewall rules apply to Gitea like any other service.
- **Git SSH on 222.** Port 22 stays with the host's OpenSSH, so
  administration and Git access are separate.
- **Runs as the admin account.** Repository files on the host are owned by
  you, not root, which keeps backups and manual inspection simple.
- **SQLite.** One user and a few repositories do not need a database
  server; the database is a file in the data directory, covered by the VM
  backup.
- **Pinned image tag.** Upgrades are deliberate: change `gitea_image`,
  preview, run.

## Manual steps

- **First-run setup** in the browser at `http://<SERVER_IP>:3000`: keep
  SQLite and the prefilled server settings, and create the administrator
  account in the wizard. Until this is done, anyone who can reach the page
  can complete it. See the [deployment guide](../deployment-guide.md).
- **Add your SSH key** in Gitea's user settings to use Git over SSH.

## Verify

- `http://<SERVER_IP>:3000` shows Gitea, not the installation page.
- `git clone ssh://git@<SERVER_IP>:222/<user>/<repo>.git` works with your
  key, and so does a clone over HTTP.

## Open questions

- **URLs use the LAN address.** Clone URLs shown in the UI point at the LAN
  IP, which tailnet clients away from home cannot reach. The planned fix is
  Pi-hole records (`git.home.arpa` for the LAN address,
  `git-tail.home.arpa` for the tailnet address) and `gitea_domain` set to a
  name.
- **HTTP only.** Traffic on the LAN is not encrypted; on the tailnet it is,
  through WireGuard.
- **No Gitea-level backup.** Repositories are protected by the VM backup
  only; `gitea dump` is not scheduled.
