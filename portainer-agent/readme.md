# Portainer Agent

The Portainer agent runs on each Docker host so the Portainer server can manage it. It listens
on port 9001 with TLS and a self-signed certificate.

This folder has two files:

| File                      | Purpose                                                        |
|---------------------------|----------------------------------------------------------------|
| `docker-compose.yml`      | The compose template. The sync script sets its image tag to the server's version. |
| `sync-portainer-agent.sh` | Downloads that template from GitHub and redeploys the agent on a host. |

The list of hosts and their IPs is in `HANDOFF.local.md`. That file is gitignored and exists only
on your own machine, because this repo is public.

## Rules for the compose file

- **The agent runs the Portainer server's version**, pinned as `X.Y.Z` and never `latest`.
  If the agent and server versions differ, the handshake fails and the endpoint goes offline
  in Portainer. The sync script reads the server's version and writes it into the host's
  compose file. The tag in the template is only a fallback for `--force` when the server
  can't be reached, so it doesn't need updating after every server upgrade.
- **Bind the port to the host's LAN IP** on each host (`"<lan-ip>:9001:9001"`). The agent can
  control Docker on the whole host, so it should not listen on every interface. The template
  uses a bare `9001:9001` because the IP is different on every host. The sync script keeps
  each host's own binding.
- **Leave out the healthcheck.** `portainer/agent` is a scratch image with no shell, `wget` or
  `curl`, so any probe fails and the container reports unhealthy forever. Monitor
  `https://<host>:9001/ping` from outside instead. It returns HTTP 204, and the check has to
  skip certificate validation.
- **Leave out Watchtower labels.** If Watchtower updates the agent ahead of the server, the
  endpoint goes offline. Update it on purpose with the sync script.
- **Log rotation** is set in the template (`json-file`, 3 × 10 MB) so the agent's logs can't
  fill the disk.
- **No `/:/host` mount.** It would give the agent the whole host filesystem, and Portainer only
  uses it for the host file browser (Host → Setup → "Enable host management features"), which
  isn't used here. Containers, stacks, volumes and logs don't need it.
- **`AGENT_SECRET` is optional.** If you set it in the host's `.env`, the Portainer server
  needs the same secret, or it can't connect.

## Setting up a host

