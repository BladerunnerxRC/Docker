# Portainer Agent — Session Handoff

> State as of 2026-12-11. Read this first, then continue from "Next steps".
> Reference material (compose rules, setup, permissions, script behaviour, troubleshooting)
> lives in [`readme.md`](readme.md); this file records only state, decisions and open items.
> Host IPs, server URLs and per-host `.env` values live in the gitignored
> `HANDOFF.local.md` next to this file (local only — not in the public repo).

## Working style
- Professional, clear, concise. When asked for clarification, answer at an 11th-grade reading level.
- Direct and technical; no sugar-coating. Check work before delivering.
- Scripts: ask for diagnostics/logs before proposing fixes; iterate run → logs → fix.
- Suggest continued improvements to code.
- Changes to `main` go through a PR (branch protection). Branch names: `dev-…` / `fix-…` (see `CLAUDE.md`).
- Claude has no SSH access to the hosts: the user runs commands and pastes output. The admin
  workstation can reach both Portainer servers and the agents' `/ping` over the LAN.

## Goal
Every Docker host runs a Portainer agent whose version matches the Portainer server that manages
it, deployed from one compose template in this repo, updated on purpose (never `latest`, never
Watchtower), and verifiable from outside.

## How it works now
- **Template:** [`docker-compose.yml`](docker-compose.yml) on `main`. The sync script replaces its
  image tag with the server's version; the template's tag (`2.45.4`) is only the `--force` fallback.
- **Deploy/update:** [`sync-portainer-agent.sh`](sync-portainer-agent.sh), run on each host from
  `~/portainer-agent/`. It downloads the template from `main`, keeps the host's
  `<lan-ip>:9001:9001` binding, sets the tag to `PORTAINER_SERVER`'s `/api/status` version
  (must be `X.Y.Z`), then pulls, recreates, checks `/ping`, and rolls back on failure.
- **Per-host config:** `~/portainer-agent/.env` with `PORTAINER_SERVER` (required) and
  `AGENT_SECRET` (optional). Owner = the user, `.env` mode `600`.
- **Old layout:** hosts used `~/docker-compose-scripts/portainer_agent/` with
  `update-portainer-agent.sh`, `portainer_agent_check.sh` and `diagnose_portainer.sh`. Those
  scripts were removed in `2032228` (recoverable from `1974d11`). The sync script moves a host
  from the old directory on its first run; it never deletes the old directory.

## Environment
Two **independent** Portainer Business Edition servers, both on **2.45.5** (checked 2026-12-11), upgraded
through the UI. Each host's agent follows its own server, so they don't have to move together.

| Server host | How it's reached | Manages |
|---|---|---|
| optiplex-two | Publishes **9000 only** (HTTP). HTTPS runs on 9443 inside the container but is deliberately not published; TLS is provided by Traefik at `https://portainer-2.shome` (`traefik/dynamic/30-services.yml`). Container `portainer-2--ee`. | optiplex-two (local socket), smiddleware (agent) |
| optiplex-docker | Publishes 9443 (HTTPS), 9000 (HTTP), 8000 (Edge tunnel, unused). Traefik: `https://portainer.shome`. | optiplex-three (agent); others not yet inventoried |

A host's `PORTAINER_SERVER` must point at the server that lists it as an endpoint. URLs are in
`HANDOFF.local.md`.

## Host status

| Host | Directory | Agent | State / blocker |
|---|---|---|---|
| optiplex-three | `~/portainer-agent` | Answers `/ping`; version not checked (2026-12-11). Its server runs 2.45.5 | Went offline 2026-12-11 after being recreated from Portainer, then restored (see Gotchas). Confirm it runs 2.45.5. Port binding may still be bare `9001:9001`. `.env` may still have the unused `AGENT_VERSION=` line (harmless). |
| smiddleware | `~/portainer-agent` | Answers `/ping`; version not checked (2026-12-11). Its server runs 2.45.5 | LAN-IP binding (2026-11-22). Confirm it runs 2.45.5. `PORTAINER_SERVER` (HTTP URL) works. Check whether the old directory is still there. |
| optiplex-two | n/a | — | Server host; its own endpoint uses the local socket, no agent needed for its own server. |
| optiplex-docker | n/a | — | Server host. Unknown whether it runs an agent for the other server. |

