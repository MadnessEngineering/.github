# 🎭 Madness Engineering

> **Chaos Bumpers for Bowling with Agents**

Welcome to the lab. We build the workshop that AI agents work *in*: task coordination, MCP plumbing, codebase cartography, git tooling, a browser and a terminal you can drive from a script, and live telemetry for watching your agents think. Every piece talks to every other piece, usually over MQTT, occasionally on purpose.

**Jump to:** [Two doors](#%EF%B8%8F-two-doors-into-the-lab) · [The hosted lab](#-madnessinteractivecc-the-hosted-lab) · [Open source](#-open-source) · [Curiosities](#%EF%B8%8F-cabinet-of-curiosities)

```
                         you  +  your agents
                                  │
       crochetomancy hooks ───────┼───── MQTT ───▶  MadQTT       live agent TUI
                                  │                 Tinker       scriptable browser
                                  │                 shellomancy  offline terminal
            ┌─────────────────────┴─────────────────────┐
            │   Inventorium  ·  madnessinteractive.cc   │   the dashboard (web)
            └──────┬────────────────────────────┬───────┘
                   │                            │
             Omnispindle                  Cartogomancy
             MCP spine                    code → 3D city
                   │
            Madness Desktop
            git, but mad
```

---

## 🗝️ Two doors into the lab

There are two ways in, depending on the repo.

- 📖 **Open source**: the code is right here. Clone it, fork it, read it, break it. Everything in the [Open source](#-open-source) section below.
- 🌐 **Hosted**: some of the lab lives in private repos you won't find in the list. You're not locked out of those *things*, just out of their source: they run at [madnessinteractive.cc](https://madnessinteractive.cc). Sign in free as a **Lab Visitor**, or unlock the rest with a **Madness Pass**.

Where each private piece surfaces:

| Private repo | Where you can use it |
|---|---|
| **Inventorium** | [madnessinteractive.cc](https://madnessinteractive.cc): the whole dashboard, free tier included |
| **SwarmDesk** | Inside the dashboard: press <kbd>0</kbd> (Madness Pass) |
| **MadQTT** | `pip install madqtt`: the package is public, the source isn't |
| **Digitomancy** | Its public twin, [digitomancy-plugin](https://github.com/MadnessEngineering/digitomancy-plugin) |
| **Anathesmelt** | Our private config forge. The Claude Code hooks it runs ship publicly as [crochetomancy](https://github.com/MadnessEngineering/crochetomancy) |

The rest of the private repos are workshop internals and half-built experiments. Some may come through one of the two doors later. No promises.

---

## 🌐 madnessinteractive.cc: the hosted lab

### 🎭 Inventorium

**The Madness Interactive dashboard.** Todos, projects, quests, AI chat, mind maps, lessons learned, and SwarmDesk in one workspace. Built for developers who want to harness AI agents without losing track of what any of them are doing.

Its signature trick is **SwarmDesk**: press <kbd>0</kbd> anywhere in the dashboard and walk through your codebase as a living 3D city. Buildings are files, height is complexity, and a red glow means git churn says *danger*.

<p align="center"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/swarmdesk-3d-202610.webp" alt="SwarmDesk: a codebase rendered as a 3D city of glowing districts, with the AI chat and city controls docked on the right" width="100%"></p>

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/code-inventory-202610.webp" alt="Code Inventory: every file as a loot card rated by complexity, with a legendary item open in the detail drawer"><br><sub><b>Code Inventory</b>: every file as a loot card, rarity from real metrics</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/chronomancy-202610.webp" alt="Chronomancy: three versions of a codebase stacked as glowing strata in the 3D city"><br><sub><b>Chronomancy</b>: releases stacked as strata, so a refactor is visible from the side</sub></td>
</tr></table>

| 🧪 Lab Visitor: free | 🎟️ Madness Pass |
|---|---|
| Todo & project dashboard | Everything in Lab Visitor |
| Quests: chains, gates & agent check-ins | **SwarmDesk** 3D workspace |
| AI chat (bring your own key) | **Agent Workshop**: visual NPC loadout builder |
| MCP tool access (50 todos, 3 projects) | **Fantasy world map** & **Code Inventory** |
| Mind map, lessons tracker, the Chronicle timeline | MCP tool access, unlimited |
| Export your data, always, on any tier | **Chronomancy** version history |
| | Priority support |

🔗 [Pricing](https://madnessinteractive.cc/#pricing) · [All features](https://madnessinteractive.cc/features) · [Teams](https://madnessinteractive.cc/teams) · [Docs](https://madnessinteractive.cc/docs/) · [Getting Started](https://madnessinteractive.cc/docs/getting-started)

### 🔌 Plug your agents in

Any tier can hand its todos, projects and lessons to Claude Code, Claude Desktop, Cursor or Gemini CLI over MCP. Grab an API key from your account, then:

```bash
claude mcp add --scope user --transport http omnispindle https://mcp.madnessinteractive.cc/api/mcp/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Your IDE agents now read and write the same data your dashboard shows. One source of truth, every tool in sync. Setup for the other clients is in the [Omnispindle docs](https://madnessinteractive.cc/docs/omnispindle).

---

## 🔓 Open source

### 🧵 Agent plumbing

**[🔮 Omnispindle](https://github.com/MadnessEngineering/Omnispindle)**: *a todo system that went wonderfully, intentionally wrong.* The MCP server behind the hosted lab: todos, quests, lessons learned, agent session genealogy, semantic search, and `get_context_bundle` for handing an agent a compressed snapshot of project state. Self-host it (`pip install omnispindle`) or connect to the hosted instance above.

**[🗺️ Cartogomancy](https://github.com/MadnessEngineering/cartogomancy)**: *map your code into a 3D city.* The analysis engine behind SwarmDesk. Point it at any JS/TS project and it writes a city file covering structure, complexity, git churn, test coverage and redundancy. The CLI is open. Uploading the city to fly it in SwarmDesk takes an account.

```bash
npm install -g @madnessengineering/cartogomancy
cartogomancy . --upload
```

**[🧶 crochetomancy](https://github.com/MadnessEngineering/crochetomancy)**: *Claude Code hooks, woven into a loadout you can pick apart.* Every hook event gets caught and turned into something useful: Mongo event logs, MQTT broadcasts, todo context injected back into your prompts, autocommits when a session stops. It's split into integration groups, and each one quietly does nothing when its dependency is missing, so `python3` alone gets you a working install.

```bash
git clone https://github.com/MadnessEngineering/crochetomancy.git ~/.claude/hooks
python3 ~/.claude/hooks/install.py
```

**📡 MadQTT**: *turn the firehose into something a Mad Tinker can read.* The terminal dashboard for that hook stream: one tile per live Claude Code session, on every machine, showing each tool call as it happens and what failed. The package is public (`pip install madqtt`); the source isn't.

<p align="center"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/madqtt-dashboard.jpg" alt="MadQTT: an eight-tile terminal dashboard, each tile one live Claude Code session streaming its tool calls" width="100%"></p>

**[🪨 madman](https://github.com/MadnessEngineering/madman)**: *why underengineer anything?* The Mad Tinker voice as a Claude Code skill and plugin. A loving inversion of [Caveman](https://github.com/JuliusBrussee/caveman).

**[📢 Titancall](https://github.com/MadnessEngineering/Titancall)**: *Protocol 3: Protect the Pilot.* A notification CLI that wires game voice lines into Claude Code hooks, so your agent tells you it's done the way a Titan would. macOS. Bring your own voice files.

### 🛠️ Apps (early builds, Apple Silicon first)

**[🔭 Tinker](https://github.com/MadnessEngineering/Tinker)**: *a madness-engineered browser for tinkerers and test enthusiasts.* A native webview you drive from anywhere: `tinker ctl`, REST, WebSocket, MQTT, or MCP. Record and replay sessions, take screenshots, keep visual baselines, and diff them pixel by pixel. macOS (Apple Silicon) and Windows builds on [Releases](https://github.com/MadnessEngineering/Tinker/releases).

**[🖥️ Madness Desktop](https://github.com/MadnessEngineering/madnessDesktop)**: *focus on what matters instead of fighting with Git.* A fork of [GitHub Desktop](https://github.com/desktop/desktop) rebuilt for multi-machine workshop coordination: per-repo **Hook Loadouts**, real-time MQTT commit events from every machine, a live Omnispindle todo sidebar, and submodule tooling.

<p align="center"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/madness-desktop-exploded.jpg" alt="Madness Desktop's exploded view: a repository's top-level folders drawn as isometric blocks, sized by file count and painted amber by recent commit activity" width="100%"></p>

**[🐚 shellomancy](https://github.com/MadnessEngineering/shellomancy)**: a fork of the [Warp](https://github.com/warpdotdev/warp) terminal that runs fully offline, with the cloud agent removed and the lab wired in instead: a `shellomancy` control CLI, an MQTT bridge, and a MadQTT side pane. Build from source for now.

<p align="center"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/shellomancy.jpg" alt="shellomancy: a session sidebar on the left, an Omnispindle todo pane in the middle, and a Claude Code session on the right" width="100%"></p>

**[🧩 madness-sdk](https://github.com/MadnessEngineering/madness-sdk)**: the shared parts that keep the apps feeling like one family. One keybinding spec for Rust and TypeScript, plus themes, settings, an Omnispindle client, and the `madctl` CLI. 0.x, and it moves with the apps.

```bash
brew install --cask madnessengineering/tap/tinker
brew install --cask madnessengineering/tap/madness-desktop
```

Both casks come from our [homebrew-tap](https://github.com/MadnessEngineering/homebrew-tap). The builds are unsigned, so the tap README covers the quarantine step.

### 📱 Phone & desktop automation

**[👆 digitomancy-plugin](https://github.com/MadnessEngineering/digitomancy-plugin)**: *divination by fingers.* Android automation for people and agents, with anchors, checkpoints, resumable routines, and a Tasker bridge. Use it as a CLI (`dgm`), an MCP server, or a Claude plugin. Early, but working.

**[📋 MadTaskCentral](https://github.com/MadnessEngineering/MadTaskCentral)**: the public catalog for our Tasker projects on Android. It's still being prepared, so there's nothing to import yet. Meanwhile, two of the Tasker scenes in the workshop:

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/frost-ledger.jpg" alt="Frost Ledger: per-character Whiteout Survival timers with check-in, dailies and intel buttons and colour-coded preset chips"><br><sub><b>Frost Ledger</b>: Whiteout Survival timers across six characters. Green is running, yellow is done and waiting on you</sub></td>
<td width="50%"><img src="https://raw.githubusercontent.com/MadnessEngineering/.github/main/profile/assets/interface-panel.jpg" alt="Interface Panel: a grid of hardware and gesture triggers, with Shake bound to torch toggle and a searchable task list below"><br><sub><b>Interface Panel</b>: bind any trigger (shake, watch buttons, NFC tags) to a stack of Tasker tasks</sub></td>
</tr></table>

**Hammerspoon Spoons** for macOS:

| Spoon | What it does |
|---|---|
| [Orrery](https://github.com/MadnessEngineering/Orrery.spoon) | *Clockwork for a cluttered desktop.* An agent proposes a window arrangement, Lua checks it, and the arrangement applies one tick at a time, with undo |
| [Hopper](https://github.com/MadnessEngineering/Hopper.spoon) | Your newest screenshot or download, one call away |
| [BindForge](https://github.com/MadnessEngineering/BindForge.spoon) | Hotkeys as data, with a visual keymap editor and live rebinding |

### 🗄️ Cabinet of curiosities

Older experiments. They still work as references, but they may lag behind current Omnispindle.

<details>
<summary>Open the cabinet (5 experiments)</summary>

- **[MadnessThemes](https://github.com/MadnessEngineering/MadnessThemes)**: 19 color + voice themes with a contrast contract
- **[DevCrystal-TaskForge](https://github.com/MadnessEngineering/DevCrystal-TaskForge)**: a Terraria mod that turns your todos into in-game Task Crystals
- **[RaidShadowLegendsButItsMCP](https://github.com/MadnessEngineering/RaidShadowLegendsButItsMCP)**: an MCP server for Raid Shadow Legends. Obviously.
- **[Swarmonomicon](https://github.com/MadnessEngineering/Swarmonomicon)**: Rust multi-agent orchestration with an MQTT intake and a Q-learning Flappy Bird
- **[OmniLadle.spoon](https://github.com/MadnessEngineering/OmniLadle.spoon)**: the mystical ladle that serves fresh data from the Omnispindle's depths

</details>

---

🔗 [GitHub](https://github.com/MadnessEngineering) · [Madness Interactive](https://madnessinteractive.cc) · [Discord](https://discord.gg/sF2AhvSG) · *All experiments reserved.*
