<img src="https://raw.githubusercontent.com/Miuawa/prts-discord-bot/main/docs/banner.png" alt="PRTS: Primitive Rhodes Island Terminal Service" width="100%">

# PRTS terminal · Wiki

> `[PRTS]` Welcome home, Doctor. This archive holds the operating manual for the PRTS Discord bot.

PRTS is an **unofficial, Arknights-themed Discord bot**. Its instant commands (operator cards, tier list, farming, recruitment, music and more) are answered by the bot itself, with no AI needed. `/prts` chat goes to an AI of your choice: a Claude Code session on your PC, the Anthropic API, or any OpenAI-compatible model, including one you run yourself.

This wiki describes **version 0.3.0**.

## Archive index

| Page | What you will find |
|---|---|
| [[Installation]] | Create the Discord app, store the token, allow people, start the bot |
| [[Configuration]] | Every `.env` setting, grouped by purpose |
| [[Commands]] | Every slash command with its options and examples (same groups as `/help`) |
| [[Security Clearance]] | Clearance levels 0 to 9, who gets which, and `/clearance` |
| [[Modules]] | Optional add-ons: PRTS Control, a local model backend |
| [[Backups]] | Nightly backups of settings, saved data and the token, and how to restore them |
| [[Docker]] | Optional: run the bot in a locked-down container |
| [[Troubleshooting]] | Common problems and how to fix them |
| [[FAQ]] | Short answers to common questions |

## What it looks like

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/Miuawa/prts-discord-bot/main/docs/screenshots/operator.png" alt="/operator card"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/Miuawa/prts-discord-bot/main/docs/screenshots/materials.png" alt="/materials with item icons"></td>
</tr>
</table>

More in the [README](https://github.com/Miuawa/prts-discord-bot#screenshots).

## At a glance

- **Talk to PRTS**: `/prts` and the "Ask PRTS" message command, answered by the AI you choose.
- **Arknights records**: `/operator`, `/skin`, `/tier`, `/farm`, `/recruit`, `/base`, `/materials`, `/compare`, `/stage`, `/enemy`, `/events`, `/wiki`, `/story`, and `/myrtle` for player profiles.
- **Utilities**: `/roll`, `/remind`, real-time logging ("Log to PRTS", `/log`, `/archive`), `/preferences`, `/status`, `/help`.
- **Audio**: `/music` and `/music voice` (official operator voice lines).
- **Security clearance**: levels 0 to 9 decide who may use the AI, music and settings; see [[Security Clearance]].
- Runs on **Linux** (systemd user units, or optionally [[Docker]]) and **Windows** (batch and PowerShell launchers), with nightly [[Backups]] on Linux.

> **Unofficial fan project.** Not affiliated with, endorsed by or sponsored by Anthropic, Discord, Hypergryph, Studio Montagne or Yostar. No game assets or story text are included; game data is fetched at runtime from public community sources. See [NOTICE](https://github.com/Miuawa/prts-discord-bot/blob/main/NOTICE).

The [README](https://github.com/Miuawa/prts-discord-bot#readme) stays the full reference; this wiki is the friendlier guided tour.

**Like PRTS?** It is free and stays free. Tips on [Ko-fi](https://ko-fi.com/D2X02BBLPY) are welcome and support my time on the code; nothing in the bot is paid or locked.
