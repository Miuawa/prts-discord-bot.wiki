# Commands

> `[PRTS]` Function list retrieved. Every command below matches `/help` in Discord.

Most commands take `private: True`, so only you see the reply. Names of operators, materials, stages, enemies and wiki pages **autocomplete** as you type. Long replies get page buttons (◀ 1/N ▶). Some functions need a [[Security Clearance]] level (noted below); everything else is open to everyone.

**Contents:** [Conversation](#conversation-ai) · [Utilities](#utilities) · [Arknights records](#arknights-records) · [Myrtle](#myrtle) · [Audio](#audio) · [Security clearance](#security-clearance)

The sections follow the groups of `/help`.

---

## Conversation (AI)

### `/prts message:<anything>`
<img src="https://arknights.wiki.gg/images/PRTS.png" alt="" width="56" align="right">

The only core command answered by the AI. Ask about Arknights story and characters, game mechanics, or anything else. PRTS searches the wiki, the story scripts and the web when needed, and cites sources. A "Retrieving records..." reply comes first for long questions. Needs clearance 3.

```
/prts message: What is Originium?
/prts message: Good morning, PRTS
```

### Ask PRTS (message command)
Right-click a message → **Apps** → **Ask PRTS**. PRTS gets that message, its author and its attachments. Needs clearance 3.

---

## Utilities

### `/roll dice | coin | choose`
- `dice [dice:] [reason:]`: default 1d20. Several dice and modifiers (`2d6+3`, `1d20+1d4-1`), keep highest/lowest (`4d6kh3`, `2d20kl1`), percentile (`d%`). Up to 100 dice.
- `coin [count:] [call:] [heads:] [reason:]`: up to 100 coins with a tally; `heads: 70` weights the coin.
- `choose options:<a | b | c> [reason:]`: PRTS picks one, without hesitation.
```
/roll dice dice: 4d6kh3 reason: Strength
/roll choose options: tea | coffee | juice
```

### `/remind add in:<time> message:<text>` · `list` · `cancel id:<n>`
PRTS posts the reminder in the same channel and mentions you, or sends a DM if the channel can't be reached. Up to 25 pending reminders each.
```
/remind add in: 2h message: Collect base production
```

### `/status`
Private: a self-verification readout of whether the narrator is connected (and whether the local model took over or can search the web), which AI answers `/prts` and each module and whether it can be reached, waiting requests, and uptime (the device name from clearance 3).

### `/preferences codename set | clear | list` · `/preferences terminal [on:]`
- `codename set name: [user:]`: what PRTS calls you (or a friend, clearance 5) in its answers ("Welcome home, Texas."). `clear [user:]` removes it, `list` shows everyone's.
- `terminal on: true` *(work in progress)*: every answer comes to you alone as plain terminal text, like the PRTS terminal: the command typed back, `> accessing … records...`, the text, `-- sections --`, no pictures, and the card's links listed under the block. Short replies become `> …` and `error: …` lines. `/music` and `/events announce` stay classic. Off by default (`PRTS_TERMINAL_STYLE=on` changes the default).
```
/preferences codename set name: Texas
/preferences terminal on: true
```

### Log to PRTS (message command) · `/log start | end | status`
- Right-click a message › Apps › **Log to PRTS**: "Real-time logging activated. The previous statement has been committed to the database." The message becomes an archive record.
- `/log start [name:] [sealed:]` (clearance 4): records the channel's conversation, slash commands and PRTS's answers included, until `/log end` (or 2000 messages / 6 hours). A live `> recording` line shows the progress. `sealed: true` keeps the record to you and staff.

### `/archive list | view | rename | seal | redact | delete`
Browse the records: `list [user:] [search:]` in pages with a menu to open one (`user` only records with messages by that person, `search` only records containing that text), `view record:` (number or name, autocompletes), `rename`, `seal sealed:` (true seals, false unseals; others see `> log found: ???`), `redact word:` (shown as `█████`, can be undone) and `delete`. Freed numbers are reused.

### `/help [command:]`
<img src="https://arknights.wiki.gg/images/PRTS.png" alt="" width="56" align="right">

An overview, then one page per group (Conversation, Utilities, Arknights records, Myrtle, Audio, Security clearance) with ◀ ▶ buttons and a details menu on each page. `command:` suggests as you type.

---

## Arknights records

### `/operator name:<operator>`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_002_amiya.png" alt="" width="56" align="right">

A compact, wiki-style card: rarity, class, branch, position, faction, trait, summons, tags, how to get them, tier, alternate versions, skills, modules with a rating, and E2 art. Buttons open **Skills** (one skill per page with its icon: activation, SP recovery, SP cost, initial SP, duration and effect at Lv7 and Masteries 1 to 3), **Modules**, **Outfits**, **Base skills** and **Materials**, plus links to the wiki, Myrtle, story records and voice lines. For NPCs it shows a wiki summary and story appearances.
```
/operator name: Texas
```

### `/skin operator:<operator> [outfit:<outfit>]`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_003_kalts.png" alt="" width="56" align="right">

Without `outfit`: a menu and a list of every outfit with its line, how to get it, the artist, and which have animated art or chibis. With `outfit`: the full art, artist, release date and links.
```
/skin operator: Reed the Flame Shadow
/skin operator: Necrass outfit: Default outfit (Elite 2)
```

### `/tier [tier:] [class:] [operator:]`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_103_angel.png" alt="" width="56" align="right">

The fan-made AK Tier List (global server, full investment). No options: every grade, one page each. `tier` (EX to C-) and `class` filter. `operator` shows one operator's grade, the sheet's assessment and rating history. Refreshed every 6 hours.
```
/tier tier: S+
/tier class: Medic
/tier operator: Texas the Omertosa
```

### `/farm material:<material>`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/item/MTL_SL_G2.png" alt="" width="56" align="right">

The 10 most sanity-efficient stages for a material, with relative efficiency and drop rate (PeterYR sheet, Penguin Statistics data).
```
/farm material: Device
```

### `/recruit tags:<tag, tag, ...>`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/item/TKT_RECRUIT.png" alt="" width="56" align="right">

Enter up to 5 recruitment tags, separated by commas. PRTS lists every combination that guarantees a 4★ or better (9:00:00 timer), plus 1★ Robot combos.
```
/recruit tags: Top Operator, Defender, Slow
```

### `/base [operator:] [team:] [facility:]`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_124_kroos.png" alt="" width="56" align="right">

Base (RIIC) skills and team combos. `operator`: their base skills, best facilities and the teams they fit. `team`: a combo's effect in plain words and its members. `facility` (Multi-facility, Control Center, Factory, Trading Post): every combo for it. No option: an overview.
```
/base operator: Proviso
/base facility: Trading Post
```

### `/materials operator:<name> [goal:]`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/item/GOLD.png" alt="" width="56" align="right">

Materials and LMD for a goal: Elite 1, Elite 2, skill levels 2 to 7, all masteries, all modules, or everything. Buttons switch goals.
```
/materials operator: Exusiai goal: All masteries (M3)
```

### `/compare operator1:<name> operator2:<name>`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_136_hsguma.png" alt="" width="56" align="right">

Two operators side by side: maximum stats, tier, modules with their community grade, and the tier sheet's verdict, in Operator 1 | Compare | Operator 2 tabs.
```
/compare operator1: Saria operator2: Hoshiguma
```

### `/stage name:<code or name>`
<img src="https://arknights.wiki.gg/images/Sanity_icon.png" alt="" width="56" align="right">

Sanity cost, recommended level, drops and rates, first-clear rewards, and the enemies (Leaders first).
```
/stage name: 4-6
```

### `/enemy name:<enemy>`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/enemy/enemy_1506_patrt.png" alt="" width="56" align="right">

The enemy handbook: class, type, attack, HP, ATK, DEF, RES, speed, range, weight, immunities and abilities, plus stronger stage versions. Some story characters show their wiki portrait; multi-version enemies get buttons.
```
/enemy name: Originium Slug
```

### `/events schedule [show:]` · `/events announce [channel:] [off:] [preview:]`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/item/DIAMOND_SHD.png" alt="" width="56" align="right">

`schedule` lists running and upcoming events and headhunting banners with countdowns, in your own time zone. `show` picks events only, banners only, or both.
`announce` picks the channel for automatic bulletins: new story records, and events and headhunting banners when they start, one card each with the type, dates, free and featured operators or the 6★ and 5★ rate-ups, the official intro, the banner art and a wiki link, plus a final notice a day before they end. Choosing the channel needs **Manage Server** or clearance 4. No channel shows the current setting and what gets posted; `off: True` stops the posts; `preview: True` shows you a bulletin for what is running now.
```
/events schedule show: Headhunting banners only
/events announce channel: #news
/events announce preview: True
```

### `/wiki query:<anything>`
<img src="https://arknights.wiki.gg/images/Rhodes_Island.png" alt="" width="56" align="right">

The best matching page on the [Arknights Terra Wiki](https://arknights.wiki.gg): picture, summary, key facts, section links and related pages.
```
/wiki query: Kazdel
```

### `/story query:<stage code, title or event>`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_202_demkni.png" alt="" width="56" align="right">

Finds an EN story chapter with a short synopsis and a link to [Timo's story reader](https://arknights.timo.beer).
```
/story query: 15-12
```

### `/help command: links`
Useful sites: the wiki, story reader, Myrtle, Penguin Statistics, planners, and the community sheets PRTS uses.

---

## Myrtle

### `/myrtle ...`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_151_myrtle.png" alt="" width="56" align="right">

Public player data from [myrtle.moe](https://myrtle.moe). `player:` takes a name, Name#1234, a UID or a myrtle.moe link; `user:` takes a Discord user who linked their account.

| Subcommand | Shows |
|---|---|
| `profile [player:] [user:]` | Level, server, score and grade, rank, supports, roster stats |
| `roster [player:] [user:] [operator:] [sort:] [rarity:] [class:]` | Top builds, or one operator's build |
| `pulls [player:] [user:] [banner:]` | Public headhunting history, pity, 6★/5★ rates |
| `inventory [player:] [user:] [item:]` | Public item inventory |
| `lookback [player:] [user:]` | Progress snapshots over time |
| `showcase [player:] [user:]` | Favourite operators, enemies, outfits and tier lists |
| `plans [player:] [user:]` | Public operator plans |
| `search name:` | Find players by in-game name |
| `leaderboard [sort:] [server:]` | Top 15 by total or one category |
| `link player:` / `unlink` | Link your Discord account, so commands default to you |

```
/myrtle link player: Doctor#1234
/myrtle roster sort: Masteries
```

---

## Audio

### `/music ...`
Join a voice channel first. Each song gets a now-playing panel with buttons; actions are logged with who did them. Clearance: the views (`nowplaying`, `queue`, `history`, `list`, `lyrics`) are open to everyone, playback and controls need 2, `stop` and `clear` need 4 or Manage Server.

| Subcommand | What it does |
|---|---|
| `play [song:] [file:] [shuffle:] [next:]` | A YouTube, SoundCloud or Spotify link, playlist, search words, an uploaded file, a music-folder file, or `all` |
| `search query: [type:]` | Pick songs or a playlist from YouTube results |
| `radio [seed:]` | A YouTube Mix of similar songs |
| `artist name: [count:]` | Shuffle songs by an artist |
| `nowplaying` · `queue` · `history [count:]` | The panel, what's next, what played |
| `skip [count:]` · `skipto position:` | Skip songs |
| `move from: to:` · `remove position:` · `replay [position:]` | Edit the queue |
| `pause` · `resume` · `loop` · `shuffle` · `clear` · `stop` | Playback control |
| `lyrics [song:] [artist:]` | Post the lyrics in the chat |
| `list [filter:]` | Songs in the music folder |

```
/music play song: arknights ost
/music skip
```

### `/music voice operator:<name> [line:] [language:]`
<img src="https://raw.githubusercontent.com/yuanyan3060/ArknightsGameResource/main/avatar/char_102_texas.png" alt="" width="56" align="right">

Plays an operator's official voice line (random unless you pick) and shows its text. Languages: Japanese (default), English, Chinese, Korean. Stop the music player first if it is using the channel.
```
/music voice operator: Amiya line: Greeting language: English
```

---

## Security clearance

### `/clearance view | levels | grant | revoke | block | unblock | list | require`
<img src="https://arknights.wiki.gg/images/PRTS.png" alt="" width="56" align="right">

Your security clearance and the staff tools: see [[Security Clearance]].
```
/clearance view
/clearance grant user: @Texas level: 3
```
