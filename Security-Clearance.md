# Security clearance

> `[PRTS]` Verification complete. Special permissions level confirmed. Welcome home, Hierda.

PRTS is open to everyone for the instant commands. Every Discord user has a **security clearance** from 0 to 9 (10 is shown, never held), and each function needs a level. Below it, PRTS answers privately:

```
[PRTS] Insufficient permissions.
This function requires security clearance level 3 (Senior Operator). Your clearance: level 1 (Guest).
```

The levels follow the game. In the Prologue, PRTS verifies the Doctor with "Security clearance: 8". Above that, PRTS keeps a "special permissions level" that no one at Rhodes Island has, not even the Doctor (Vigilo, *Pignus*). Here that is level 9, the bot owner, titled **Hierda**: Priestess called her "the second being from this civilization to interact with me" (15-12). Level **10 · Priestess** is PRTS's creator: `/clearance levels` shows it, but nobody holds it and it cannot be granted ("No registered members possess this clearance.").

## Levels

| Level | Title | Unlocks (defaults) |
|---|---|---|
| 0 | Revoked | The block list: every command is refused, messages are ignored |
| 1 | Guest | Everyone: all Arknights records, `/roll`, `/remind`, `/help`, `/status`, music views (queue, now playing, history, lyrics, list) |
| 2 | Operator | Music playback and controls (play, search, radio, skip, pause, loop…), `/music voice` |
| 3 | Senior Operator | The AI: `/prts`, "Ask PRTS", chatting by message or DM, and roleplay (act, ooc, join, recap, afk, pause, resume) |
| 4 | Staff | Stop or clear the music, the `/events announce` channel, `/clearance view` others, `list`, `block`, `unblock` |
| 5 | Senior Staff | Roleplay settings (`/rp setchannel`, `removechannel`, `reminders`), `/clearance grant` and `revoke` |
| 6 | Officer | Grant up to level 5 |
| 7 | Elite Operator | Grant up to level 6 |
| 8 | Doctor | Everything except the special permissions, with no cooldowns. Meant for trusted friends |
| 9 | Hierda | The bot owner, with the special permissions, which always stay at 9: the narrator's permission prompts (Allow / Deny, which let the AI act on the computer running PRTS), `/clearance paired` and `/clearance require` |

A level includes everything below it. Members with **Manage Server** count as staff (4) for music stop/clear and the update channel in their own server.

## Where a level comes from

First match wins:

1. The Discord application owner (or the owner of the team that owns it): **9**, fixed.
2. A record made with `/clearance` (grant, revoke, block).
3. `PRTS_OWNER_ID`: **8**.
4. `RP_OWNER_IDS`: **5**.
5. `allowFrom` in `access.json` (paired users): **3**, or what `/clearance paired` sets (1 to 8).
6. Everyone else: **1** (`"defaultLevel"` in `clearance.json` can make it 2 or 3).

So `access.json` keeps working: everyone you paired keeps the AI, and pairing a new user with `/discord:access pair` still gives them level 3. Channels opted in under `groups` keep their own rule for who may talk there (clearance only adds the block list and the AI cooldown).

## `/clearance`

All replies are private.

| Subcommand | Who | What it does |
|---|---|---|
| `view [user:]` | everyone (others: 4+) | The personnel file: level, where it comes from, which functions it unlocks, cooldowns |
| `levels` | everyone | Every level and what it unlocks |
| `grant user: level: [note:]` | 5+ | Set a level for someone below you, up to your own level minus 1 (the owner can grant up to 8). They get a DM |
| `revoke user: [note:]` | 5+ | Back to level 1, also for paired users |
| `block user: [reason:]` | 4+ | Put someone below you on the block list |
| `unblock user:` | 4+ | Take them off it (back to their old level) |
| `list` | 4+ | Everyone with a level other than the default |
| `paired [level:]` | 9 | The level everyone in `access.json` gets (default 3), for example 8 (Doctor) when they are all trusted friends; records from grant/revoke still win |
| `require function: [level:]` | 9 | Change the level a function needs; leave out `level` to reset it. The special permissions cannot be moved |

Nobody can change their own level, someone at or above their level, or the owner.

```
/clearance view
/clearance grant user: @Texas level: 3 note: roleplay player
/clearance block user: @spammer reason: spam
/clearance require function: Music playback level: 1
```

## Cooldowns

Levels below 4 have per-user limits. Over them, PRTS answers "Request limit reached." with a countdown.

| Functions | Limit |
|---|---|
| Instant commands, buttons and menus | 12 per 30 seconds |
| Music | 8 per 20 seconds |
| The AI | once per 5 seconds, 40 per hour |
| Roleplay | 10 per minute, 120 per hour |

## Files

- `clearance.json` sits next to `access.json` in the Discord state folder (`~/.claude/channels/discord/`), private (600), and is included in [[Backups]]. It only holds what `/clearance` changed. You can edit it by hand; a broken file keeps the last good records.
- Every change is logged with who made it in `logs/clearance.log`.
- With `DISCORD_ACCESS_MODE=static` the records are read-only.
- `dmPolicy: "disabled"` in `access.json` still closes PRTS to everyone but the owner.

Optional overrides in `clearance.json`:

```json
{
  "defaultLevel": 1,
  "exemptLevel": 4,
  "limits": { "ai": [{ "count": 1, "seconds": 10 }, { "count": 20, "seconds": 3600 }] }
}
```
