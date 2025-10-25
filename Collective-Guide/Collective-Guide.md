# 🦖 NuttyB Raptors Collective Guide

> WARNING: AI generated collection of guides, incomplete and buggy.

*A comprehensive guide combining beginner, intermediate, and advanced strategies*

**Authors:** Cynder Quinn (CQs), Fast, and the NuttyB Community

---

## 📚 Table of Contents

1. [Introduction & Mod Overview](#introduction--mod-overview)
2. [Essential Setup & Settings](#essential-setup--settings)
3. [Beginner's Foundation](#beginners-foundation)
4. [Economy & Resource Management](#economy--resource-management)
5. [Defense Strategies](#defense-strategies)
6. [Faction-Specific Guides](#faction-specific-guides)
7. [Advanced Tactics](#advanced-tactics)
8. [Map Positioning & Roles](#map-positioning--roles)
9. [Game Modes](#game-modes)
10. [Endgame & Queen Phase](#endgame--queen-phase)
11. [Performance & Optimization](#performance--optimization)
12. [Common Mistakes](#common-mistakes)

---

## 🎮 Introduction & Mod Overview

NuttyB Raptors is a challenging defense survival mod for BAR that transforms the game into a cooperative PvE experience. Unlike vanilla BAR, this mod focuses on building efficient defensive layouts that can scale against increasingly difficult raptor waves.

### ⭐ Key Features
- 🌟 Fun & challenging game modes
- 🛠️ Tweaked units & buildings
- 🤖 Special commander modifications
- 🎱 All extra units & buildings available
- 🦕 **Raptors prioritize economy structures** - higher output = more aggro
- 🔋 **T2 eco attracts 4X more raptors** per resource point vs T1
- 🌿 **Metal extractors disabled** - use converters instead
- 🥚 **Dead raptors drop resources**

### 💕 Critical Concepts
- **Eco Aggro System**: The more economy you build, the more raptors target you
- **Prioritization**: Advanced Fusion (+3000E) attracts more raptors than Basic Fusion (+1000E)
- **Balance is Key**: Managing raptor income vs defense capability
- **Team Cooperation**: Success requires coordination and resource sharing

---

## ⚙️ Essential Setup & Settings

### 🛠️ Essential Widgets

**Must-Have Widgets:**
- [**"New" Raptor Panel**](https://github.com/goldjee/BAR-Widgets/tree/main/raptor-panel) - Detailed damage and aggro info
- [**Map Start Lines Widget**](https://gist.github.com/rcorex/15ac19cad881b85d2d1e8c1f482b9525) - Layout planning lines
- [**Reclaim Selected**](https://github.com/manshanko/bar-widgets/blob/main/cmd_reclaim_selected.lua) - One-button reclaim (essential)
- [**Holo Place**](https://github.com/timuela/BAR-widgets/blob/main/holo_place_no_hijacking.lua) - Auto-place next building
- [**Build Orders**](https://github.com/noryon/BARWidgets/tree/main/BuildOrders) - Replace buildings efficiently
- [**Always Show Building Grid**](https://discord.com/channels/549281623154229250/1168959237641216131/1221702143761842267) - Grid always visible

**Helpful Widgets:**
- [**"Old" Raptor Stats Panel**](https://gist.github.com/tetrisface/2f99f5a5b179e3ac42e7e63825880713) - Shows your aggro levels
- [**Layout Planner**](https://github.com/noryon/BARWidgets/tree/main/LayoutPlanner) - Perfect placement assistance
- [**Anti Reminder**](https://discord.com/channels/549281623154229250/1206703169585811456) - Anti-nuke warnings at 66% evo
- [**Queen Ping**](https://github.com/timuela/BAR-widgets/blob/main/queen_ping.lua) - Track queen deaths

### 🎛️ Interface Settings
- **Disable Auto Erase Map Marks** → keeps your layout lines
- **Disable Factory Guard** → constructors follow factory orders instead of guarding
- **Enable "Disable Map Deformation"** in lobby setup (performance)
- **Disable Reclaim Field Highlight Widget** (too expensive for raptor games)
- **Disable LoS view** (performance impact)

### 💻 Performance Considerations
- **Hardware**: Raptors mod needs a strong PC
- **Graphics**: Set to *Lowest* for better FPS and visibility
- **Example**: Ryzen 5900X, 64GB DDR4, Radeon 5700XT at 2K/144Hz using lowest graphics

---

## 🌱 Beginner's Foundation

### 👀 For New Players
- **Spec games first** - Watch experienced players before jumping in
- **Start in corners** - Easier position with less aggro
- **Learn the flow** - Understand how raptors behave and target
- **Practice build orders** - Use solo games with 10-minute timers

### 🏗️ Basic Build Concepts
- **11x11 base design** for beginners (each square = 4x4 build grid)
- **T1 Wind → T1 Constructors → T2 Lab → T2 Wind/Converters**
- **Defense before expansion** - Survive first, grow second
- **Wall funneling** - Guide raptors to your strongest defenses

### 📐 Essential Ratios
- **16 T2 Wind = 4000E** → **6 T2 Converters = 3600E/s for 62M/s**
- **2 AFUS = 6000E/s** → **Epic Converters = 6000E/s for 120M/s**
- **1 Epic Fusion = 30000E/s** → **5 Epic Converters = 30000E/s for 600M/s**

---

## ⚡ Economy & Resource Management

### 💰 Economy Progression

**Phase 1: T1 Foundation (0-5 minutes)**
- Start with ~30-64 T1 Wind generators
- Build 8-10 T1 Constructor Turrets
- Queue T1 Constructors from chosen lab
- **T1 Converters**: Cheap (1M vs T2's 380M) but inefficient
- Use T1 Converters only up to ~20-30k Energy

**Phase 2: T2 Transition (5-10 minutes)**
- Build T2 Lab → 5 T2 Constructors
- **T2 Wind + T2 Converters** bridge to EFUS
- **Wind efficiency**: ~2× more efficient than Fusions on 25-wind maps
- Goal: 100k Energy from T2 Wind + Converters before first EFUS
- **Reclaim labs** for metal refund after constructors are built

**Phase 3: Advanced Economy (10+ minutes)**
- **EFUS placement**: Far from base (eco attracts raptors)
- **Epic Fusions**: 30k E/s each, place in protected backline
- **Energy Storage**: ~1.5× your income is important
- **Metal Storage**: Build as you kill raptors and reclaim

### 🔧 Efficiency Tips
- **3× T1 Turrets = 1× T2 Turret** build power (but cheaper)
- **Never build Converters next to Fusions** - leave 2-3 rows between (explosion chains)
- **Split Converters** into separate areas (left, middle, right)
- **Only build turrets when Metal income is positive**

### 💎 Advanced Economy
- **T1 Converters**: Only for early game, space-heavy
- **T2/T3 Power**: More efficient, less space
- **Backline EFUS**: Don't overbuild or you'll chain aggro to neighbors

---

## 🏰 Defense Strategies

### 🧱 Wall Systems
- **T1 Walls**: Paper - avoid except for funneling
- **T2 Walls**: Weak but usable
- **Quad Guards**: Crush-safe, good HP for cost
- **Epic Walls**: Close them (`Ctrl+X → On`) for 4× resist/health

### 🔥 Weapon Types

**Fire Weapons** (Raptors hate fire 🔥)
- **Dragon's Maw** (Core/Legion): Excellent DPS, burns eggs
- **Dragon's Claw**: Energy per shot, good crowd control
- **Dragon's Fury**: Improved stats, higher cost
- **Dragon's Rage**: Reworked, missile tracking

**Anti-Air Defense**
- **End of grace**: Need 3+ Flak or plenty of T1 AA
- **Legion Flak**: Increased range (1250), 4-shot burst
- **LRAA**: Mercury/Screamer improved stats

**Special Defenses**
- **Juno Fields**: Required at 50% EVO, 8-12 in front of entrance
  - Kills Kamikaze and Paralyzer raptors
  - Place in line on repeat
  - Remember: Juno explodes when destroyed

### 🛡️ Shield Systems
- **T3 Shields**: Better efficiency than T2
- **Core Sanctuary**: Strong but explodes like nuke
- **ARM Shields**: Chain if too close together
- **Legion Shield**: Best overall choice
- **Plasma Deflector**: Effective vs artillery, destroyed as EMP

### 🏛️ Epic Defenses
- **ARM Pulsar > Bulwark > Pulsar** combo
- **Range hierarchy**: Olympus (short) < Basilica (mid) < Basilisk (long)
- **Artillery weapons**: Generally bad (low DPS/cost, friendly fire)
- **Epic walls**: Must be closed to block effectively

---

## ⚔️ Faction-Specific Guides

### 🔴 Cortex Strategy

**Pros:**
- Cheapest T2 Wind generators
- Strongest defenses for mid-game
- Long-range commander for sniping
- Commander EXP transfers to built defenses
- Higher energy costs, lower metal costs
- Longest range T2 defenses

**Cons:**
- Most punishing if build order fails
- Weaker commander early game (less HP/DPS)
- Tricky early metal management
- Slow fire rate can be overwhelmed

**Build Order (16x12 base):**
1. 64 T1 Wind → 8 T1 Con Turrets (middle)
2. T2 Lab → 3 T2 Converters
3. Queue T2 Wind (aim for 60)
4. More Converters (16 T2 Wind : 6 T2 Converters ratio)
5. 6 T2 Con Turrets at door
6. 12 Dragon's Fury at door
7. 4 Flak Turrets → 2 Shields
8. Scale defenses → AFUS production → Epic Fusions

### 🔵 Armada Strategy

**Key Features:**
- Balanced approach
- Good all-around performance
- Standard build orders apply

### 🟢 Legion Strategy

**Unique Features:**
- Reworked commander system
- Levels up over time (capped at higher levels)
- Shotgun D-Gun spread
- Access to Legion-specific units
- Base Builder doesn't block

---

## 🧠 Advanced Tactics

### 🔄 Reclaim Farming
- **ARM Beamer/Core Twin Guard** + drones on repeat reclaim
- **Hive farming**: Strong AA, farm carefully
- **Fewer farmers = more metal per hive** (don't stack)
- **Recommended only for high APM players**

### 🏗️ Builder Tricks
- **Cross-faction building**: Any Con can build other factions' T2 at +70% cost
- **Queue skipping**: Any Con (including Com) can skip queue with **N**
- **Builder splitting**: ALT+SHIFT+SPACE = split builders evenly
- **Resurrection**: Base Builder & T3 Air Aide can resurrect
- **Transport drops**: Air transports carry Base Builder → drop by self-destruct/reclaim

### ⚔️ Combat Tips
- **Bomb radius**: SPACE+X shows building explosion radius
- **Commander D-Gun**: All Coms can set to repeat
  - **Core Com**: Repeat line D-Gun
  - **Legion Com**: Shotgun spread
  - **ARM Com**: Sniper shot
- **Auto-reclaim**: Frontline T3 Turrets in repeat mode reclaim automatically

### 🎯 Targeting & Micro
- **Commander positioning**: Keep at front for DPS and protection
- **Shield management**: Extend coverage across entire front
- **Turret assistance**: Micro con turrets to priority needs
- **Wall timing**: T2 walls prevent Brawler raptors (few minutes into first wave)

---

## 🗺️ Map Positioning & Roles

### 📍 Position Analysis (14x14 Corner, 11x12 Sides)

**🏔️ Corner Carry (Veteran Players)**
- **Role**: Highest economy, most expensive defenses
- **Requirements**: 60+ LRPC, T3 unit spam for Queens
- **Challenges**: Highest aggro, most macro-intensive
- **Space**: Largest economy potential, fewer defense lines
- **Risk**: Attracts raptors to sides if eco too high

**🛡️ Side Support (New Players)**
- **Role**: Stable eco, strong defense focus
- **Target**: Minimal aggro, average eco, team support
- **Focus**: LRPC > T3 Units, critical wall between teammates
- **Responsibility**: Cover carries, maintain defense line

**⚖️ Middle Carry (Experienced Players)**
- **Role**: Second largest eco, high early aggro
- **Challenge**: Most likely to take early aggro
- **Investment**: More early defenses than other positions
- **Reward**: Great metal income from raptor kills

### 👥 Team Coordination
- **12-player lobbies**: Like having 2 middle players per side
- **Aggro sharing**: More evenly distributed
- **Space management**: More area to defend
- **Communication**: Essential for resource sharing and defense coordination

---

## 🎮 Game Modes

### ⭐ Standard Modes

**🛡️ No Rush (Medium)**
- **Grace Period**: 10 minutes
- **Strategy**: Full eco and defense preparation
- **Setup**: 16 players, Epic+ 2x HP
- **Focus**: Anticipate raptor directions, build perimeter

**⚡ Zero Grace (Very Hard)**
- **Grace Period**: Very short
- **Strategy**: Scale with T1 eco, no time for T2
- **Setup**: 16 players, Epic difficulty
- **Challenge**: Immediate pressure, limited build time

**🌊 Zerg (Very Hard)**
- **Feature**: Greatly increased spawn rate
- **Setup**: 12 players, Epic difficulty
- **Challenge**: Overwhelming numbers

### 🌟 Advanced Modes

**🎯 Gauntlet (Hard)**
- **Feature**: Hives spawn everywhere
- **Strategy**: Radars prevent spawning, hives give massive resources
- **Risk**: Constant vigilance required

**🔄 Inverted (Very Hard)**
- **Feature**: Players spawn center, raptors at edges
- **Setup**: Raptor spawn "Avoid players"
- **Challenge**: Surrounded positioning

**💀 Last Stand (Brutal)**
- **Combination**: Zerg + Zero Grace + Inverted
- **Challenge**: Ultimate test of skills and teamwork

---

## 👑 Endgame & Queen Phase

### 🏰 Pre-Queen Preparation
- **2× layers of closed Epic walls** - turn "off" after building to avoid early queen aggro
- **Backline AA and shields** for all economy
- **Side wall planning** (fort setup)
- **Timing**: Delay eco shields until ~5 minutes before Queens if killing Penguins early

### ⚔️ Queen Combat
- **Epic Queen**: Cannot be healed by healers, increased HP
- **Resistance**: Becomes resistant to unit attacks on higher difficulties
- **Strategy**: Diverse attack force advised
- **Reclaim**: Queens don't explode on reclaim (extreme timing required)
- **T3 Launchers**: Cortex Gantry → Commando, shoot half at front, save rest

### 🎯 Late Game Priorities
1. **Defense scaling**: Epic walls, shields, heavy weapons
2. **Economy protection**: Backline shields and AA
3. **Unit production**: T3 spam for Queen phase
4. **Resource management**: Metal storage for reclaim income
5. **Team coordination**: Shared defense and resource distribution

---

## 💻 Performance & Optimization

### ⚠️ Critical Performance Settings
- **✅ Enable "Disable Map Deformation"** in lobby (major performance gain)
- **❌ Don't fully wall off large eco areas** (pathfinding lag)
- **❌ Disable Reclaim Field Highlight Widget** (too expensive)
- **❌ Disable LoS view** (performance impact)

### 🎮 Hardware Recommendations
- **CPU**: Strong single-core performance (Ryzen 5900X example)
- **GPU**: Modern card (Radeon 5700XT example)
- **Settings**: Graphics on "Lowest" for best performance and visibility

### 🔧 Optimization Tips
- **Unit limits**: Raptor structures capped at 10-15 units
- **Visual effects**: Reduced intensity on Maws and Flak
- **Map choice**: Flat maps work better with some widgets
- **Player count**: Consider 12 vs 16 players based on hardware

---

## 🚫 Common Mistakes

### 🏗️ Building Errors
- **Building too far forward** → steals aggro from teammates
- **Not building on frontline** → neighbor dies from overflow
- **Converters too close to Fusions** → chain explosions
- **Ignoring shields** → unshielded units die fast
- **Wrong wall types** → T1 walls are useless against larger raptors

### ⚡ Economy Mistakes
- **Over-building early eco** → attracts too much aggro
- **Under-building energy storage** → waste during peaks
- **Poor converter placement** → explosion chains
- **Neglecting metal storage** → waste reclaim income

### 🛡️ Defense Mistakes
- **Insufficient AA** → air raptors overwhelm
- **No Juno fields** → Kamikaze raptors destroy everything
- **Poor wall funneling** → raptors spread damage
- **Epic walls not closed** → no blocking benefit
- **Friendly fire weapons** → damage own units

### 👥 Team Mistakes
- **Poor communication** → uncoordinated defense
- **Resource hoarding** → teammates struggle
- **Position conflicts** → aggro distribution problems
- **Late game preparation** → unprepared for Queen phase

---

## 📊 Quick Reference

### 🔢 Essential Ratios
- **T1 Wind**: 25 E/s each
- **T2 Wind**: 250 E/s each
- **16 T2 Wind : 6 T2 Converters** (4000E : 3600E/s)
- **2 AFUS : Epic Converters** (6000E : 6000E/s)
- **1 Epic Fusion : 5 Epic Converters** (30000E : 30000E/s)

### ⏰ Timing Guidelines
- **Grace period**: 10 minutes standard
- **First defenses**: 1 minute before grace ends
- **T2 transition**: 5-10 minutes
- **Epic economy**: 10+ minutes
- **Queen preparation**: Plan 5 minutes ahead

### 🎯 Priority Checklist
1. ✅ Essential widgets installed
2. ✅ Build order practiced
3. ✅ Position role understood
4. ✅ Defense ratios memorized
5. ✅ Team communication established
6. ✅ Performance settings optimized

---

## 🔗 External Resources

- [**Mode Paste Machine**](https://docs.google.com/spreadsheets/d/1fNvGp6601E0v69zkAn2wGUYM6P1Il-7gegtdQfglyAs/edit?gid=1818736609#gid=1818736609) - Lobby configuration tool
- [**Raptor Arrivals**](https://docs.google.com/spreadsheets/d/1UxSo_k-K2etxJjeiC9lV-qWgFjhe1dtMwKDrFZ2h0Hs/edit?usp=sharing) - Timing information
- [**BAR Tweak Guide**](https://gist.github.com/badosu/f2617db52e7486a7769366642d354a01) - General BAR tweaks
- [**NuttyB Discord**](https://discord.com/channels/549281623154229250/1168959237641216131) - Community support
- [**Feedback Form**](https://docs.google.com/forms/d/e/1FAIpQLSdY0e13HaujdFThaTw2J25OKxjeKQG6X1u8IHZbEiXRniNUzA/viewform) - Share your thoughts

---

## 🏆 Credits

**Original Guides:**
- **Cynder Quinn (CQs)** - Newcomers Guide
- **Fast** - Advanced Guide
- **NuttyB Team** - Official documentation

**Mod Development:**
- **Damgam** - Vanilla RaptorMod maintainer
- **ChrispyNut (ChrisPeanut)** - Original Nutty Raptor creator
- **Backbash** - NuttyB Raptor modder
- **scott0x** - Raptor eco pathing
- **myriari** - Testing and feedback
- **tetrisface** - Copy paste machine and PVE Stats
- **WanderingStranger** - Critical improvements

**Community Contributors:**
- **Lu5ck, Frizt, Noryon, deathstalker14, purpleheart** - Strategy development
- **txpera** - T1 converter insights
- **BAR developers and community** - Foundation and support

---

*This collective guide combines wisdom from multiple sources to provide the most comprehensive NuttyB Raptors experience. Good hunting, Commander!* 🦖⚔️
