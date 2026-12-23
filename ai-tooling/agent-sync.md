---
title: Claude Code + OpenCode Sync via Git Master (Skills, MCP, Plugins, RTK)
summary: One master in this repo keeps skills, MCP servers and Claude plugins identical across Claude Code and OpenCode on every Windows machine; a single PowerShell script pulls, pushes and resolves conflicts.
emoji: 🔄
---

# Claude Code + OpenCode Sync via Git Master

Switching between Claude Code and OpenCode, and between machines, means skills and MCP servers drift. This setup keeps a **master** in this repo (`.agent-master/`) and a script that merges each machine into it and back. Windows, PowerShell 5.1+, `git`, authenticated GitHub access (for example `gh auth login`).

> **Note:** this repo is public. The master contains full copies of your skills and MCP definitions. MCP `env`/`headers` values are replaced with `<REDACTED>`, and skills that look like they contain a secret are refused, but you are still publishing skill contents. Skills with restrictive licences should not go in here.

---

## 🗂️ 1. What is stored

```text
.agent-master/
├── skills/<name>/...   # user-owned skills (full copies)
├── mcp.json            # MCP servers, neutral format, secrets redacted
└── plugins.json        # Claude Code plugins + marketplace sources
ai-tooling/agent-sync/
├── agent-sync.ps1      # the sync logic
└── agent-sync.cmd      # menu / wrapper
```

