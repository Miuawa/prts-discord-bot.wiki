# Modules

> `[PRTS]` Optional subsystems detected. None are active until you enable them.

Bot modules are folders in `modules/<name>/`, enabled with `PRTS_MODULES=<name>` (comma-separated) in `.env`, followed by a bot restart. Without `PRTS_MODULES`, none load. Desktop tools like PRTS Control are installed separately.

To write your own, see [docs/modules.md](https://github.com/Miuawa/prts-discord-bot/blob/main/docs/modules.md).

## Roleplay (removed in 0.3.0)

The roleplay module (`/rp`) was removed in 0.3.0 so it can be rebuilt as a separate add-on. The [v0.2.3 release](https://github.com/Miuawa/prts-discord-bot/releases/tag/v0.2.3) still has it; if you still have `roleplay` in `PRTS_MODULES`, remove it (the bot logs a reminder at start-up).

## PRTS Control

A desktop tray icon and window, for **Linux and Windows**, to start, stop and autostart the services (the bot, the Claude Code narrator, the local model) without a terminal, with live logs. It is not part of the bot and needs no `PRTS_MODULES` entry.

```bash
# needs Python 3 with PyQt6 (e.g. python-pyqt6 / python3-pyqt6)
modules/control/linux/install.sh                 # app-menu entry + start at login
modules/control/linux/install.sh --no-autostart  # app-menu entry only
```

A **Model** row stands for everything that can answer `/prts`: **Backends...** switches on the Claude narrator, the local model, a hosted OpenAI-compatible API and the Anthropic API, and sets their order (drag or Up/Down). PRTS answers with the first one that is available and falls back down the list when one fails (see [[Configuration#who-answers-prts]]). Start / Stop and Start on login act on the switched-on backends that run on this computer; the narrator's terminal opens from the row's **Logs** window. The order is saved in `cache/models.json`, which the bot re-reads at its next message; keys stay in `.env`.

**Settings...** holds how PRTS addresses you (Doctor by default, your account name, or a name you type) and the **Look**: the PRTS theme (near-black, PRTS red, the PRTS diamond on each row) or **System**, a plain Windows 11 style app with green / yellow / grey status dots.

A **Backups** row shows the last nightly backup and the next one, with Back up now, a Nightly checkbox, Logs and the backup folder (see [[Backups]]).

A **Clean-up** row picks how long the bot keeps attachments people send (1 hour / 1 day / 1 week / Keep all) and saved narrator chats (30 / 90 days / 1 year / Keep all), with **Custom...** for any value (see [[Configuration#clean-up]]).

A **Terminal registry** row shows which device PRTS is running on and has **Take over** (see [[Configuration#one-copy-at-a-time]]).

**Windows**: the same app (`modules/control/prts_control.py`), driving the `windows\` scripts instead of systemd: the local model (`start-llama.ps1`), the bot and the narrator, Start on login through the Startup folder, logs from `logs\*.log`, nightly backups as the scheduled task "PRTS bot backup".

```powershell
powershell -ExecutionPolicy Bypass -File modules\control\windows\install.ps1               # Start menu + start at login
powershell -ExecutionPolicy Bypass -File modules\control\windows\install.ps1 -NoAutostart  # Start menu only
```

Tray icon: the PRTS logo with a status mark, red (green in the System look) = all running, amber = some running or changing, grey = all off. Pick the services in `~/.config/prts-control/services.json` (copy it from `modules/control/linux/services.json`); `"backend"` puts an entry into the Model row. Details: [modules/control/README.md](https://github.com/Miuawa/prts-discord-bot/blob/main/modules/control/README.md).

## Local model backend

Not a module folder but a backend choice: point `/prts` at a model on your own machine with any OpenAI-compatible server.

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

**Mixing**: `PRTS_BACKENDS=claude-code,local` uses the Claude Code narrator while it answers and your local model otherwise, or when a call fails (`PRTS_BACKEND=auto` does the same). Add `api` (a hosted service) or `anthropic` for more fallbacks.
