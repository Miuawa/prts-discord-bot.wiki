# Modules

> `[PRTS]` Optional subsystems detected. None are active until you enable them.

Bot modules are folders in `modules/<name>/`, enabled with `PRTS_MODULES=<name>` (comma-separated) in `.env`, followed by a bot restart. Without `PRTS_MODULES`, none load. Desktop tools like PRTS Control are installed separately.

To write your own, see [docs/modules.md](https://github.com/Miuawa/prts-discord-bot/blob/main/docs/modules.md).

## Roleplay

> **Note:** the roleplay system is going to be redesigned. Commands and settings here may change in a future version.

An AI narrator for roleplay channels. Players write in a roleplay channel (or use `/rp act`), and the narrator answers with the next scene.

**Enable it**

```ini
PRTS_MODULES=roleplay
RP_OWNER_IDS=<your Discord user id>    # who may manage roleplay channels (clearance 5)
```

Then copy the narrator kit template and edit it with your own rules and characters:

```bash
cp -r modules/roleplay/kit roleplay-kit     # git ignores roleplay-kit/
```

In Discord, run `/rp setchannel` in the channel you want.

**Commands**

| Command | What it does |
|---|---|
| `/rp act text:` | Your character says or does something (AI) |
| `/rp ooc text:` | Talk to the narrator out of character (AI) |
| `/rp join character:` | Join, or switch character (AI) |
| `/rp recap [focus:]` | A recap of the story so far (AI) |
| `/rp players` | Who plays whom |
| `/rp afk away:` | The narrator plays your character while you're away |
| `/rp reminders minutes:` | Owner: turn reminders for recent players (0 = off) |
| `/rp pause` / `/rp resume` | Stop or restart narration in this channel |
| `/rp setchannel` / `/rp removechannel` / `/rp channels` | Owner: manage roleplay channels |

**AI settings.** `RP_BACKEND`, `RP_MODEL`, `RP_BASE_URL`, `RP_API_KEY`, `RP_ANTHROPIC_API_KEY`, `RP_EFFORT` and the other `RP_*` settings work like their `PRTS_*` versions and fall back to them, so roleplay can share the `/prts` AI or use a different one. Full list: [modules/roleplay/README.md](https://github.com/Miuawa/prts-discord-bot/blob/main/modules/roleplay/README.md).

**Backups.** The kit is the only copy of your story. `modules/roleplay/linux/backup.sh` archives it; `prts-rp-backup.timer` runs it daily on Linux.

## PRTS Control

A desktop tray icon and window, for **Linux and Windows**, to start, stop and autostart the services (the bot, the Claude Code narrator, the local model) without a terminal, with live logs. It is not part of the bot and needs no `PRTS_MODULES` entry.

```bash
# needs Python 3 with PyQt6 (e.g. python-pyqt6 / python3-pyqt6)
modules/control/linux/install.sh                 # app-menu entry + start at login
modules/control/linux/install.sh --no-autostart  # app-menu entry only
```

A **Backups** row shows the last nightly backup and the next one, with Back up now, a Nightly checkbox, Logs and the backup folder (see [[Backups]]).

A **Clean-up** row picks how long the bot keeps attachments people send (1 hour / 1 day / 1 week / Keep all) and saved narrator chats (30 / 90 days / 1 year / Keep all), with **Custom...** for any value (see [[Configuration#clean-up]]).

A **Terminal registry** row shows which device PRTS is running on and has **Take over** (see [[Configuration#one-copy-at-a-time]]).

**Windows**: the same app (`modules/control/prts_control.py`), driving the `windows\` scripts instead of systemd: the local model (`start-llama.ps1`), the bot and the narrator, Start on login through the Startup folder, logs from `logs\*.log`, nightly backups as the scheduled task "PRTS bot backup".

```powershell
powershell -ExecutionPolicy Bypass -File modules\control\windows\install.ps1               # Start menu + start at login
powershell -ExecutionPolicy Bypass -File modules\control\windows\install.ps1 -NoAutostart  # Start menu only
```

Tray colours: green = all running, yellow = some, red = all off. Pick the services in `~/.config/prts-control/services.json` (copy it from `modules/control/linux/services.json`). No logo ships with the repo. Details: [modules/control/README.md](https://github.com/Miuawa/prts-discord-bot/blob/main/modules/control/README.md).

## Local model backend

Not a module folder but a backend choice: point `/prts` (or roleplay) at a model on your own machine with any OpenAI-compatible server.

| Server | `PRTS_BASE_URL` | Notes |
|---|---|---|
| llama.cpp `llama-server` | `http://127.0.0.1:8081/v1` | The included `llama-server.service` unit uses `LLAMA_MODEL` |
| Ollama | `http://127.0.0.1:11434/v1` | Raise the context (`OLLAMA_CONTEXT_LENGTH=16384`) |
| LM Studio | `http://127.0.0.1:1234/v1` | Start the server in the Developer tab |

```ini
PRTS_BACKEND=openai-compatible
PRTS_BASE_URL=http://127.0.0.1:8081/v1
PRTS_MODEL=<model id>
# Qwen3-style models think by default and can spend the whole budget on it:
PRTS_EXTRA_BODY={"chat_template_kwargs":{"enable_thinking":false}}
```

On Linux: set `LLAMA_MODEL=<user>/<model>-GGUF:<quant>` in `.env`, run `linux/install.sh`, then `systemctl --user enable --now llama-server.service`.

**Several models on one GPU**: [docs/llama-swap.example.yaml](https://github.com/Miuawa/prts-discord-bot/blob/main/docs/llama-swap.example.yaml) shows a llama-swap setup that loads a model on demand and unloads it when idle.

**Images**: the model needs its vision projector (mmproj). Add `--image-max-tokens 1024` so photos stay small; `PRTS_VISION=off` stops sending them.

**Mixing**: `PRTS_BACKEND=auto` uses the Claude Code narrator while it is connected and your local model otherwise.
