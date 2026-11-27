# PRTS terminal · Wiki

> `[PRTS]` Welcome home, Doctor. This archive holds the operating manual for the PRTS Discord bot.

PRTS is an **unofficial, Arknights-themed Discord bot**. Its instant commands (operator cards, tier list, farming, recruitment, music and more) are answered by the bot itself, with no AI needed. `/prts` chat goes to an AI of your choice: a Claude Code session on your PC, the Anthropic API, or any OpenAI-compatible model, including one you run yourself.

This wiki describes **version 0.2.2**.

## Archive index

| Page | What you will find |
|---|---|
| [[Installation]] | Create the Discord app, store the token, allow people, start the bot |
| [[Configuration]] | Every `.env` setting, grouped by purpose |
| [[Commands]] | Every slash command with its options and examples (same as `/help`) |
| [[Modules]] | Optional add-ons: roleplay, PRTS Control, a local model backend |
| [[Backups]] | Nightly backups of settings, saved data and the token, and how to restore them |
| [[Docker]] | Optional: run the bot in a locked-down container |
| [[Troubleshooting]] | Common problems and how to fix them |
| [[FAQ]] | Short answers to common questions |

## At a glance

- **Arknights tools**: `/operator`, `/skin`, `/tier`, `/farm`, `/recruit`, `/base`, `/events`, `/enemy`, `/stage`, `/compare`, `/materials`, `/myrtle`, `/wiki`, `/story`.
- **Utilities**: `/roll`, `/remind`, `/status`, `/help`.
- **Audio**: `/music` and `/music voice` (official operator voice lines).
- **Talk to PRTS**: `/prts` and the "Ask PRTS" message command.
- Runs on **Linux** (systemd user units, or optionally [[Docker]]) and **Windows** (batch and PowerShell launchers), with nightly [[Backups]] on Linux.

> **Unofficial fan project.** Not affiliated with, endorsed by or sponsored by Anthropic, Discord, Hypergryph, Studio Montagne or Yostar. No game assets or story text are included; game data is fetched at runtime from public community sources. See [NOTICE](https://github.com/Miuawa/prts-discord-bot/blob/main/NOTICE).

The [README](https://github.com/Miuawa/prts-discord-bot#readme) stays the full reference; this wiki is the friendlier guided tour.
