 # Lobby Creator Guide

> Warning: This page is AI‑generated and a work in progress. Accuracy is not guaranteed. Please contribute corrections or improvements.
A practical, copy‑paste friendly guide for creating and running NuttyB Raptors/Scavengers lobbies.

## 🔟 Top 10 Commands

```
!rename <name>
!lock
!split h 50
!balance
!ring
!start
!specAfk
!fixColors
!rehost
!help
```

## 🚀 Quickstart

- **Open the Configurator**: https://bar-nuttyb-collective.github.io/configurator/
- Select options, then paste the generated Parts into the lobby chat in order (Part 1, then Part 2, etc.).
- Only tweaking HP/QHP quickly?
  - Adjust Raptor HP and Queen HP on the Configurator home page.
  - Open the Data tab and copy the relevant HP/QHP command blocks to lobby chat.
  - Update the lobby title to reflect HP/QHP, e.g. `!rename [mod] collective NuttyB Raptors [Mini Bosses][5x QHP 5x HP][No Mex]`.
  - Note: In Chobby’s lobby title editor, avoid using the mouse; use arrow keys/keyboard only to prevent crashes.

## ✅ Core workflow

- **Pick map/mode**
  - `!list maps filter=<name>` then set in BAR UI.
  - Optional presets via chat with `!preset <globalPreset>` or `!bPreset <battlePreset>`.
- **Set/start boxes**
  - Auto-split: `!split h|v|c1|c2|c|s <percent>`.
  - Manual: `!addBox <l> <t> <r> <b> [team]` per team; clear with `!clearBox [team|extra]`.
  - Load known layout for current map: `!loadBoxes [<map> [<nbTeams> [<nbExtra>]]]`.
- **Balance teams**
  - `!balance` to assign, `!rebalance` to try improve.
  - Choose algorithm: `!balancealgorithm <algorithm>`.
- **Gatekeeping (who can play)**
  - Rating limits: `!setratinglevels <min> <max>`; reset with `!resetratinglevels`.
  - Rank limits: `!maxchevlevel <rank>`, `!minchevlevel <rank>`; reset with `!resetchevlevels`.
  - Gatekeeper rules: `!gatekeeper <restriction>`.
- **Advertise / welcome**
  - Room advert banner: `!advert Your|multi‑line|message` (`|` = new line). Clear with `!advert`.
  - DM welcome: `!welcome-message Your $$ multi‑line $$ message` (`$$` = new line). Clear with `!welcome-message`.
- **Locking & starting**
  - Lock while prepping: `!lock` / `!unlock`.
  - Ready check and start: `!start` (even teams) or `!forceStart`.
- **During play**
  - Status: `!status [battle|game]`, last stats: `!stats`.
  - Vote things: `!callVote <command>`; players vote `!vote yes|no|blank`.
  - Messaging: `!say <text>` sends from lobby to in‑game.
- **Admin actions**
  - Force role/ids: `!force <user> id|team|spec|bonus [n]`.
  - AFK/spec all: `!specAfk`.
  - Kick/ban: `!kick <user>`, `!bKick <user>`, `!kickBan <user>`.
  - Boss mode: `!boss [<user>]` to restrict others; `!unboss <*|user>`.
  - Rehost/stop: `!rehost`, `!stop`.

## 🧩 Using the Configurator with SPADS

- Generate commands from the Configurator and paste into the lobby chat.
- Parts: The generator may output multiple “Parts” in order; paste each fully before moving on.
- Data tab: Use the Data tab to copy single commands if you need to resend or spot‑edit.
- You can review/override individual keys with `!bSet <battleSetting> <value>` and `!set <spadsSetting> <value>`.
- To switch preset blocks later: `!nextPreset` or `!bPreset <name>`.

## 📦 Bots (local AI)

- Add a local bot: `!addBot [<name> [<side> <ai>]]` (falls back to preset `localBots` when missing args).
- Remove: `!removeBot <botName>`.
- Set AI bonuses globally: `!setAllAiBonus <0-100>`.

