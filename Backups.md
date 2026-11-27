# Backups

> `[PRTS]` Archive protocol active. Records are copied nightly.

On Linux, `prts-backup.timer` runs `linux/backup.sh` every night at 03:30, or at the next login if the PC was off. It saves what isn't in git, so you can rebuild PRTS after a mistake or a new install.

## What is saved

| Saved | Not saved (downloads again or lives elsewhere) |
|---|---|
| `.env` (your settings) | The code (it's in git) and `node_modules` |
| `cache/`: reminders, music history, saved links, roleplay players, announce channels, AI history | Game data tables (`cache/arkdata.json`, `cache/arkplus.json`) |
| The Discord state folder `~/.claude/channels/discord/`: token, `access.json`, `bridge.key` | Discord attachments (`inbox/`), logs, `data/` |
| `~/.config/prts-control/` (PRTS Control's service list) | The roleplay kit: the [[Modules]] roleplay backup covers it |

## Turn it on

`linux/install.sh` installs the units. Then:

```bash
systemctl --user enable --now prts-backup.timer
```

Or tick **Nightly** in the Backups row of [PRTS Control](Modules#prts-control), which also shows when the last backup ran, how big it was, how many are kept and when the next one runs. The row turns yellow when the timer is off or the newest backup is more than 36 hours old, and red when the last one failed.

## Keep them private

The archives hold your bot token. They go to `~/PRTS-backups/bot/` (folder mode 700, files 600) and the newest 7 are kept. Don't put them on shared or synced drives. To encrypt every backup, set `PRTS_BACKUP_GPG_RECIPIENT` to one of your gpg keys.

| Variable | Default | What it does |
|---|---|---|
| `PRTS_BACKUP_DIR` | `~/PRTS-backups/bot` | Where backups go. |
| `PRTS_BACKUP_KEEP` | `7` | How many to keep. |
| `PRTS_BACKUP_EXTRA` | empty | More files or folders, space-separated. |
| `PRTS_BACKUP_GPG_RECIPIENT` | empty | Encrypt each backup to this gpg public key. |

## Back up, list, restore

```bash
systemctl --user start prts-backup.service    # back up now (or "Back up now" in PRTS Control)
linux/backup.sh --list                        # the backups, and the files in the newest one
```

To restore, stop the bot, extract over the same paths, and start it again:

```bash
systemctl --user stop prts-bot.service
tar --zstd -xpf ~/PRTS-backups/bot/prts-bot-<date>.tar.zst -C /
systemctl --user start prts-bot.service
```

An encrypted one: `gpg -d <file>.tar.zst.gpg | tar --zstd -xpf - -C /`.

If a backup fails, PRTS Control shows the reason; the full log is `journalctl --user -u prts-backup.service` (or the row's **Logs** button).