## Decisions made
- **Pin the tag; never `latest`.** Agent/server version mismatch breaks the handshake and the
  endpoint goes offline. `latest` also leaves no older image to roll back to.
  The template was briefly set to `latest` on 2026-12-11 (PR #42) and reverted the same day.
- **The agent follows its server** (2026-11-22). Servers are upgraded in the UI, so a repo tag
  kept going stale. The script now takes the version from the server's `/api/status`; the
  template's tag is only the `--force` fallback. Hosts of different servers can differ.
- **The script updates itself** from `REF` on every run (2026-11-22), so fixes reach the hosts.
  Testing a branch: pass `REF=<branch>`, or the script replaces itself with `main`'s copy.
  Accepted risk (PR #41 review): the script trusts `main` exactly as the compose template does;
  branch protection is the control. A new copy must answer `--probe`; the old one is kept as `.prev`.
- **GitHub is the source of truth for the rest of the compose file.** Editing it on a host is
  pointless — the next sync overwrites it.
- **Bind the agent to the host's LAN IP**, not `0.0.0.0`. The template keeps a bare `9001:9001`
  because the IP differs per host; the script preserves each host's binding.
- **No `/:/host` mount** (2026-11-22): the host file browser isn't used, and the mount would give
  the agent the whole host filesystem.
- **No healthcheck** (scratch image, no shell) and **no Watchtower labels**. Monitor
  `https://<host>:9001/ping` externally (HTTP 204, skip cert validation).
- **Directory moved** to `~/portainer-agent`. Compose names the project after the directory, so
  moved hosts get project `portainer-agent`; the first sync after the move removes the container
  from the old `portainer_agent` project and recreates it.
- **Port 9443 on optiplex-two stays unpublished.** HTTPS goes through Traefik; the sync script only
  reads `/api/status`, so the HTTP URL is fine for it.
- **Compose filename is `.yml`** (template renamed from `.yaml` to match the script and hosts).

## Next steps
1. **On optiplex-three and smiddleware:** run `./sync-portainer-agent.sh --dry-run`, then
   `./sync-portainer-agent.sh` if the agent isn't on its server's version (2.45.5 for both as of
   2026-12-11). If the host still has the script from before PR #41, download it from `main`
   first. Confirm green in Portainer. On smiddleware, `rm -rf ~/docker-compose-scripts/portainer_agent` if it's still there.
2. **optiplex-three:** optionally change its port line to `"<lan-ip>:9001:9001"` before that sync
   (the sync keeps it), and delete the unused `AGENT_VERSION=` line from `.env`.
3. **Template:** log rotation added and `- /:/host` dropped (2026-11-22). Re-add the mount only if
   someone needs Portainer's host file browser.
4. **Inventory the rest:** check every other Docker host for an agent and for the old
   `~/docker-compose-scripts/portainer_agent` directory; record which server manages it.
5. **Nightly cron** on optiplex-three and smiddleware, if not already installed:
   `./sync-portainer-agent.sh --install-cron` (runs with `--log`, capped at 512 KB + one old copy).

## Improvements offered, not done
- optiplex-two: firewall port 9000 so only the Traefik host (and sync hosts, if they use the
  direct URL) can reach it — today anyone on the LAN can bypass Traefik and log in over HTTP.
- optiplex-two gets its address from DHCP; a reservation would protect Checkmk's agent
  registration and allowlists that are tied to it.

## Gotchas
- Don't recreate, stop or redeploy the agent from Portainer: it cuts Portainer's own connection
  and leaves the agent down. This is the likely cause of the 2026-12-11 outage on optiplex-three
  (`Stop container error: ... EOF`). Recover over SSH with `docker start portainer_agent`.
- `raw.githubusercontent.com` caches for a few minutes after a push; use `REF=<commit-sha>`.
- Don't run the script with `sudo`: on Ubuntu `HOME` becomes `/root` and it does a first install
  in `/root/portainer-agent`. If you must, pass `COMPOSE_DIR=/home/<user>/portainer-agent`.
- `REF`, `REPO`, `SRC_PATH`, `COMPOSE_DIR` don't work from `.env` (read before `.env` loads); pass
  them on the command line.
- The script uses `grep -P`. Fine on Ubuntu; Git Bash on Windows needs `LC_ALL=C.UTF-8` for
  local testing with stubbed `docker`/`curl`.
- A 0-byte `sync-portainer-agent.sh` runs silently and does nothing — check `ls -l` if there's no
  output.
