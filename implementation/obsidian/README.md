# Sediment Method: Obsidian implementation

For the method itself see [../../README.md](../../README.md). This folder shows how the method works in Obsidian: setup, settings, daily use and moving an existing vault.

> **Want to see it first?** Open [`examples/vault/`](examples/vault/) as a vault in Obsidian. It is a small, finished Sediment vault that shows every case: inbox captures, all note types, maps, origin markers, research flow, logs and attachments. [`examples/legacy-vault/`](examples/legacy-vault/) is the same knowledge before migration.

> **AI agents:** start at [`AI-START.md`](AI-START.md).

## Quick start

```bash
cd "<your vault>"
git clone https://github.com/tahayigitmelek/sediment-method.git .sediment-method
claude   # or open the vault folder in Antigravity, Codex, Cursor…
```

Then tell the agent:

```text
Read .sediment-method/implementation/obsidian/AI-START.md and follow it.
```

It installs Sediment into an empty vault, or migrates your existing vault step by step ([migration guide](MIGRATION-GUIDE.md)).

## Contents

- [Quick start](#quick-start)
- [What is in this folder](#what-is-in-this-folder)
- [The three stages in Obsidian](#the-three-stages-in-obsidian)
- [Setup: put the repo in your vault](#setup-put-the-repo-in-your-vault)
- [Migrating an existing vault](#migrating-an-existing-vault)
- [Installing into an empty vault](#installing-into-an-empty-vault)
- [Language and format](#language-and-format)
- [Obsidian settings](#obsidian-settings)
- [Vault structure](#vault-structure)
- [Agents and skills](#agents-and-skills)
- [Templates](#templates)
- [Daily use](#daily-use)
- [Undo](#undo)
- [Routine checklists](#routine-checklists)
- [Updating the repo](#updating-the-repo)
- [Troubleshooting](#troubleshooting)

## What is in this folder

```
implementation/obsidian/
├── README.md                     ← this file (for humans)
├── AI-START.md                   ← entry point for agents
├── MIGRATION-GUIDE.md            ← step-by-step guide to move an existing vault
├── examples/
│   ├── vault/                    ← a finished example vault (open it in Obsidian)
│   └── legacy-vault/             ← the same notes before migration
├── locales/
│   └── tr.md                     ← ready settings for a Turkish vault
├── migration/
│   ├── MIGRATION.template.md     ← template of the migration state file
│   └── MIGRATION.example.md      ← a migration in progress, handed from one AI to another
└── vault/                        ← scaffold copied to the vault root
    ├── AGENTS.md                 ← rules for every agent
    ├── CLAUDE.md                 ← for Claude Code: @AGENTS.md + @STANDARDS.md
    ├── STANDARDS.md              ← language, terms, titles, properties, attachments
    ├── Home.md                   ← entry map
    ├── Dashboard.md              ← live searches (```query blocks)
    ├── Research Inbox.md         ← raw capture of research topics
    ├── Research Backlog.md       ← cleaned-up research list
    ├── Logs/sediment-log.md      ← log of AI actions
    ├── Templates/                ← 15 templates
    └── .agents/skills/           ← sediment-settle, -triage, -audit, -migrate
```

There are no scripts. The agent does all the work by reading and editing Markdown files.

## The three stages in Obsidian

| Stage | In Obsidian |
|---|---|
| **Stream** (capture) | `Ctrl/Cmd+N` creates a timestamped note in `Inbox/`. Research topics go into `Research Inbox.md`, one line each. |
| **Settle** (place) | `/sediment-settle` for inbox notes, `/sediment-triage` for research lines, `/sediment-audit` once a month. |
| **Strata** (read) | `Home.md` → area maps → topic maps → notes, plus `Dashboard.md` and the graph view colored by origin. |

Strata has no file or skill of its own. It is the part of the vault you read: the layers that formed after settle.

## Setup: put the repo in your vault

Clone the repo into the vault root as a **hidden folder**. Obsidian does not index folders that start with a dot, so the repo's `README.md` and templates never show up as notes or cause name collisions.

```bash
cd "<vault root>"
git clone https://github.com/tahayigitmelek/sediment-method.git .sediment-method
```

Sediment does not need git in your vault; every change can be undone without it (see [Undo](#undo)). If your vault already uses git, keep it: add `.sediment-method/` to the vault's `.gitignore`, and commit before each skill run for an extra safety net. The migration never moves `.git/`.

## Migrating an existing vault

The whole vault moves into the Sediment structure: notes are split into atomic notes, get standard titles and frontmatter, move to their home folders and are placed in maps. Your text is never rewritten. The migration runs in small batches and saves its progress in `MIGRATION.md`, so you can stop at any time and continue later, even with a different AI.

In short:

1. Copy the whole vault outside the vault (the real backup).
2. Clone this repo as `.sediment-method/` (above).
3. Start an agent at the vault root and write: `Read .sediment-method/implementation/obsidian/AI-START.md and follow it.`
4. Answer its questions and approve its plans.

The full walkthrough, with a worked example, is in **[MIGRATION-GUIDE.md](MIGRATION-GUIDE.md)**.

## Installing into an empty vault

Clone the repo, start the agent at the vault root and point it at `AI-START.md`. The agent asks the language and format and installs the scaffold (migration Phase 2). Then apply the [Obsidian settings](#obsidian-settings) and press `Ctrl/Cmd+N`.

## Language and format

Everything is English by default. At the start the agent asks:

| Question | Default |
|---|---|
| Note language (the prose the AI writes, headings inside notes) | English |
| Technical terms | Canonical English terms |
| Titles: language and patterns | English patterns (`STANDARDS.md` §3.1) |
| Structural names (`Applications`, `Capture`, `Now`, `Done`…) | English |
| Agent replies | The language you write in |

The answers go into `STANDARDS.md` §2 and the scaffold's human-facing text (Home, Dashboard, research files, template headings) is translated. Rules, skills, property names, map names and map section headings stay English in every vault. A ready locale exists for Turkish (`locales/tr.md`); for other languages the agent proposes the values and you approve them.

## Obsidian settings

The agent never touches `.obsidian/`; you apply these settings. During a migration this list is copied into `MIGRATION.md`.

**Settings → Files and links**
- [ ] Default location for new notes → *In the folder specified below* → `Inbox`
- [ ] Excluded files → `Inbox/_trash/` and `Templates/` (keeps undo copies and templates out of search, graph and the quick switcher)
- [ ] New link format → **Shortest path when possible**
- [ ] Use `[[Wikilinks]]` → on
- [ ] Automatically update internal links → on
- [ ] Default location for new attachments → *In the folder specified below* → `Attachments`

**Settings → Core plugins**
- [ ] **Unique note creator** on · New file location `Inbox` · Unique prefix format `YYYYMMDDHHmm`
- [ ] **Templates** on · Folder `Templates` · Date format `YYYY-MM-DD`
- [ ] **Daily notes** on · New file location `Logs` · Date format `YYYY-MM-DD` · Template `Templates/Daily Log`
- [ ] **File recovery** on (for undo)
- [ ] **Bases** off (everything stays Markdown)
- [ ] Search, Bookmarks, Backlinks, Outgoing links, Properties view, Quick switcher on

**Settings → Hotkeys**
- [ ] *Unique note creator: Create new unique note* → `Ctrl/Cmd+N`

**Bookmarks**
- [ ] `Home.md`, `Research Inbox.md`, `Research Backlog.md`, `Dashboard.md`

**Graph view → Groups** (colors every node by its origin)
- [ ] `[origin:ai_generated]` → purple
- [ ] `[origin:mixed]` → orange
- [ ] `[type:map]` → blue

**Optional: Obsidian CLI** (Obsidian 1.12+). Settings → General → Command line interface → **Register CLI**, restart the terminal, test with `obsidian version`. With the CLI the agent moves and renames through Obsidian, which updates links. Obsidian must be running for the CLI to work.

## Vault structure

```
<vault>/
├── Home.md                     ← entry: area maps
├── Inbox/                      ← raw captures (timestamp names)
│   └── _trash/                 ← moved here instead of deleted; you empty it
├── Notes/
│   └── <Area>/
│       ├── <note>.md           ← notes whose home is the area map
│       └── <Topic>/<note>.md   ← notes whose home is a topic map (at most 2 levels)
├── Maps/
│   └── <Area>/
│       ├── <Area> MOC.md
│       └── <Area> <Topic> MOC.md
├── Logs/                       ← daily notes, debug logs, reports, sediment-log
├── Attachments/                ← root: landing zone
│   ├── images/  pdfs/  media/  files/
├── Templates/
├── Research Inbox.md · Research Backlog.md
├── STANDARDS.md · Dashboard.md · AGENTS.md · CLAUDE.md
├── .agents/skills/ · .claude/skills/
└── .sediment-method/           ← this repo (hidden, read-only)
```

Detailed rules: `vault/AGENTS.md` (agent rules) and `vault/STANDARDS.md` (standards).

## Agents and skills

| File | Read by |
|---|---|
| `AGENTS.md` | Antigravity, Codex, Cursor and other tools that support `AGENTS.md` |
| `CLAUDE.md` | Claude Code (imports `@AGENTS.md` and `@STANDARDS.md`) |
| `.agents/skills/<name>/SKILL.md` | Canonical skills (Antigravity) |
| `.claude/skills/<name>/SKILL.md` | Claude Code copy |

If your tool does not support skills, tell the agent to open `.agents/skills/<name>/SKILL.md` and follow it; `AGENTS.md` says so too.

| Skill | What it does | When |
|---|---|---|
| `sediment-settle` | Splits inbox notes, titles them, adds frontmatter, moves them home, adds them to maps, relinks old notes | Weekly, or when the inbox passes 15–20 notes |
| `sediment-triage` | Turns `Research Inbox.md` lines into clean items in `Research Backlog.md` | When research lines pile up |
| `sediment-audit` | Monthly maintenance report (erosion check): broken links, schema, wrong home, orphans, missing links, attachments… | Monthly |
| `sediment-migrate` | Migrates an existing vault step by step, resumable through `MIGRATION.md` | Once |

Every skill shows a plan first and waits for your approval. What needs approval is listed in `AGENTS.md` § Approval required.

After changing skills, update the Claude Code copy:

```bash
cp -R .agents/skills/. .claude/skills/
```

## Templates

The Templates core plugin fills `{{title}}` and `{{date}}`. Use **Templates: Insert template** from the command palette. Agents are the main users of templates; you do not need them when writing to the inbox.

| Template | When |
|---|---|
| `Concept`, `Howto`, `Troubleshooting`, `Snippet`, `Comparison`, `Decision`, `Reference` | Note types; settle applies the right one |
| `AI Draft` | A draft you asked an AI to write (`origin: ai_generated`, `status: raw`) |
| `AI Chat Import` | A note imported from an AI chat (`ai_source` filled) |
| `Research` | Notes on a research or a topic. For a note opened from a backlog link, add it by hand: **Insert template → Research**. |
| `Daily Log` | Daily note (applied by Daily notes) |
| `Debug Log` | A dated debugging session or incident |
| `Erosion Check Report` | The `sediment-audit` report |
| `Area Map`, `Topic Map` | New maps (used by the agent) |

## Daily use

**Capture.** `Ctrl/Cmd+N` → write → close. The note lands in `Inbox/` with a timestamp name. Do not think about title, place or format.

**Capture a research topic.** `Research Inbox.md` → one line under `## Capture`: `- k8s hpa custom metric?`. Works from your phone too (needs Obsidian Sync or iCloud).

**Triage.** When lines pile up, `/sediment-triage`. The agent turns each line into a clean title in the backlog, removes it from the inbox and logs the original line. If you wrote from your phone, wait for sync to finish.

**Research.** `Research Backlog.md` → click a link under **Now**. The note opens in `Inbox/` with its title ready. Add the `Research` template if you like.

**Settle.** `/sediment-settle` (for specific files: `/sediment-settle Inbox/202612040241.md`). The agent shows a plan table; answer `ok`, `all except 3` or `2: home should be Backend Caching MOC`. An untouched copy of every processed inbox file goes to `Inbox/_trash/`.

**Maintenance.** Monthly `/sediment-audit`. Pick the items to apply from the report.

## Undo

Every change can be undone without git:

1. **`Logs/sediment-log.md`:** every step of every action (old and new path for moves, the linked phrase for relinks, the original line for triage).
2. **`Inbox/_trash/`:** originals of processed inbox files and of split and merged notes.
3. **File recovery:** earlier versions of a note (Settings → File recovery → *View*). Obsidian Sync also keeps version history.
4. **During a migration:** the full copy outside the vault.
5. **If your vault uses git:** `git diff` and `git restore` as usual.

## Routine checklists

**Daily**
- [ ] Drop whatever comes to mind into the inbox with `Ctrl/Cmd+N`
- [ ] Drop research topics into `Research Inbox.md`, one line each

**Weekly (15–20 min)**
- [ ] `/sediment-settle`, approve the plan, answer the `[!question]`s
- [ ] `/sediment-triage`
- [ ] Update **Now** in the Research Backlog

**Monthly (15–20 min)**
- [ ] `/sediment-audit`, pick what to apply
- [ ] Read one map top to bottom and fix the order if needed
- [ ] Look into `Inbox/_trash/` and delete what you want

## Updating the repo

```bash
cd "<vault root>/.sediment-method" && git pull
```

Then ask the agent to apply the scaffold changes to the vault: `AGENTS.md`, `STANDARDS.md`, `CLAUDE.md`, `Templates/`, `.agents/skills/` (and the `.claude/skills/` copy). Your vault's `STANDARDS.md` has your language settings and glossary additions, so the agent must show the differences and ask, never overwrite.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The agent ignores the rules | It was not started at the vault root | Start it at the vault root. In Claude Code, `/context all` shows whether `CLAUDE.md` and `AGENTS.md` are loaded. |
| A new agent does not continue the migration | Stopped before Phase 2, the vault has no `AGENTS.md` yet | Point the agent at `.sediment-method/implementation/obsidian/AI-START.md` |
| Templates or trash copies show up in search | *Excluded files* not set | Add `Inbox/_trash/` and `Templates/` to Settings → Files and links → Excluded files |
| A file is marked `⏳` in `MIGRATION.md` | The previous agent stopped in the middle of it | The new agent checks and finishes it first (the skill does this) |
| Repo files show up as notes | The repo was cloned without the dot | Rename the folder to `.sediment-method` |
| `/sediment-settle` missing in Claude Code | Skills not copied to `.claude/skills/` | `cp -R .agents/skills/. .claude/skills/`, restart the session |
| Antigravity does not see a skill | Skill folder in the wrong place | The path must be exactly `.agents/skills/<name>/SKILL.md`. In the CLI: `/skills reload`. |
| `Ctrl/Cmd+N` does not create a timestamped note | The hotkey is still bound to *Create new note* | Hotkeys → *Unique note creator: Create new unique note* |
| A note opened from the backlog does not land in the inbox | *Default location for new notes* points elsewhere | Set it to `Inbox` |
| Links broken after a move | Links contained folder paths (`[[A/B/Note]]`) | Ask the agent to turn them into `[[Note]]` |
| Links broken after a rename | The file was renamed outside Obsidian | Use `obsidian rename …` while Obsidian runs, or ask the agent to rewrite the links |
| Two notes have the same name | Name uniqueness broken | Make one title more specific. `/sediment-audit` lists it under "Name collisions". |
| The AI changed your text | Fidelity violation | Restore with File recovery. Add a concrete example of what not to do to `AGENTS.md`. |
| `Research Inbox (conflicted copy).md` appeared | Phone and AI wrote at the same time | Merge the lines, delete the copy. Run triage after sync. |
| A Dashboard block is empty | Editing view is on | Results show in Reading view (`Cmd+E`) |
