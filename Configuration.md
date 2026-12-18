# Configuration

> `[PRTS]` Displaying terminal parameters. Secrets are never shown in this archive.

Settings are read from, in order (the first one that sets a variable wins):

1. the real environment,
2. the repo's `.env` (or the file in `PRTS_ENV_FILE`),
3. `~/.claude/channels/discord/.env`.

Copy [`.env.example`](https://github.com/Miuawa/prts-discord-bot/blob/main/.env.example) to `.env` to start. Keep the token and API keys in the third file, outside the repo. Restart the bot after a change.

## Discord

| Variable | Default | What it does |
|---|---|---|
| `DISCORD_BOT_TOKEN` | required | The bot token. |
| `DISCORD_STATE_DIR` | `~/.claude/channels/discord` | Folder of the token `.env`, `access.json`, `bridge.key` and the attachment inbox. Set it in the real environment. |
| `DISCORD_ACCESS_MODE` | unset | `static`: read `access.json` once and never write it (pairing off); `clearance.json` is read-only too. |

| `PRTS_OWNER_ID` | unset | Another user who may press the Terminal Registry buttons; also [[Security Clearance]] level 8. |

Who may use what is set with [[Security Clearance]] (`/clearance` in Discord, `clearance.json` next to `access.json`).

## One copy at a time

Two copies with the same token would answer every command twice, so PRTS keeps a pinned **Terminal Registry** message in the bot owner's DMs ("PRTS is running on *device*"). A copy started on another device asks there: **Run on B** or **Keep on A** (the owner or `PRTS_OWNER_ID` only; no answer in 10 minutes = B gives up). `takeover-bot.bat`, `linux/takeover.sh`, `--takeover` or PRTS Control's **Take over** switch without asking. A copy that gives up exits with code 4 and is not restarted.

| Variable | Default | What it does |
|---|---|---|
| `PRTS_DUPLICATE` | `ask` | `ask`, `takeover` (switch without asking) or `refuse` (just exit). |
| `PRTS_INSTANCE_NAME` | the computer name | The device name shown in the registry and `/status`. |
| `PRTS_INSTANCE_CHANNEL` | the owner's DMs | A channel ID to keep the registry in. |

## Clean-up

Set in PRTS Control's Clean-up row (`cache/cleanup.json`, read at every run); a value in `.env` wins. 0 turns a rule off. Story logs are never deleted.

| Variable | Default | What it does |
|---|---|---|
| `PRTS_INBOX_AFTER_REPLY_MINUTES` | `10` | Attachments people send are deleted this long after the reply. |
| `PRTS_INBOX_KEEP_MINUTES` | `60` | ...and at the latest after this (0 keeps all). |
| `PRTS_CHAT_LOGS_KEEP_DAYS` | `90` | Saved narrator chats in `logs/chat-logs/` are deleted after this. |
| `PRTS_LOG_MAX_MB` | `5` | A `logs/*.log` over this size is cut to its newest part. |
| `PRTS_CLEANUP_EVERY_MINUTES` | `10` | How often the clean-up runs. |

## Who answers `/prts`

| Variable | Default | What it does |
|---|---|---|
| `PRTS_BACKEND` | `claude-code` | `claude-code`, `anthropic`, `openai-compatible` or `auto`. |
| `PRTS_BACKENDS` | unset | Several in priority order with fallback, e.g. `claude-code,local,api,anthropic`. The first available one answers; when a call fails the next one answers the same message. Wins over `PRTS_BACKEND`; PRTS Control's Model row (`cache/models.json`) wins over both. |
| `PRTS_ROUTE_RETRY` | `5` | Minutes a backend whose call failed is skipped. |
| `PRTS_REMOTE_BASE_URL`, `PRTS_REMOTE_MODEL`, `PRTS_REMOTE_API_KEY` | unset | The `api` backend: a hosted OpenAI-compatible service (OpenRouter, OpenAI, ...). |
| `PRTS_ANTHROPIC_MODEL` | unset | Model for the `anthropic` backend when it is one of several. |
| `PRTS_AUTO_FALLBACK` | `openai-compatible` | The API backend `auto` uses while no narrator is connected. |
| `PRTS_MODEL` | `claude-sonnet-5-5` (anthropic) / `local` | Model id. |
| `PRTS_BASE_URL` | `http://127.0.0.1:8081/v1` | OpenAI-compatible server, up to `/v1`. |
| `PRTS_API_KEY` | unset | Bearer key for an OpenAI-compatible cloud API. |
| `ANTHROPIC_API_KEY` / `PRTS_ANTHROPIC_API_KEY` | unset | Anthropic key. |
| `PRTS_EFFORT` | `medium` | Anthropic effort, `low` to `max`. |
| `PRTS_TEMPERATURE` | `0.7` | OpenAI-compatible temperature (`none` leaves it out). |
| `PRTS_MAX_TOKENS` | 16000 (anthropic) / 1400 | Reply length limit. |
| `PRTS_MAX_TOKENS_FIELD` | `max_tokens` | `max_completion_tokens` for newer OpenAI models. |
| `PRTS_EXTRA_BODY` | `{}` | JSON merged into OpenAI-compatible requests. |
| `PRTS_LABEL` | backend name | Model name in logs and `/status`. |
| `PRTS_VISION` | `auto` | Send image attachments to API models: `auto`, `on`, `off`. |
| `PRTS_REFUSAL_FALLBACK` | `off` | Anthropic: `on` re-runs a declined turn on a fallback model. |
| `PRTS_TIMEOUT` | `300` | Seconds to wait for an API model's reply. |
| `PRTS_MAX_IMAGES` | `4` | Images per message for API models. |
| `PRTS_PERSONA_FILE` | built-in | Text file with your own `/prts` persona (API backends). |
| `PRTS_AI_HISTORY` | `<cache>/ai-history.json` | Per-channel history for API backends. |
| `PRTS_LOG_CHATS` | off | `1` writes AI messages and replies to the bot log. |

### Examples

```ini
# Anthropic API
PRTS_BACKEND=anthropic
PRTS_MODEL=claude-sonnet-5-5
# ANTHROPIC_API_KEY goes in ~/.claude/channels/discord/.env

# A local llama.cpp, Ollama (:11434/v1) or LM Studio (:1234/v1) server
PRTS_BACKEND=openai-compatible
PRTS_BASE_URL=http://127.0.0.1:8081/v1
PRTS_MODEL=<model id>
```

## Claude Code narrator

| Variable | Default | What it does |
|---|---|---|
| `PRTS_NARRATOR_MODEL` | `sonnet` | Model the launchers pass to `claude --model`. |
| `PRTS_LAUNCHER` | unset | `1` lets `src/server.ts` connect to the bot. Set by the launchers only. |
| `PRTS_BRIDGE_PORT` | `47823` | Port of the local bridge (127.0.0.1 only). |
| `PRTS_BRIDGE_HOST` | `127.0.0.1` | Bridge address. Only the [[Docker]] image changes it; leave it unset otherwise. |

## Modules

| Variable | Default | What it does |
|---|---|---|
| `PRTS_MODULES` | empty | Modules to load, comma-separated folder names under `modules/`. |
| `PRTS_MODULES_DIR` | `<repo>/modules` | Where modules are looked up. |

Module settings are on the [[Modules]] page.

## Look and AI extras

| Variable | Default | What it does |
|---|---|---|
| `PRTS_TERMINAL_STYLE` | `off` | `on` makes the terminal look *(work in progress)* the default for people who never chose with `/preferences terminal`. |
| `PRTS_EMOJI` | `on` | `off` stops PRTS from uploading its custom emoji (class icons, stars, LMD, materials) to its own Discord application; cards then show plain text. |
| `PRTS_WEB_SEARCH` | `off` | `on` lets local and other API models search the web and read links in the message (Exa's free hosted search, no key; only the query is sent). Answers end with a small Sources line. |
| `PRTS_NARRATOR_WAIT` | `90` | With `PRTS_BACKEND=auto` *(work in progress)*: seconds of narrator silence (usage limit, stuck) before the fallback model answers. `0` turns it off. |
| `PRTS_NARRATOR_RETRY` | `15` | Minutes the fallback keeps answering before the narrator is tried again. Any narrator reply ends it at once. |

## Backups (Linux)

| Variable | Default | What it does |
|---|---|---|
| `PRTS_BACKUP_DIR` | `~/PRTS-backups/bot` | Where nightly backups go (they hold the token: keep private). |
| `PRTS_BACKUP_KEEP` | `7` | How many to keep. |
| `PRTS_BACKUP_EXTRA` | empty | More files or folders to include, space-separated. |
| `PRTS_BACKUP_GPG_RECIPIENT` | empty | Encrypt each backup to this gpg public key. |

See [[Backups]].

## Local model unit (Linux)

| Variable | Default | What it does |
|---|---|---|
| `LLAMA_MODEL` | required for the unit | `-hf` model, e.g. `user/model-GGUF:Q4_K_M`. |
| `LLAMA_HOST`, `LLAMA_PORT` | `127.0.0.1`, `8081` | Where `llama-server` listens. |
| `LLAMA_ARGS` | `-c 32768 --parallel 1 -ngl 99` | Extra `llama-server` flags. |

## Arknights data

| Variable | Default | What it does |
|---|---|---|
| `PRTS_DATA_DIR` | `<repo>/data` | Community sheet copies and `stories.json`. |
| `PRTS_CACHE_DIR` | `<repo>/cache` | Game data cache, histories, reminders. |
| `PRTS_STORIES_JSON` | `<data>/stories.json` | Optional story index for `/story`. |
| `PRTS_STORY_REFRESH_CMD` | unset | Command that rebuilds the story index once a day. |
| `PRTS_ANNOUNCE_CHANNEL` | unset | A channel ID that always gets automatic posts (besides `/events announce`). |
| `PRTS_NO_SHEET_REFRESH` | unset | `1` stops pulling the community sheets every 6 hours. |
| `PRTS_USER_AGENT` | `PRTS-Discord-bot/1.0 (...)` | User-Agent for wiki, sheet and game data requests. |
| `PRTS_GAMEDATA_URL` | ArknightsAssets mirror | Mirror of the EN game data tables (ends in `/excel/`). |

## Music

| Variable | Default | What it does |
|---|---|---|
| `PRTS_MUSIC_DIR` | `<repo>/music` | Local music library for `/music`. |
| `PRTS_YTDLP`, `PRTS_FFPROBE` | `yt-dlp`, `ffprobe` | Program paths. |