## 🗺️ Boxes and positions

- Quick split examples:
  - Horizontal 50/50: `!split h 50`.
  - Vertical 40/60: `!split v 40`.
  - Corner templates: `!split c1 50` or `!split c2 50`.
- Manual workflow:
  - Clear: `!clearBox`.
  - Add team 1 box: `!addBox 10 10 40 40 1`.
  - Add team 2 box: `!addBox 60 60 90 90 2`.
  - Extra boxes (queens/scavs/etc.): use `teamNumber` or `extra` with `!clearBox`.
- When to use presets vs manual:
  - `!split` is fastest for symmetric lanes; good for quick starts.
  - `!loadBoxes` when you have stored layouts for popular maps and team counts.
  - Manual `!addBox` for tournaments or special events with custom lanes.

## 🔒 Access and quality control

- Ratings/ranks: `!setratinglevels <min> <max>`, `!minchevlevel <rank>`, `!maxchevlevel <rank>`.
- Temporary limits for event lobbies pair well with `!lock` + manual invites.
- Fix color collisions: `!fixColors`.
- Ring unready: `!ring [<user>]`.
- Mute tools: `!mute <player> [<minutes>] [<type>]`, list `!mutes`, `!unmute <player>`.

## 🗳️ Voting quick reference

- Start: `!callVote <command>` (alias `!cv`). End: `!endVote`.
- Players: `!vote yes|y|no|n|blank|b`.
- Retrieve last result as JSON: `!getlastvote [<n>]` (1 = most recent).

## 🧰 Useful maintenance

- See what’s available: `!help`, `!helpall`, `!list users|presets|bPresets|settings|bSettings|aliases|maps ...`.
- Version info: `!version`.
- Host stats: `!hostStats`.
- Status dump: `!status [battle|game]`.
- Rename lobby: `!rename <name>`.

## 🧷 Aliases and QoL

- `!cv` is an alias of `!callVote`.
- `!pSet <pref> <value>` updates your personal preferences.
- `!notify` sets/unsets an end‑game notification DM.

## ☁️ Private instances and clusters (advanced)

- Create private host: `!privateHost [<clusterName>]`.
- Inspect cluster/instances:
  - `!clusterConfig [<cluster>]`
  - `!clusterStats`
  - `!clusterStatus [<cluster>]`
  - `!listClusters`
  - `!listInstances [<cluster>]`

## 📌 Short examples

- Grace time + HP tweak via Configurator outputs blocks; then top off with manual battle settings:
```
!bSet graceTime 600
!bSet botHpMultiplier 1.2
!rename NB Raptors | 10m Grace | x1.2 HP
!lock
!split h 50
!balance
```

- Event lobby with rating window and welcome:
```
!setratinglevels 1500 2400
!welcome-message Welcome to NB Night! $$ Be respectful, ready up fast, have fun.
!advert Raptors Night | 10m grace | Use !ready
!lock
```

- Gatekeeper and balance algorithm examples:
```
!gatekeeper minrating:1200,maxrating:2300
!gatekeeper minrank:2,maxrank:6
!balancealgorithm mmr
!balance
```

- Event advert/welcome templates:
```
!welcome-message Welcome! $$ Be respectful. $$ Ready up fast. $$ Have fun.
!advert NuttyB Night | 10m Grace | x1.2 HP | Use !ready | GLHF
```

## 🆘 Troubleshooting

- Uneven teams won’t start:
  - `!rebalance` → try again; or `!force <user> team <n>`.
  - Review algorithm: `!balancealgorithm <alg>` then `!balance`.
- Players not ready / can’t start:
  - `!ring` to ping, `!specAfk`, or `!forceStart` if appropriate.
- Colors collide:
  - `!fixColors`.
- Settings didn’t apply:
  - `!rehost` to relaunch with current settings.

---

Tip: Keep a scratch note with your favorite command snippets and your lobby name template. Use the Configurator for bulk settings, and these commands for quick adjustments.
