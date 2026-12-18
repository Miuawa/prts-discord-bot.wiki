# FAQ

> `[PRTS]` Frequently requested records.

**Is this an official Arknights bot?**
No. It's an unofficial fan project, not affiliated with Hypergryph, Studio Montagne, Yostar, Anthropic or Discord. It ships no game assets or story text; data is fetched at runtime from public community sources.

**Do I need an AI to use PRTS?**
No. Every command except `/prts` and "Ask PRTS" works without one.

**Which AI should I pick?**
With a Claude Pro/Max plan, `claude-code` costs nothing extra. Without one, `anthropic` (pay per token) gives the best answers, and `openai-compatible` with a local model is free if your GPU can run one. `auto` mixes Claude Code and a fallback.

**Does it cost anything?**
The bot is free (Apache 2.0) and nothing is locked. AI usage is billed by whoever provides it.

**Who can use the bot?**
Everyone can use the instant commands. The AI, music playback and settings need a [[Security Clearance]] level: users you pair in `access.json` get the AI (level 3), and you can grant, revoke or block anyone with `/clearance`.

**Can the AI change my files or settings because someone asked in Discord?**
It shouldn't. Discord messages reach the AI as untrusted input, and the narrator is told never to change access, files or settings on request. Keep Claude Code's permission prompts on.

**Can replies ping @everyone?**
No. Replies can mention users, never `@everyone`, `@here` or roles.

**Where does the game data come from?**
EN game data tables from the ArknightsAssets mirror, the Arknights Terra Wiki, Timo's story reader, Myrtle, and fan-made Google Sheets (tier list, module ratings, farming, RIIC). See the README's [Credits](https://github.com/Miuawa/prts-discord-bot#credits).

**How fresh is the data?**
Community sheets refresh every 6 hours. `/events announce` posts new stories, events and banners automatically.

**Does it run on Windows?**
The Windows launchers exist but haven't been tested on Windows yet. Linux with systemd is the tested path. PRTS Control runs on Linux and Windows.

**Can I run it in Docker?**
Yes, optionally: see [[Docker]]. Only the bot goes in the container; the Claude Code narrator and a local model stay on the host. systemd stays the default.

**Is my data backed up?**
On Linux, if you enable `prts-backup.timer`: settings, saved data and the token, every night, kept private. See [[Backups]].

**Where did `/rp` go?**
The roleplay module was removed in 0.3.0 to be rebuilt as a separate add-on. See [[Modules]].

**What does "work in progress" mean?**
Those parts (the terminal look, narrator failover, some `/clearance` staff tools, the newest log features) work in our tests but haven't been tried everywhere yet, so details may change.

**Where is the code for a command?**
Since 0.2.2, each instant Arknights command has its own file in [`src/ark/`](https://github.com/Miuawa/prts-discord-bot/tree/main/src/ark) (for example `src/ark/operator.ts` for `/operator`), and `src/ark.ts` routes commands, buttons and menus to them. `/events`, `/enemy`, `/stage`, `/compare`, `/materials` and `/remind` are in `src/plus/`, `/music` in `src/music/`, `/log` and `/archive` in `src/archive.ts`, and `/preferences` in `src/codename-command.ts`.

**How can I help?**
Bug reports and pull requests are welcome; see [CONTRIBUTING.md](https://github.com/Miuawa/prts-discord-bot/blob/main/CONTRIBUTING.md). For security problems, see [SECURITY.md](https://github.com/Miuawa/prts-discord-bot/blob/main/SECURITY.md). If you'd like to say thanks: [Ko-fi](https://ko-fi.com/miuawa).
