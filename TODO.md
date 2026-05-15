<div align="center">

# ☄️ Meteotype

### Typing at terminal velocity.

![Rust](https://img.shields.io/badge/Rust-core-orange?style=for-the-badge&logo=rust&logoColor=white)
![Ratatui](https://img.shields.io/badge/Ratatui-TUI-2DD4BF?style=for-the-badge)
![Tree-sitter](https://img.shields.io/badge/Tree--sitter-syntax-8B5CF6?style=for-the-badge)
![Meteotype](https://img.shields.io/badge/Meteotype-terminal%20velocity-F97316?style=for-the-badge)
![Offline First](https://img.shields.io/badge/Offline--first-yes-22C55E?style=for-the-badge)
![Cross Platform](https://img.shields.io/badge/Cross--platform-Win%20%7C%20Mac%20%7C%20Linux-38BDF8?style=for-the-badge)
![Multiplayer](https://img.shields.io/badge/Competitive--mode-later-F43F5E?style=for-the-badge)

**Type fast. Code clean. Race later.**

Pronounced: **MEE-tee-oh-type**

`Classic Typing` • `Coder Mode` • `Profiles` • `Stats Dashboard` • `Local Rankings` • `Future Multiplayer`

</div>

---

> [!IMPORTANT]
> This file is the memory capsule for the future project. Open it when free, get hyped again, and build the thing.

<div align="center">

| 🎮 Project Vibe | 🧱 Stack | 🧠 Core Hook | 🏁 Future Goal |
|---|---|---|---|
| Meteor-speed terminal trainer | Rust + Ratatui | Typing app for normal text and real code | Competitive typing battles |

</div>

---

## 🗺️ Quick Jump

| Section | What It Holds |
|---|---|
| [☄️ Name Identity](#name-identity) | Why Meteotype fits and what to verify |
| [🎯 Core Concept](#core-concept) | What the app is supposed to become |
| [🧪 Main Modes](#main-modes) | Classic typing, coder mode, and future race modes |
| [🧬 Tree-sitter Power](#tree-sitter-power) | Syntax highlighting and language extension plan |
| [👥 Profiles](#profiles-and-multi-user-support) | Multiple local users in one app |
| [📊 Stats Dashboard](#stats-dashboard) | Bars, heatmaps, rankings, and performance history |
| [🧰 Technical Direction](#technical-direction) | Rust crates, architecture, and storage ideas |
| [🚀 Roadmap](#roadmap) | Build phases from MVP to multiplayer |
| [🧠 Brainstorm Lab](#brainstorm-lab) | Extra spicy ideas for future features |
| [✅ First Build Checklist](#first-build-checklist) | Start here when coding begins |

---

<a id="name-identity"></a>

## ☄️ Name Identity

**Meteotype** combines **meteo**, pointing toward meteors, atmosphere, motion, and sky-scale speed, with **type**, the clearest possible signal for a typing trainer.

It fits the project because it points at:

| Meaning | Why It Works |
|---|---|
| Meteor speed | The app is about fast motion, racing, and visible progress |
| Type-first identity | The name immediately tells users this is a typing tool |
| Terminal velocity | Perfect double meaning for a terminal app about speed |
| Trajectory and stats | Progress graphs, heatmaps, ranks, and streaks all fit the motion theme |
| Clean command name | `cargo install meteotype` and `meteotype` both feel natural |

### 🛰️ Visual Direction

```text
METEOTYPE
typing at terminal velocity
━━━━━━━━━━━━━━━━━━━━━━━━━━━▶
```

| Visual Motif | Product Meaning |
|---|---|
| Streaks and trails | Live typing progress, race position, speed history |
| Impact marks | Mistakes, error bursts, difficult symbols |
| Orbits | Daily streaks, habits, long-term practice loops |
| Heat maps | Practice intensity and accuracy patterns |
| Terminal velocity | Fast, keyboard-first TUI energy |

### 🧾 Availability Snapshot

Checked on **2026-05-15**:

| Surface | Result | Note |
|---|---|---|
| `crates.io/meteotype` | Looks available | No crate found |
| `npm: meteotype` | Looks available | No package found |
| `PyPI: meteotype` | Looks available | No package found |
| `meteotype.dev` | Looks available | RDAP returned not found |
| `meteotype.io` | Looks available | RDAP returned not found |
| `github.com/meteotype` | Looks available | Exact username/organization looked open |
| GitHub repo name search | Minor conflict | One small unrelated repo found |
| Web search | Some unrelated noise | Meteorology/code terms and art references, but no dominant dev typing app |

> [!WARNING]
> The name has the green light for this project direction, but still re-check domains, GitHub organization availability, and trademark risk before a serious public launch.

---

<a id="core-concept"></a>

## 🎯 Core Concept

**Meteotype** is a cross-platform, offline-first terminal typing trainer inspired by TypeMonkey and TypeMaster, but tuned for people who live in shells, editors, and codebases.

It should support:

| ✅ Must Feel Like | 💡 Meaning |
|---|---|
| ⚡ Fast | Instant startup, low latency input, no heavy UI lag |
| ⌨️ Keyboard-first | Every major action should be reachable without the mouse |
| 🧑‍💻 Coder-friendly | Code snippets, punctuation, indentation, symbols, and syntax highlighting |
| 📴 Offline-first | Fully usable without login, network, or cloud |
| 📈 Stat-rich | Personal dashboard, progress charts, streaks, rankings |
| 🧩 Extendable | Add languages, snippets, themes, profiles, and future online modes |

```text
┌─────────────────────────────────────────────────────────────┐
│ Meteotype                                                   │
│ Typing at terminal velocity.                                │
├─────────────────────────────────────────────────────────────┤
│ Mode: Coder / Rust        Profile: nord#001                 │
│ Timer: 60s                Local Rank: #2                    │
│ Accuracy: 97%             WPM: 82                           │
├─────────────────────────────────────────────────────────────┤
│ fn main() {                                                 │
│     println!("type fast, compile faster");                  │
│ }                                                           │
└─────────────────────────────────────────────────────────────┘
```

---

<a id="main-modes"></a>

## 🧪 Main Modes

<details open>
<summary><strong>🟢 1. Classic Typing Practice</strong></summary>

The familiar typing-test mode for regular text practice.

| Feature | Notes |
|---|---|
| ⏱️ Timed tests | 15s, 30s, 60s, 120s |
| 🔢 Word-count tests | 25, 50, 100, 250 words |
| 📜 Quote mode | Practice quotes, paragraphs, or curated texts |
| 🎯 Accuracy tracking | Correct, incorrect, missed, and extra characters |
| 📉 Raw WPM | Speed before correction penalties |
| 📈 Clean WPM | Final score after accuracy |
| 🔁 Retry flow | Restart, pause, and retry shortcuts |

</details>

<details open>
<summary><strong>🟣 2. Coder Mode</strong></summary>

The special mode that makes Meteotype more than another typing clone.

| Code Skill | What To Track |
|---|---|
| `{}` Brackets | Brace, parenthesis, and bracket accuracy |
| `; , . :` Symbols | Symbol speed and symbol mistake rate |
| `    ` Indentation | Whitespace and indentation precision |
| `keywords` | Keyword accuracy and language familiarity |
| `lines` | Line completion speed and slowdown points |
| `tokens` | Mistakes grouped by syntax token type |

Coder mode should preserve:

- indentation
- punctuation
- brackets
- comments
- strings
- syntax structure
- line breaks

Example future snippet pack:

```rust
pub fn calculate_wpm(chars: usize, elapsed_secs: f64) -> f64 {
    let words = chars as f64 / 5.0;
    words / (elapsed_secs / 60.0)
}
```

</details>

<details>
<summary><strong>🔴 3. Competitive Typing, Later</strong></summary>

Future mode where users can race one another.

| Match Type | Idea |
|---|---|
| ⚔️ 1v1 Race | Two players, same text, fastest accurate finisher wins |
| 🧑‍🤝‍🧑 Group Race | Whole room competes together |
| 🔒 Private Room | Invite friends by room code |
| 🌍 Public Matchmaking | Queue into random races |
| 🏆 Ranked Mode | Elo or rating based progress |
| 👀 Spectator Mode | Watch live races |
| 🎬 Replay | Rewatch typing timeline and mistake bursts |

Possible match flow:

1. Create or join a room.
2. Everyone receives the same text or code snippet.
3. Countdown starts.
4. Live progress bars update during the race.
5. Fastest accurate finisher wins.
6. Result screen shows WPM, accuracy, mistakes, and rank impact.

</details>

---

<a id="tree-sitter-power"></a>

## 🧬 Tree-sitter Power

Use **Tree-sitter** to make code typing beautiful, syntax-aware, and extendable.

```mermaid
flowchart LR
    A[Code Snippet] --> B[Tree-sitter Parser]
    B --> C[Syntax Tokens]
    C --> D[Ratatui Styled Spans]
    D --> E[Coder Mode UI]
    C --> F[Token-aware Stats]
```

### 🌈 Initial Language Ideas

| Language | Priority | Why |
|---|---:|---|
| RS Rust | High | Main implementation language, great for symbol-heavy practice |
| PY Python | High | Indentation-sensitive, beginner-friendly |
| 🟨 JavaScript | High | Very common, punctuation-heavy |
| 🔷 TypeScript | Medium | JS plus types |
| GO Go | Medium | Simple syntax, good for clean speed drills |
| ⚙️ C | Medium | Symbols, pointers, and compact code |
| 🧱 C++ | Medium | Hard mode |
| ☕ Java | Low | Verbose code practice |
| 🌙 Lua | Low | Lightweight scripting |
| $ Bash | Low | Terminal-native practice |
| 📝 Markdown | Low | Docs and writing mode |

> [!TIP]
> Future extension dream: users can drop a grammar and snippet pack into a folder, then Meteotype discovers it.

---

<a id="profiles-and-multi-user-support"></a>

## 👥 Profiles And Multi-User Support

One app installation should support multiple local users.

| Profile Feature | Status Idea |
|---|---|
| 🪪 Unique local ID | `nord#001`, `guest#000`, etc. |
| 🔄 Switch profiles | Fast local user switching |
| 🧑 Guest mode | Try without saving long-term data |
| 🎨 Profile color | Each user gets a theme accent |
| 📦 Separate history | Every profile has isolated stats |
| ⚙️ Per-user settings | Theme, preferred mode, language, duration, layout |

### 🧾 Profile Card Mockup

```text
┌─ Profile ─────────────────────────┐
│ Name: nord                        │
│ ID:   nord#001                    │
│ Best Classic: 104 WPM             │
│ Best Coder:    78 WPM             │
│ Streak:        12 days            │
│ Local Rank:    #2 / 5             │
└───────────────────────────────────┘
```

---

## 📴 Offline-First Storage

Meteotype should work completely offline from day one.

| Data | Storage Idea |
|---|---|
| Profiles | SQLite |
| Test history | SQLite |
| Aggregated stats | SQLite views or cached tables |
| Settings | TOML |
| Snippets | Plain files or bundled assets |
| Themes | TOML or JSON |
| Import/export | JSON archive |

Future cloud sync can exist later, but the base app should never depend on it.

---

<a id="stats-dashboard"></a>

## 📊 Stats Dashboard

The stats screen should feel like a tiny terminal analytics console.

### 📈 Core Stats

| Stat | Description |
|---|---|
| 🏎️ Best WPM | Highest clean WPM |
| 🧮 Average WPM | Long-term typing speed |
| 🧨 Raw WPM | Speed before penalties |
| 🎯 Accuracy | Correct character percentage |
| 🔥 Streak | Consecutive practice days |
| ⏳ Total time | Total time spent practicing |
| 🧑‍💻 Language stats | Per-language coder mode results |
| 🧩 Mistake patterns | Keys, symbols, and token types causing trouble |
| 🧊 Consistency | Smoothness and variance score |

### 🕹️ Dashboard Sketch

```text
┌─ Stats Dashboard ───────────────────────────────────────────┐
│ Profile: nord#001                         Local Rank: #2   │
├─────────────────────────────────────────────────────────────┤
│ Best WPM      ████████████████████ 104                     │
│ Avg WPM       ███████████████░░░░░  82                     │
│ Accuracy      ██████████████████░░  96%                    │
│ Consistency   █████████████░░░░░░░  71%                    │
├─────────────────────────────────────────────────────────────┤
│ Heatmap: Mon Tue Wed Thu Fri Sat Sun                       │
│          ░   ▓   █   ▓   ░   █   █                         │
└─────────────────────────────────────────────────────────────┘
```

### 🏁 Local Ranking Bar

```text
Local Classic Rank

#1 Aki       ███████████████████████ 112 WPM
#2 nord      ████████████████████░░░ 104 WPM
#3 Mira      ███████████████░░░░░░░░  88 WPM
#4 Guest     ████████░░░░░░░░░░░░░░░  43 WPM
```

---

## 🎨 Visual Theme Ideas

Markdown cannot fully preview the final TUI, but future themes could feel like this:

| Theme | Badge | Vibe |
|---|---|---|
| Meteor Ember | ![Ember](https://img.shields.io/badge/Meteor_Ember-F97316-F97316?style=for-the-badge&labelColor=0B1020) | speed, active run, countdown energy |
| Orbit Cyan | ![Cyan](https://img.shields.io/badge/Orbit_Cyan-38BDF8-38BDF8?style=for-the-badge&labelColor=0B1020) | stats, graphs, long-term trajectories |
| Ion Violet | ![Violet](https://img.shields.io/badge/Ion_Violet-8B5CF6-8B5CF6?style=for-the-badge&labelColor=0B1020) | syntax highlighting and coder mode |
| Impact Rose | ![Rose](https://img.shields.io/badge/Impact_Rose-F43F5E-F43F5E?style=for-the-badge&labelColor=0B1020) | mistakes, warnings, error bursts |
| Streak Gold | ![Gold](https://img.shields.io/badge/Streak_Gold-FACC15-FACC15?style=for-the-badge&labelColor=0B1020) | wins, streaks, achievements |

---

## 🖥️ TUI Screens

| Screen | Purpose |
|---|---|
| 🏠 Welcome | First launch and vibe screen |
| 👤 Profile Select | Pick or create a local user |
| 🧭 Main Menu | Choose mode, stats, settings, snippets |
| ⌨️ Classic Test | Normal typing test |
| 🧑‍💻 Code Test | Syntax-aware typing test |
| 🧾 Results | WPM, accuracy, mistakes, charts |
| 📊 Dashboard | Long-term stats |
| 🏆 Local Leaderboard | Compare profiles on one machine |
| ⚙️ Settings | Themes, keybinds, defaults |
| 📚 Snippet Selector | Pick language, pack, difficulty |
| 🌐 Multiplayer Lobby | Future online or LAN races |
| 🏁 Live Race | Future competitive match screen |

---

<a id="technical-direction"></a>

## 🧰 Technical Direction

### ⚙️ Stack

| Layer | Choice |
|---|---|
| Language | Rust |
| TUI | Ratatui |
| Terminal backend | Crossterm |
| Syntax parsing | Tree-sitter |
| Local database | SQLite |
| Config | TOML |
| Serialization | Serde |

### 📦 Possible Rust Crates

| Crate | Use |
|---|---|
| `ratatui` | TUI rendering |
| `crossterm` | Terminal input and backend |
| `tree-sitter` | Syntax parsing |
| `tree-sitter-rust` | Rust grammar |
| `tree-sitter-javascript` | JavaScript grammar |
| `tree-sitter-python` | Python grammar |
| `rusqlite` or `sqlx` | SQLite storage |
| `serde` | Serialization |
| `serde_json` | Export/import |
| `toml` | Config files |
| `chrono` or `time` | Dates and sessions |
| `uuid` | Profile and test IDs |
| `clap` | CLI flags |

### 🧱 Suggested Architecture

```text
src/
├── app/          # application state and screen routing
├── ui/           # Ratatui widgets, layout, theme rendering
├── input/        # keyboard event handling
├── typing/       # typing engine, timing, scoring, mistakes
├── profiles/     # profile management
├── stats/        # aggregation, dashboard data, ranking
├── storage/      # SQLite and config persistence
├── snippets/     # text and code snippet loading
├── languages/    # Tree-sitter language registry and highlighting
└── multiplayer/  # future networking and match logic
```

---

## 🧮 Scoring Ideas

<details open>
<summary><strong>📌 Core Typing Score</strong></summary>

| Metric | Meaning |
|---|---|
| WPM | Clean typing speed |
| Raw WPM | Speed before penalties |
| Accuracy | Correct characters divided by total input |
| Correct chars | Characters typed correctly |
| Incorrect chars | Characters typed incorrectly |
| Missed chars | Required characters skipped |
| Extra chars | Extra input not in target |
| Time taken | Duration of the run |

</details>

<details open>
<summary><strong>🧑‍💻 Code-Specific Score</strong></summary>

| Metric | Meaning |
|---|---|
| Symbol accuracy | Mistakes on punctuation and operators |
| Keyword accuracy | Mistakes on language keywords |
| Indentation accuracy | Whitespace precision |
| Bracket accuracy | `{}`, `[]`, `()` correctness |
| Line speed | Speed per line |
| Token error clusters | Mistakes grouped by Tree-sitter token type |

</details>

<details>
<summary><strong>🧊 Consistency Score</strong></summary>

| Metric | Meaning |
|---|---|
| Speed variance | How much speed jumps around |
| Error bursts | Clumps of mistakes |
| Backspace rate | How often correction happens |
| Smoothness | Rhythm score over time |

</details>

---

<a id="roadmap"></a>

## 🚀 Roadmap

### 🟩 Phase 1: Minimal Offline Typing App

Progress: `░░░░░░░░░░ 0%`

- [ ] Create Rust project.
- [ ] Build Ratatui app shell.
- [ ] Add profile creation and selection.
- [ ] Add basic typing test screen.
- [ ] Add WPM and accuracy calculation.
- [ ] Add result screen.
- [ ] Save local test history.

### 🟪 Phase 2: Coder Mode

Progress: `░░░░░░░░░░ 0%`

- [ ] Add code snippet support.
- [ ] Add language selector.
- [ ] Integrate Tree-sitter.
- [ ] Add syntax highlighting.
- [ ] Add code-specific scoring.
- [ ] Add Rust and Python as first supported languages.

### 🟦 Phase 3: Stats And Dashboard

Progress: `░░░░░░░░░░ 0%`

- [ ] Add SQLite persistence.
- [ ] Build stats dashboard.
- [ ] Add bar charts and progress trends.
- [ ] Add heatmap view.
- [ ] Add local user ranking.
- [ ] Add per-language stats.

### 🟨 Phase 4: Customization And Extensibility

Progress: `░░░░░░░░░░ 0%`

- [ ] Add themes.
- [ ] Add custom snippet folders.
- [ ] Add import/export.
- [ ] Add configurable keybindings.
- [ ] Add more Tree-sitter grammars.
- [ ] Add plugin-like language/snippet packs.

### 🟥 Phase 5: Competitive Mode

Progress: `░░░░░░░░░░ 0%`

- [ ] Add LAN or online room system.
- [ ] Add 1v1 races.
- [ ] Add group races.
- [ ] Add live progress display.
- [ ] Add ranked mode.
- [ ] Add online leaderboard.
- [ ] Add replay/history for matches.

---

<a id="brainstorm-lab"></a>

## 🧠 Brainstorm Lab

> [!NOTE]
> This is the "future Codex and future me can cook here" section.

| Idea | Why It Could Be Cool |
|---|---|
| 🗺️ Typing quests | Missions like "master Rust symbols" or "survive Python indentation." |
| 🎯 Weakness trainer | Generate drills from the user's most common mistakes. |
| 🥋 Code kata mode | Type small algorithms, functions, or real-world snippets. |
| 🕶️ Blind mode | Hide upcoming text after a short preview to train memory and rhythm. |
| 🧘 Zen mode | No timer, no rank, just smooth typing practice. |
| 🪞 Shadow race | Race against a saved replay of your previous best run. |
| 📅 Daily challenge | One shared daily text or code snippet for all local users. |
| 🛒 Snippet marketplace | Community snippet packs for languages, frameworks, docs, and interview prep. |
| ⌨️ Layout analytics | Compare QWERTY, Dvorak, Colemak, and custom layouts. |
| 📝 Editor-style mode | Simulate Vim or Neovim-like editing flows. |
| 🎬 Error replay | Playback timeline showing slowdowns and mistake bursts. |
| 🧠 Focus score | Track how steady and uninterrupted a session was. |
| 🏅 Achievements | Badges for streaks, accuracy, speed, and language mastery. |
| 🧑‍🤝‍🧑 Team battles | Groups compete by average WPM or total corrected characters. |
| 🧑‍🏫 Teaching mode | Explain syntax tokens while practicing code snippets. |
| 🏋️ Endurance mode | Long sessions that track fatigue and consistency drop-off. |
| 📂 Project snippet mode | Import snippets from a local Git repo and practice real code. |

---

## ❓ Open Questions

<details open>
<summary><strong>Decisions Future Me Needs To Make</strong></summary>

- [ ] Should version 1 use SQLite immediately, or start with JSON/TOML and migrate later?
- [ ] Should local profiles require passwords, or should switching stay frictionless?
- [ ] Should competitive mode be LAN-first before online matchmaking?
- [ ] How strict should code typing be about whitespace and indentation?
- [ ] Should Tree-sitter grammars be compiled into the app or loaded as optional modules?
- [ ] Should the app include built-in snippets, user snippets, or both from the beginning?
- [ ] Should the first public release focus on classic typing, coder mode, or both?

</details>

---

<a id="first-build-checklist"></a>

## ✅ First Build Checklist

Start here when it is finally build time.

```text
Mission: Get a real typing test running in the terminal.
Win condition: one profile can complete one timed test and see a result screen.
```

- [ ] Choose final project name.
- [ ] Create Rust project.
- [ ] Set up Ratatui and Crossterm.
- [ ] Create basic app loop.
- [ ] Create welcome/profile screen.
- [ ] Create classic typing test screen.
- [ ] Implement WPM and accuracy calculation.
- [ ] Create result screen.
- [ ] Save test result locally.
- [ ] Add first stats summary.
- [ ] Add code snippet mode.
- [ ] Add Tree-sitter highlighting.
- [ ] Add dashboard and local ranking.

---

<div align="center">

## 🏁 Tiny Manifesto

**Meteotype should make the terminal feel like a launch track for better typing.**

Not just a place to type faster, but a place to understand your rhythm, your mistakes, your coding habits, and your progress.

![Build Later](https://img.shields.io/badge/build-later-0B1020?style=for-the-badge)
![Remember The Trajectory](https://img.shields.io/badge/remember-the%20trajectory-8B5CF6?style=for-the-badge)
![Ship Meteotype](https://img.shields.io/badge/ship-Meteotype-F97316?style=for-the-badge)

</div>