Each host keeps its files in `~/portainer-agent/`. Hosts set up before this used
`~/docker-compose-scripts/portainer_agent/`. To move one of those, see
[Moving a host from the old directory](#moving-a-host-from-the-old-directory).

```bash
mkdir -p ~/portainer-agent
cd ~/portainer-agent
curl -fsSLO https://raw.githubusercontent.com/BladerunnerxRC/Docker/main/portainer-agent/sync-portainer-agent.sh
chmod 755 sync-portainer-agent.sh
```

Create a `.env` file in the same directory. The script asks this server which agent version
to deploy, so point it at the server that manages this host. `.env` files are gitignored, and Docker Compose ignores variables it doesn't use.

```bash
PORTAINER_SERVER=https://<server-ip>:9443
# AGENT_SECRET=<shared-secret>   # only if the server uses one
```

Then run the script. If there's no compose file yet, it does a first install:

```bash
./sync-portainer-agent.sh
```

After a first install, change the port line in `docker-compose.yml` to
`"<lan-ip>:9001:9001"` and run the script again with `--force` to apply it. Later syncs keep
that binding.

## Owner and permissions

Everything in `~/portainer-agent/` belongs to your own user, not root. Run the script as that
user, without `sudo`.

| Path                      | Owner         | Mode  | Why                                                    |
|---------------------------|---------------|-------|--------------------------------------------------------|
| `~/portainer-agent/`      | `$USER:$USER` | `755` | The script writes the compose file and backups here.   |
| `sync-portainer-agent.sh` | `$USER:$USER` | `755` | Executable. It has no secrets in it.                   |
| `docker-compose.yml`      | `$USER:$USER` | `644` | The script rewrites it on every sync.                  |
| `.env`                    | `$USER:$USER` | `600` | It can hold `AGENT_SECRET`, so only you can read it.   |

To set these, or to fix files that ended up owned by root:

```bash
cd ~/portainer-agent
sudo chown -R "$USER:$USER" .
chmod 755 . sync-portainer-agent.sh
chmod 644 docker-compose.yml
chmod 600 .env
```

The backups (`docker-compose.yml.bak.*`) get your umask, which is usually `644`.

**Docker access:** the script runs `docker` without `sudo`, so your user must be in the
`docker` group. Check with `id -nG | grep -w docker`. If it isn't, add it, then log out and back
in:

```bash
sudo usermod -aG docker "$USER"
```

Anyone in the `docker` group effectively has root on the host, so add only accounts that
already have admin rights.

**Why not `sudo`:** on Ubuntu, `sudo` sets `HOME` to `/root`. The script would then look in
`/root/portainer-agent`, find no compose file, and do a first install there with a bare
`9001:9001` binding. Any files it created would also be owned by root. If you have to use
`sudo`, pass the directory explicitly:
`sudo COMPOSE_DIR=/home/<user>/portainer-agent ./sync-portainer-agent.sh`.

## Moving a host from the old directory

The script handles the move. If `~/portainer-agent` has no compose file and
`~/docker-compose-scripts/portainer_agent/docker-compose.yml` exists, it copies that compose
file and its `.env` across before syncing, so the host keeps its LAN-IP binding. Set up the
new directory as for a new host, then run the script:

```bash
mkdir -p ~/portainer-agent
cd ~/portainer-agent
curl -fsSLO https://raw.githubusercontent.com/BladerunnerxRC/Docker/main/portainer-agent/sync-portainer-agent.sh
chmod 755 sync-portainer-agent.sh

./sync-portainer-agent.sh --dry-run   # reads the old directory, copies nothing
./sync-portainer-agent.sh
```

Docker Compose names a project after its directory, so the project changes from
`portainer_agent` to `portainer-agent`. The move always recreates the container, even if the
version hasn't changed, so that it joins the new project. The script reports that the existing
container belongs to project `portainer_agent` and removes it before recreating. That's
expected for this move.

The script doesn't delete the old directory. When the endpoint is green in Portainer, delete
it yourself. If you leave it, a `docker compose up` run from there later will collide with the
new container:

```bash
rm -rf ~/docker-compose-scripts/portainer_agent
```

## Updating to a new version

**Never recreate, stop or redeploy the agent from Portainer.** Portainer reaches the host through
the agent, so stopping it cuts Portainer's own connection before the new container starts. The
agent stays down, and Portainer can't bring it back. Run the sync script over SSH instead.

1. Upgrade the Portainer server in its UI.
2. On each host that server manages, preview the change, then apply it:

   ```bash
   cd ~/portainer-agent
   ./sync-portainer-agent.sh --dry-run
   ./sync-portainer-agent.sh
   ```

3. Confirm the endpoint is green in the Portainer UI.

No change to this repo is needed. Each host follows its own server, so hosts of different
servers can run different versions.

To update automatically, let the script add a nightly job to your user's crontab (run it as
yourself, not root):

```bash
./sync-portainer-agent.sh --install-cron
crontab -l     # confirm
```

It adds one line ending in `# portainer-agent-sync` (4:17 every night; change it with
`CRON_SCHEDULE`). Running it again replaces only that line, and your other cron jobs are kept.
If your crontab can't be read, it stops and changes nothing.

The job uses `--log`, which appends the output to `~/portainer-agent/sync.log`. Once that file
passes 512 KB it becomes `sync.log.1` and a new one starts, so at most two files are kept.
Change the limit with `LOG_MAX_KB`. When the agent already matches the server, a run only
checks `/ping`. Look for `[!]` lines in the log.

## sync-portainer-agent.sh

The script runs these steps:

1. Takes a lock (`.sync.lock`), so a cron run and a manual run can't overlap. A second run
   stops with "Another sync is running".
2. Replaces itself with `sync-portainer-agent.sh` from GitHub if that copy differs, then
   reruns. The new copy must parse and answer `--probe`. If it doesn't, or the download fails,
   the running copy is used. The copy it replaces is kept as `sync-portainer-agent.sh.prev`.
   `--dry-run` only reports that a newer script exists.
3. Downloads `portainer-agent/docker-compose.yml` from GitHub and validates it with
   `docker compose config`.
4. Keeps the host's `<lan-ip>:9001:9001` binding from the current compose file.
5. Reads the Portainer server's version from `/api/status` and sets the image tag to it. Only
   a complete HTTP 200 response counts. Stops if there's no version or it isn't `X.Y.Z`, and
   checks with `docker compose config --images` that the file really runs that image.
