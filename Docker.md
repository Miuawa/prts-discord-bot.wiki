# Docker

> `[PRTS]` Containment protocol available. Optional.

The usual way to run PRTS on Linux is the systemd service from [[Installation]]. Docker is an **optional** alternative for people who prefer containers or run PRTS on a server. It runs **only the Discord bot**:

- The **Claude Code narrator** stays on the host (it needs your Claude login). It connects to the bot's bridge on `127.0.0.1:47823`, which the container publishes on the host's loopback only.
- A **local model** (llama.cpp, llama-swap, Ollama) stays on the host, where the GPU is. The container reaches it at `http://host.docker.internal:<port>/v1`.
- **[[Backups]]** run on the host and read the same mounted folders.

## Start

Needs Docker with Compose v2. Stop the systemd bot first: only one PRTS bot can run.

```bash
systemctl --user disable --now prts-bot.service
docker compose up -d --build
docker compose logs -f
```

Back to systemd: `docker compose down`, then `systemctl --user enable --now prts-bot.service`. After a `git pull`, run `docker compose up -d --build` again.

## What is mounted

Nothing private is in the image: `.dockerignore` lets only `package.json`, `bun.lock`, `tsconfig.json`, `src/` and `modules/` into the build. Everything else is mounted when the container starts.

| Host | In the container | Access |
|---|---|---|
| `.env` | `/app/.env` | read-only |
| `~/.claude/channels/discord/` (token, `access.json`, `bridge.key`) | `/state` | read-write |
| `cache/`, `data/` | `/app/cache`, `/app/data` | read-write |
| `music/` | `/app/music` | read-only |

For the roleplay kit or other paths, copy `docker/compose.override.example.yaml` to `compose.override.yaml` (git ignores it) and edit it.

| Variable (for compose) | Default | What it does |
|---|---|---|
| `PRTS_UID`, `PRTS_GID` | `1000` | Your `id -u` / `id -g`, so files the bot writes stay yours. |
| `PRTS_DISCORD_STATE_DIR` | `~/.claude/channels/discord` | The state folder to mount. |
| `PRTS_DOCKER_MUSIC_DIR` | `./music` | Music folder to mount. |
| `PRTS_BRIDGE_PORT` | `47823` | Bridge port on the host's 127.0.0.1. |
| `PRTS_DOCKER_STORY_REFRESH_CMD` | empty (off) | Story index refresh command that works inside the container. |

**Local model:** set `PRTS_BASE_URL` (or `RP_BASE_URL`) to `http://host.docker.internal:8081/v1`, and make the server listen on the Docker bridge address (`172.17.0.1`); one bound only to `127.0.0.1` can't be reached from a container.

## Security

- **Not root.** The bot runs as your user id; the code in the image belongs to root and is read-only to it.
- **Read-only filesystem.** Only `/tmp` (512 MB, in memory) and the mounts above are writable; `.env` and `music/` are read-only.
- **No capabilities, no privilege escalation**, a process limit (256) and a memory limit (2 GB).
- **No secrets in the image.** The token, `access.json` and `bridge.key` only exist in the mounted state folder.
- **Bridge on `127.0.0.1` only**, on the container's own network, and it needs the random key from `bridge.key` (compared in constant time). Other machines and other containers can't reach it.
- **Pinned versions**: Bun and yt-dlp are pinned in the `Dockerfile`, and `bun install --frozen-lockfile` installs exactly `bun.lock`. Rebuild now and then for Debian security updates.
- **Logs are capped** at 3 × 10 MB.

What Docker doesn't protect against: membership in the `docker` group is the same as root on the host (add only trusted accounts, or use rootless Docker); anyone who can read the state folder can use the token; and the narrator on the host still runs with your permissions, so keep Claude Code's permission prompts on.

## Troubleshooting

- **"port is already allocated" or exit code 3:** another PRTS bot (usually the systemd one) holds the bridge port. Stop it.
- **Permission denied on `cache/`, `data/` or the state folder:** set `PRTS_UID` / `PRTS_GID` to your own ids.
- **The narrator can't connect:** `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:47823/` should print `403` (up, key needed), and `docker compose ps` should say `healthy`.

Full details: [docs/docker.md](https://github.com/Miuawa/prts-discord-bot/blob/main/docs/docker.md).
