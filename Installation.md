# Installation

> `[PRTS]` Initializing deployment procedure. Please follow each step in order, Doctor.

## Requirements

- [Bun](https://bun.sh) 1.1 or newer.
- A Discord application with a bot user (step 1).
- One AI for `/prts`, if you want chat (step 4). The other commands work without one.
- For music and attachments: `ffmpeg` / `ffprobe`. For links: `yt-dlp`.
- For the Claude Code narrator on Linux: `tmux`.

## Get the code

```bash
git clone https://github.com/Miuawa/prts-discord-bot.git prts-bot
cd prts-bot
cp .env.example .env
bun install
bun src/bot.ts --dry-run     # checks the setup, no token needed
```

## 1. Create the Discord app

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and choose **New Application**.
2. **Bot**: **Reset Token** and copy it. Under **Privileged Gateway Intents**, turn on **Message Content Intent**.
3. **Installation**: tick **Guild Install** (scopes `bot`, `applications.commands`). For the commands in DMs and other servers, also tick **User Install** (`applications.commands`).
   Bot permissions: View Channels, Send Messages, Send Messages in Threads, Embed Links, Attach Files, Read Message History, Add Reactions, Connect, Speak.
4. Open the install link and add the bot to your server (and "Add to My Apps" for user installs).

## 2. Store the token

Put the token in `~/.claude/channels/discord/.env`, outside the repo, so a Claude Code narrator working in the repo can't read it:

```bash
mkdir -p ~/.claude/channels/discord
echo 'DISCORD_BOT_TOKEN=your-token' > ~/.claude/channels/discord/.env
chmod 600 ~/.claude/channels/discord/.env
```

`DISCORD_BOT_TOKEN` in the repo `.env` or the real environment also works.

## 3. Allow people

Everyone can use the instant commands. The AI and the other functions need a [[Security Clearance]] level; users listed in `allowFrom` of `~/.claude/channels/discord/access.json` get level 3 (the AI), and the bot owner 9. You can manage `access.json` with the `/discord:access` skill of Anthropic's Discord plugin in Claude Code (pairing codes, allow, policy), or write it yourself:

```json
{ "dmPolicy": "allowlist", "allowFrom": ["<your-user-id>"], "groups": {}, "pending": {} }
```

Turn on Discord's Developer Mode to copy user and channel IDs. Add a channel under `groups` if the bot should hear @mentions there.

## 4. Choose the AI for `/prts`

| `PRTS_BACKEND` | Who answers | Cost |
|---|---|---|
| `claude-code` (default) | A Claude Code session on your PC (the "narrator") | Your Claude Pro/Max plan |
| `anthropic` | Claude through the Anthropic API | Per token |
| `openai-compatible` | llama.cpp, Ollama, LM Studio, OpenRouter, OpenAI and others | Free locally, or per token |
| `auto` | Claude Code while it is connected, another model otherwise | |

See [[Configuration]] for the settings of each and [[Modules#local-model-backend]] for a model on your own GPU.

For `claude-code`, start Claude Code **in the repo root**:

```bash
PRTS_LAUNCHER=1 claude --model sonnet --dangerously-load-development-channels server:discord
```

Each start asks you to confirm "Loading development channels": choose **"I am using this for local development"**.

## 5. Start the bot

Quick test: `bun src/bot.ts`. For everyday use:

**Linux** (systemd user services):

```bash
linux/install.sh                                        # add --no-narrator --no-llama for API-only
systemctl --user enable --now prts-bot.service
systemctl --user enable --now prts-backup.timer         # nightly backup, see Backups
systemctl --user enable --now prts-narrator.service     # only for claude-code / auto
systemctl --user enable --now llama-server.service      # only for a local llama.cpp model
```

Prefer containers? See [[Docker]] (optional). Watch the narrator with `tmux attach -t prts-narrator` (detach with `Ctrl-b d`). Logs: `journalctl --user -u prts-bot -f`.

**Windows** (not yet tested on Windows; reports welcome):

- `windows\start-bot.bat` runs the bot in a restart loop. That's all an API-only setup needs.
- `windows\start-narrator.bat` starts the bot in the background, then the Claude Code narrator.
- `windows\stop-bot.bat` and `windows\stop-narrator.bat` stop them.

> `[PRTS]` Deployment complete. Use `/help` in Discord to view available functions.