6. Shows a diff, backs up the current file to `docker-compose.yml.bak.<timestamp>.<random>`,
   pulls the image and recreates the container.
7. Checks that the agent answers on `/ping` within 30 seconds.
8. Prunes dangling images and keeps the 5 newest compose backups, but only after the check
   passes.

If the pull fails, the script restores the compose file and leaves the container untouched. If
`docker compose up` fails or `/ping` doesn't answer, it restores the backup and recreates the
container from it. The previous image is still there, because nothing is pruned on failure.

If the compose file hasn't changed and the agent already runs the server's version, the script
changes nothing. It still checks `/ping`, and exits with an error if the agent isn't answering,
so a cron run catches an agent that has stopped working.

| Option      | Effect                                                              |
|-------------|---------------------------------------------------------------------|
| `--dry-run` | Shows the diff and target version. Changes nothing.                 |
| `--force`   | If the server can't be reached, deploys the template's tag instead of stopping. Recreates even if nothing changed. |
| `--no-self-update` | Runs this copy of the script without checking GitHub for a newer one. |
| `--log`     | Appends all output to `sync.log`, rotating it past `LOG_MAX_KB` (512). For cron. |
| `--install-cron` | Adds or replaces the nightly job in your crontab and keeps other jobs. |

These environment variables override the defaults:

| Variable           | Default                                       |
|--------------------|-----------------------------------------------|
| `COMPOSE_DIR`      | `~/portainer-agent`                           |
| `LEGACY_DIR`       | `~/docker-compose-scripts/portainer_agent` (the old directory to move from) |
| `REPO`             | `BladerunnerxRC/Docker`                       |
| `REF`              | `main` (a branch, tag or commit SHA)          |
| `SRC_PATH`         | `portainer-agent/docker-compose.yml`          |
| `SCRIPT_SRC_PATH`  | `portainer-agent/sync-portainer-agent.sh`     |
| `LOG_FILE`         | `sync.log` in `COMPOSE_DIR`                   |
| `LOG_MAX_KB`       | `512`                                         |
| `CRON_SCHEDULE`    | `17 4 * * *` (used by `--install-cron`)       |
| `AGENT_HOST`       | the IP from the port binding, or `127.0.0.1`  |
| `PORTAINER_SERVER` | read from `.env` in `COMPOSE_DIR`             |

**Containers from other projects:** Docker Compose won't take over a container from another
compose project that has the same name. In that case `up` fails with
`Conflict. The container name "/portainer_agent" is already in use`. The other container might
have been started with `docker run`, from a different directory, or as a Portainer stack. Before
recreating, the script removes any `portainer_agent` container that isn't part of its own
compose project, and prints the project and directory the container came from. Retire that
project afterwards, or a later `up` from there will cause the same conflict.

## Troubleshooting an offline endpoint

### The agent was recreated or stopped from Portainer

Portainer shows `Failed recreating container: Stop container error: ... EOF`, then
`Unable to retrieve stacks` and `connect: connection refused` on port 9001. SSH into the host and
start the agent:

```bash
docker start portainer_agent
```

If the container doesn't exist or doesn't stay up, recreate it:

```bash
cd ~/portainer-agent
./sync-portainer-agent.sh --force
```

### Other causes

The image has no shell, so `docker exec` doesn't work. Check from the host instead:

```bash
# Is it running, and which compose project owns it?
docker ps -a --filter name=portainer_agent \
  --format '{{.Status}}  {{.Image}}  {{.Label "com.docker.compose.project.working_dir"}}'

# More than one agent container means a duplicate from another project.
docker ps -a --format '{{.Names}}  {{.Image}}' | grep portainer/agent

# Does it answer? Expect 204.
curl -sk -o /dev/null -w '%{http_code}\n' https://<lan-ip>:9001/ping

# Does its version match the server?
./sync-portainer-agent.sh --dry-run

docker logs --tail 20 portainer_agent
```

The usual causes are a version mismatch with the server, a duplicate container from another
project, or the port bound to the wrong IP.

`.gitattributes` keeps `*.sh` files in LF line endings, because CRLF line endings break them on
Linux.
