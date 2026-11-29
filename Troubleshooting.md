# Troubleshooting

> `[PRTS]` Running diagnostics. Start with `/status`: it shows which AI answers and whether it can be reached.

### `/prts` stays on "thinking", or says "narrative core unavailable"
The chosen AI isn't answering. Check `/status`. For `claude-code`, Claude Code must run **in the repo root** with `PRTS_LAUNCHER=1` and `--dangerously-load-development-channels server:discord`, and you must confirm its "Loading development channels" prompt each start (on Linux: `tmux attach -t prts-narrator`). For API backends, check `PRTS_BASE_URL` (ends in `/v1`) and the key.

### The `discord` MCP server never loads
Claude Code starts servers from `.mcp.json` only after you approve them. Approve it when asked, or put `{"enabledMcpjsonServers": ["discord"]}` in `.claude/settings.local.json`.

### Slash commands are missing
Discord can take a while after the first registration. Restart the Discord client.

### "Insufficient permissions."
The user's clearance is too low for that function. `/clearance view` shows theirs; `/clearance grant` raises it, or pair them in `access.json` for level 3. See [[Security Clearance]].

### "Identity verification failed"
The user is on the block list (`/clearance unblock`), or `dmPolicy` is `disabled` in `access.json`.

### "Request limit reached."
A cooldown for levels below 4. See [[Security Clearance#cooldowns]].

### Plain messages in a server channel are ignored
The channel needs a `groups` entry in `access.json` (and an @mention, unless `requireMention` is false), or must be a roleplay channel.

### Claude Code bills an API key instead of your subscription
`ANTHROPIC_API_KEY` is set in its environment. Keep that key only in a `.env` file the bot reads, not in your shell profile.

### Bot exits with code 3
Another copy already holds the bridge port. Stop it first; only one PRTS should run.

### `/tier`, `/farm` or `/base` are empty
The community sheet copies are created about 20 seconds after start. Check the log for Google errors.

### A module doesn't load
The log says why (`prts modules: ...`). The folder must contain `modules/<name>/index.ts` and the name must be in `PRTS_MODULES`.

### The local model ignores images or crashes on one
It needs its vision projector (mmproj). On a small GPU, lower the context (for example `-c 24576`) and add `--image-max-tokens 1024`. `PRTS_VISION=off` stops sending images.

### The local model spends its whole reply "thinking"
Add `PRTS_EXTRA_BODY={"chat_template_kwargs":{"enable_thinking":false}}` (or the `RP_` version).

### PRTS Control shows the backup in red or yellow
Red: the last backup failed; press **Logs** in the Backups row (or `journalctl --user -u prts-backup.service`). Yellow: the timer is off or the newest backup is older than 36 hours; tick **Nightly**. See [[Backups]].

### Where are the logs?
Linux: `journalctl --user -u prts-bot -f` and `logs/narrator.log`, or the **Logs** button in PRTS Control. Windows: `logs\bot.log`.

Still stuck? [Open an issue](https://github.com/Miuawa/prts-discord-bot/issues) with the log lines (remove tokens and IDs first).