- **User-owned skills** = folders in `C:\Users\<you>\.claude\skills\` and `C:\Users\<you>\.config\opencode\skills\` that are not copies of plugin skills.
- **Plugin skills** (superpowers and so on) are not stored: the plugin list is, and each machine installs the plugins itself with `claude plugin install`. The script then copies plugin skills into OpenCode's skills folder.
- OpenCode reads `C:\Users\<you>\.claude\skills\` natively, so pulled skills go there once and both tools see them.

---

## 🚀 2. First run on a new machine

```powershell
git clone https://github.com/pratiks360/tech-wiki "$HOME\.agent-sync\tech-wiki"
cd "$HOME\.agent-sync\tech-wiki\ai-tooling\agent-sync"
.\agent-sync.cmd Status      # see what would happen, changes nothing
.\agent-sync.cmd Sync        # do it
```

Restart Claude Code and OpenCode afterwards. The script finds the clone it lives in; otherwise it clones to `C:\Users\<you>\.agent-sync\tech-wiki`.

---

## ▶️ 3. Everyday use

```powershell
agent-sync.cmd                      # menu
agent-sync.cmd Sync                 # pull master, apply missing, push new local items
agent-sync.cmd Pull                 # master -> this machine only
agent-sync.cmd Push                 # this machine -> master only
agent-sync.cmd Status               # differences only
agent-sync.cmd Sync -Prefer Local   # conflicts: this machine wins
agent-sync.cmd Sync -Prefer Repo    # conflicts: master wins
agent-sync.cmd Sync -DryRun
```

Typical flow: add a skill or MCP server on machine A, run **Sync** (it lands in the master), then run **Sync** on machine B.

---

## 🧠 4. Rules

- `Sync` and `Push` regenerate the **Skills and Agents** catalog [at the bottom of this page](#-skills-and-agents).
- **Nothing is deleted**, ever. To remove an item everywhere, delete it from `.agent-master/` in git *and* from each machine by hand, otherwise Sync re-adds it.
- Same name, different content = **conflict**. It is listed and left alone until you choose `-Prefer Local` or `-Prefer Repo`.
- MCP servers are installed into **both** tools: Claude via `claude mcp add-json -s user`, OpenCode by editing `opencode.jsonc` (a `.bak` is saved; comments in that file are not preserved).
- Neutral MCP format in `mcp.json`: `{"type":"local","command":[...],"env":{}}` or `{"type":"remote","url":"...","headers":{}}`.
- A redacted secret is filled from an **environment variable of the same name** on the pulled machine. If it is not set, that server is skipped with a warning; set the variable and run Sync again.
- RTK: if `rtk` is on PATH and the OpenCode plugin is missing, `rtk init -g --opencode --auto-patch` is run.

---

## ⚠️ 5. Gotchas

- Machine-specific paths in an MCP command (for example `C:\tools\x.exe`) are synced as-is and fail on a machine without them.
- `uvx`-based servers (for example `colab-mcp`) need uv: `winget install astral-sh.uv`.
- Remote servers need sign-in per machine: `opencode mcp auth <name>`.
- claude.ai cloud connectors (Gmail, Supabase and the like) belong to the claude.ai account and are not synced.
- Skills are not slash commands in OpenCode; ask for them by name or check `opencode debug skill`.
- `.agent-master/.gitattributes` sets `* -text` so Windows line-ending conversion does not make identical skills look different.
- Tested on one machine only: dry runs, and earlier a dummy skill/MCP round trip. The multi-machine pull path (installing a master-only skill, MCP server or plugin) is exercised by the first run on the second machine.

---

## 🔧 6. Upgrading RTK

Latest release: <https://github.com/rtk-ai/rtk/releases/latest>. Download `rtk-x86_64-pc-windows-msvc.zip`, verify its SHA256 against `checksums.txt`, back up the old `rtk.exe`, replace it, then:

```powershell
rtk --version
rtk init -g --show     # expect: OpenCode: plugin installed
```

---

<!-- agent:catalog:start -->
## 🧰 Skills and Agents

_Generated by `agent-sync` on every Sync / Push. Do not edit by hand._

**Skills.** Claude Code: type the `/command`, or just describe the task. OpenCode: ask for it by name ("use the graft skill"), without the `/` or plugin prefix.

🟢 made by me &nbsp; 🔵 downloaded. To mark a skill as mine, add its name to [`own-skills.txt`](../.agent-master/own-skills.txt).

| Claude Code command | Source | What it does |
|---|---|---|
| `/api-anything` | 🔵 | Get data from a website through its own requests instead of a browser or web search, from a shared catalog or by learning a missing operation in one call. |
| `/banner-design` | 🔵 | Design banners for social media, ads, website heroes, creative assets, and print. |
| `/brand` | 🔵 | Brand voice, visual identity, messaging frameworks, asset management, brand consistency. |
| `/design` | 🔵 | Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini AI), corporate identity program (50 deliverables, C... |
| `/design-system` | 🔵 | Token architecture, component specifications, and slide generation. |
| `/design-taste-frontend` | 🔵 | tasteskill 2.5.1, the anti-slop frontend skill. |
| `/frontend-design:frontend-design` | 🔵 | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. |
| `/graft` | 🔵 | This repo is indexed by graft/. For ANY task here, whether understanding how something works, finding where code lives, tracing what calls a symbol or what a... |
| `/impeccable` | 🔵 | Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens,... |
| `/ponytail:ponytail` | 🔵 | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. |
| `/ponytail:ponytail-audit` | 🔵 | Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. |
| `/ponytail:ponytail-debt` | 🔵 | List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. |
| `/ponytail:ponytail-gain` | 🔵 | Show ponytail's measured savings (code, cost, speed) from the benchmark. |
| `/ponytail:ponytail-help` | 🔵 | Quick reference for ponytail levels, skills and commands. |
| `/ponytail:ponytail-review` | 🔵 | Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. |
| `/reverse-engineer-anything` | 🔵 | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. |
| `/server-inventory` | 🟢 | Scan the user's servers (Tailscale, LAN, OCI VMs) over read-only SSH and report or update the private GitHub repo pratiks360/server-inventory, which records... |
| `/slides` | 🔵 | Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies. |
| `/superpowers:brainstorming` | 🔵 | You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything new, in s... |
| `/superpowers:diagnosing-superpowers` | 🔵 | Use when a superpowers session went wrong and your human partner wants to know why — repeated work, ignored plans, stumbles, poor results, a skill that didn'... |
| `/superpowers:dispatching-parallel-agents` | 🔵 | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies |
| `/superpowers:executing-plans` | 🔵 | Use when executing an implementation plan in the current session as the implementer yourself — your human partner chose inline execution, or no subagent tool... |
| `/superpowers:finishing-a-development-branch` | 🔵 | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work |
| `/superpowers:receiving-code-review` | 🔵 | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technic... |
| `/superpowers:requesting-code-review` | 🔵 | Use when completing tasks, implementing major features, or before merging to verify work meets requirements |
| `/superpowers:subagent-driven-development` | 🔵 | Use when executing implementation plans with independent tasks in the current session |
| `/superpowers:systematic-debugging` | 🔵 | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| `/superpowers:test-driven-development` | 🔵 | Use when implementing any feature or bugfix, before writing implementation code |
| `/superpowers:using-git-worktrees` | 🔵 | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists vi... |
| `/superpowers:using-superpowers` | 🔵 | Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions |
| `/superpowers:verification-before-completion` | 🔵 | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output... |
| `/superpowers:writing-plans` | 🔵 | Use when you have a spec or requirements for a multi-step task, before touching code |
| `/superpowers:writing-skills` | 🔵 | Use when creating new skills, editing existing skills, or verifying skills work before deployment |
| `/trader-alerts` | 🔵 | Price Alerts. Rings when a price, a stop or the opening bell hits. |
| `/trader-analyst` | 🔵 | The Earnings Analyst. Reads a company's reported numbers straight from SEC EDGAR (XBRL company facts from its 10-Qs and 10-Ks, plus the latest earnings 8-K a... |
| `/trader-broker` | 🔵 | Order Executor. Sends approved orders to your broker, paper trading by default, never without your yes. |
| `/trader-budget` | 🔵 | Budget Manager. Sizes every position to your budget and your max loss per trade. |
| `/trader-entry` | 🔵 | Entry Timer. Watches a setup bar by bar and tells you the moment to get in. |
| `/trader-exit` | 🔵 | Exit Planner. Sets your stop and your target before you enter, so you know when to get out. |
| `/trader-news` | 🔵 | News Monitor. Tracks breaking news on every stock you watch and flags what moves it: Yahoo Finance headlines per ticker, each company's 8-K filings on SEC ED... |
| `/trader-pelosi` | 🔵 | The Pelosi Tracker. Watches the stock trades members of Congress must disclose under the STOCK Act: reads the House Clerk's public Periodic Transaction Repor... |
| `/trader-risk` | 🔵 | Risk Manager. Checks every trade against your limits and stops anything over them, before it can reach the broker. |
| `/trader-scanner` | 🔵 | Chart Scanner. Scans thousands of charts for setups: opening-range breakouts, flags, oversold bounces. |
| `/trader-timemachine` | 🔵 | Time Machine. Replays every possible outcome of a trade before you risk a dollar: 10,000 simulated sessions plus every past time the setup fired. |
| `/ui-styling` | 🔵 | Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based v... |
| `/ui-ux-pro-max` | 🔵 | UI/UX design intelligence for web, mobile, and desktop. |

**Agents.** Claude Code: ask "use the `name` agent to ...". Built in: `general-purpose`, `Explore`, `Plan`. OpenCode: press Tab for Build / Plan, or type `@general` / `@explore`. The agents below are Claude Code only and are not synced.

| Agent | What it does |
|---|---|
| `impeccable-asset-producer` | Produces clean reusable raster assets from approved Impeccable mock references without redesigning the direction. |
| `impeccable-documenter` | Records DESIGN.md and its sidecar from a finished Impeccable build, deriving the design system from the shipped artifact rather than from intentions. |
| `impeccable-finish-reviewer` | Reviews a finished Impeccable build against its direction contract, the approved comp, and the chosen world's quality bar, returning an ordered list of mater... |
| `impeccable-manual-edit-applier` | Applies leased Impeccable live manual copy-edit batches to source and returns canonical Apply results. |
<!-- agent:catalog:end -->
