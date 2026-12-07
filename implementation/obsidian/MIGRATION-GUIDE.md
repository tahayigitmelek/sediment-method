# Migration guide: move an existing Obsidian vault to Sediment

This guide is for you, the human. It explains what happens when an AI agent migrates your vault, what you need to do, and what you get at the end. The agent follows its own step-by-step procedure (`vault/.agents/skills/sediment-migrate/SKILL.md`); you do not need to read it.

## Contents

1. [What you get](#1-what-you-get)
2. [Before you start](#2-before-you-start)
3. [Start the migration](#3-start-the-migration)
4. [The phases](#4-the-phases)
5. [A worked example](#5-a-worked-example)
6. [What the conversation looks like](#6-what-the-conversation-looks-like)
7. [Switching to another AI half-way](#7-switching-to-another-ai-half-way)
8. [After the migration](#8-after-the-migration)
9. [If something goes wrong](#9-if-something-goes-wrong)
10. [Questions](#10-questions)

## 1. What you get

Every note ends up in the Sediment structure:

- notes that mixed several topics are **split** into one note per concept;
- every note gets a **clear title** and **frontmatter** (`type`, `status`, `origin`, `up`);
- every note moves to its **home folder** and is listed in one or more **maps**;
- dated notes go to `Logs/`, attachments get clean names and folders.

**Your text is never rewritten.** The agent only moves it, splits it and adds structure around it (titles, properties, headings, links).

```text
Before                                         After
──────                                         ─────
01 Backend/                                    Home.md
  01.01 Concurrency/                           Maps/Backend/Backend MOC.md
    01.01.001 Race conditions.md   ──split──►  Maps/Backend/Backend Concurrency MOC.md
    01.01.002 Postgres isolation.md            Notes/Backend/Concurrency/
  01.02 Redis/                                   Race condition.md
    Redis notes.md                 ──split──►    How to prevent race conditions in Spring.md
  HTTP codes.md                                  Isolation levels and race conditions in Postgres.md
02 Security/JWT.md                             Notes/Backend/Caching/
Daily/2026-11-28.md                ──log────►    How to do rate limiting in Redis.md
Pasted image 2026….png             ──attach─►    Why the Redis cache returns stale data after deploy.md
Untitled.md                                    Logs/2026-11-28 payment service double charge debug.md
                                               Attachments/images/redis-rate-limit-sliding-window.png
```

You can open both sides in Obsidian: [`examples/legacy-vault/`](examples/legacy-vault/) and [`examples/vault/`](examples/vault/).

## 2. Before you start

- [ ] **Make a full copy of the vault outside the vault.** Copy the folder or zip it. This is your real backup, even if your vault uses git or Obsidian Sync.
- [ ] **Pick an agent that can edit files**: Claude Code, Antigravity, Codex, Cursor or similar. It must be started in the vault folder.
- [ ] **Plan for time.** A few hundred notes takes several sessions. You can stop at any point and continue later.
- [ ] **Run one agent at a time.** Two agents writing the same state file at once will break it.
- [ ] *Optional:* turn on the [Obsidian CLI](README.md#obsidian-settings) and keep Obsidian open. The agent then moves and renames through Obsidian, which updates links for you.

Your vault uses git? That is fine. The migration never touches hidden folders (`.git/`, `.obsidian/`). Add `.sediment-method/` to your `.gitignore`.

## 3. Start the migration

```bash
cd "<vault root>"
git clone https://github.com/tahayigitmelek/sediment-method.git .sediment-method
claude    # or open the folder in Antigravity, Codex, Cursor…
```

Then write:

```text
Read .sediment-method/implementation/obsidian/AI-START.md and follow it.
```

The agent explains the plan in a few lines and asks you to confirm.

## 4. The phases

```mermaid
flowchart LR
    P0[0 Preflight<br/>backup, baseline,<br/>language] --> P1[1 Stage<br/>everything into<br/>backup_folder/]
    P1 --> P2[2 Install<br/>rules, templates,<br/>skills, Home]
    P2 --> P3[3 Inventory<br/>areas, maps,<br/>batch plan]
    P3 --> P4[4 Maps]
    P4 --> P5[5 Batches<br/>at most 15 notes]
    P5 -->|batches left| P5
    P5 --> P6[6 Leftovers]
    P6 --> P7[7 Verify<br/>and close]
```

| Phase | What happens | Your part |
|---|---|---|
| **0. Preflight** | The agent asks you to confirm the backup, counts your files, lists links that are already broken (the *baseline*), asks about [language and format](README.md#language-and-format) and creates `MIGRATION.md`. | Make the backup, answer the questions |
| **1. Stage** | Everything in the vault, except hidden folders, moves into `backup_folder/`. | – |
| **2. Install** | Rules, standards, templates, skills, `Home.md` and the folders are added and set to your language. | Apply the [Obsidian settings](README.md#obsidian-settings), tick them in `MIGRATION.md` |
| **3. Inventory** | The agent scans `backup_folder/` and proposes areas, maps, what to do with special files, a default `origin`, an approval mode and a list of batches. | Approve or change the plan |
| **4. Maps** | The approved maps are created with short descriptions. | – |
| **5. Batches** | Notes are processed in batches of at most 15: split, titled, moved home, added to maps. | Approve each batch plan (or only the exceptions) |
| **6. Leftovers** | What is still in `backup_folder/` is listed. | Decide per group |
| **7. Verify and close** | The agent checks structure and links (no new broken links compared with the baseline) and writes a summary. `MIGRATION.md` moves to `Logs/`. | Look through the vault, then delete `backup_folder/` yourself |

**Two ideas make this safe:**

- **`backup_folder/` is the queue.** A note that is still there has not been migrated yet. A migrated note leaves it. No note ever exists twice.
- **`MIGRATION.md` is the memory.** The agent writes to it after every file, so a stop in the middle loses at most one file, and the next agent knows which one.

## 5. A worked example

This is what happened to every file of [`examples/legacy-vault/`](examples/legacy-vault/).

| Legacy file | Action | Result in [`examples/vault/`](examples/vault/) | Why |
|---|---|---|---|
| `01.01.001 Race conditions.md` | SPLIT | `Race condition` + `How to prevent race conditions in Spring` | A general concept and its Spring application are separate notes |
| `01.01.002 Postgres isolation.md` | SINGLE | `Isolation levels and race conditions in Postgres` | One concept; the title now says what is inside |
| `Redis notes.md` | SPLIT | `How to do rate limiting in Redis` + `Why the Redis cache returns stale data after deploy` | Two unrelated topics in one file; `#redis` became `tags: [redis]` |
| `HTTP codes.md` | SINGLE | `HTTP status code cheat sheet` | Reference type, home is the area map |
| `JWT.md` | SINGLE, `ai_generated` | `How JWT works` | It started with "Sure! Here's…", so the agent asked; you confirmed it came from ChatGPT |
| `Sessions.md` | SINGLE | `Session-based authentication` | |
| `testing.md` | SPLIT | `Test pyramid` + `How to test race conditions in Spring` | General testing goes to the Testing area, Spring testing to `Backend Testing MOC` |
| `Daily/2026-11-28.md` | LOG | `Logs/2026-11-28 payment service double charge debug` | A dated debug session; `## Extracted` links the concept notes it led to |
| `Pasted image 20261120101500.png` | ATTACH | `Attachments/images/redis-rate-limit-sliding-window.png` | Standard name, caption added under the embed |
| `attachments/race condition timeline.svg` | ATTACH | `Attachments/images/race-condition-timeline.svg` | |
| `Templates/Meeting.md` | SKIP | stays in `backup_folder/` | An old template; you chose not to keep it |
| `Architecture.canvas` | SKIP | stays in `backup_folder/` | Sediment uses Markdown only. The other option was to redraw it as Mermaid. |
| `Untitled.md` | SKIP | stays in `backup_folder/` | Empty |

Things worth noticing:

- **Old numbers set the order once.** `01.01.001` came before `01.01.002`, so `Race condition` sits above the Postgres note in the map. Then the numbers disappear.
- **Old folders are a hint, not a rule.** `03 Testing/testing.md` was split across two maps, because testing concepts and Spring testing belong in different places.
- **Links are kept.** `[[01 Backend/01.01 Concurrency/01.01.001 Race conditions|race conditions]]` in `testing.md` became `[[Race condition|race conditions]]`: same words, new target.
- **A known broken link stays known.** `[[Cache invalidation]]` was broken before the migration. It is in the baseline, so the agent does not count it as damage. The first erosion check offered it as a research item.

The full record is in [`examples/vault/Logs/sediment-log.md`](examples/vault/Logs/sediment-log.md) and [`examples/vault/Logs/2026-11-30 migration.md`](examples/vault/Logs/2026-11-30%20migration.md).

## 6. What the conversation looks like

**Phase 3, the plan.** The agent shows something like this:

```text
Areas (3)
  Backend   — Server-side development: concurrency, caching, testing and service decisions.
  Security  — Authentication, authorization and protecting APIs.
  Testing   — General testing concepts.

Topic maps (4)
  Backend Concurrency MOC   ← 01 Backend/01.01 Concurrency
  Backend Caching MOC       ← 01 Backend/01.02 Redis
  Backend Testing MOC       ← part of 03 Testing   (up: Backend MOC, Testing MOC)
  Security Authentication MOC ← 02 Security

Special files: Daily/ → Logs/ · Templates/Meeting.md → keep in backup_folder/ · Architecture.canvas → ?
Default origin: human_generated (JWT.md looks pasted from an AI chat → ask)
Approval mode: per batch
Batches: 1) Concurrency + testing (3)  2) Redis, HTTP codes, Daily (3)  3) Security (2)

Questions
  1. Architecture.canvas: redraw as Mermaid, or leave it in backup_folder/?
  2. JWT.md: did this come from an AI chat?
```

You answer in plain words:

```text
ok. 1: leave it. 2: yes, ChatGPT.
```

**Phase 5, a batch.** Before each batch you see the plan:

| File | Action | Resulting title(s) | type | Home map | Other maps |
|---|---|---|---|---|---|
| `01.01.001 Race conditions.md` | SPLIT | Race condition · How to prevent race conditions in Spring | concept · howto | Backend Concurrency MOC | – |
| `01.01.002 Postgres isolation.md` | SINGLE | Isolation levels and race conditions in Postgres | concept | Backend Concurrency MOC | – |
| `03 Testing/testing.md` | SPLIT | Test pyramid · How to test race conditions in Spring | concept · howto | Testing MOC · Backend Testing MOC | – |

Short answers work: `ok`, `all except 2`, `3: home should be Testing MOC`.

If the plans look right after a few batches, switch to **exceptions only**: the agent then asks only about merges, new maps and unclear files.

## 7. Switching to another AI half-way

A big vault can outlast one AI's context or token limit. That is planned for.

1. Before it stops, the agent writes a **Handoff** entry in `MIGRATION.md`: what is done, what is in progress, the exact next step.
2. You open another agent (the same tool in a new session, or a different tool) at the vault root.
3. After Phase 2, the vault has `AGENTS.md`, which tells every agent: *if `MIGRATION.md` exists, read it first*. The new agent continues on its own. Before Phase 2, point it at `AI-START.md` again.
4. If a file is marked `⏳`, the new agent checks what was already done for it and finishes it first.

See [`migration/MIGRATION.example.md`](migration/MIGRATION.example.md): Claude Code stopped in the middle of a file, and the `⏳` line plus the handoff told Antigravity exactly how to continue.

Decisions you approved (areas, maps, the default origin) are written under `## Decisions`. Every later agent must follow them, so you do not answer the same questions twice.

## 8. After the migration

- [ ] Open `Home.md` and click through a few maps. Do the areas make sense to you?
- [ ] Read one topic map from top to bottom and fix the order by hand if needed.
- [ ] Look at the notes with `origin` missing or `status: raw` in `Dashboard.md`.
- [ ] Delete `backup_folder/` when you are happy. The agent never does this.
- [ ] Run `/sediment-audit` for the first erosion check.
- [ ] Keep your external backup for a few weeks.

From now on you use Sediment as usual: capture with `Ctrl/Cmd+N`, settle weekly. See [Daily use](README.md#daily-use).

## 9. If something goes wrong

| Problem | What to do |
|---|---|
| You do not like a batch result | Tell the agent which notes are wrong. Every step is in `Logs/sediment-log.md` (old and new paths), and split originals are in `Inbox/_trash/`, so it can undo them. |
| The agent changed your words | Restore the note with File recovery (Settings → File recovery → View), or take the text from the original in `Inbox/_trash/` or your backup. Tell the agent; this breaks a hard rule. |
| A new agent does not continue | It was started outside the vault root, or before Phase 2. Start it at the vault root and point it at `AI-START.md`. |
| `MIGRATION.md` looks broken | Two agents probably ran at the same time. Stop both, fix the file by hand from `Logs/sediment-log.md`, then continue with one. |
| You want to start over | Delete the vault folder's contents and restore your external backup. |

## 10. Questions

**Do I have to migrate everything at once?** No. Stop whenever you want. Notes not migrated yet stay in `backup_folder/` and keep working as before; their links still resolve by name.

**What if I keep writing notes during the migration?** Write them as usual with `Ctrl/Cmd+N`. They land in `Inbox/` and the next settle places them.

**Will my links break?** The agent rewrites every link when it renames a note, in `backup_folder/` too. At the end it compares broken links with the baseline from Phase 0; there must be no new ones.

**My notes are in Turkish (or another language).** Choose it in Phase 0. Titles and the AI's own text follow your language; technical terms stay in their usual English form. A ready Turkish setting is included (`locales/tr.md`).

**What happens to tags?** Technology tags (`#redis`, `#python`) move to the `tags` property. Topic tags are replaced by maps; the agent proposes the mapping in Phase 3.

**What about canvases, Excalidraw drawings and Bases?** Sediment keeps everything in Markdown. The agent can redraw them as Mermaid diagrams or tables (with your approval), or leave them in `backup_folder/`.
