---
name: sediment-migrate
description: Migrate a whole existing Obsidian vault into Sediment, step by step and resumable across agents (backup_folder staging, scaffold install, inventory, maps, batches of notes split into atomic notes, verify). Progress lives in MIGRATION.md. Use when the user says migrate or sediment-migrate, or whenever MIGRATION.md exists at the vault root.
---

# Migrate a vault to Sediment

You may be the first agent on this migration or the fifth. **`MIGRATION.md` at the vault
root is the only state.** Never rely on memory or on the chat history of another tool.

## 0. Before anything (every session)
1. If `MIGRATION.md` exists: read it completely. Go to the step under **Next**. If a file
   in the current batch is marked `⏳`, check what already exists for it (notes listed
   next to it, the file still in `backup_folder/` or not) and finish it before anything else.
2. If it does not exist: start at Phase 0.
3. Read `AGENTS.md` and `STANDARDS.md` (once they exist, from Phase 2 on). Until then
   read them from `.sediment-method/implementation/obsidian/vault/`.

## Rules for the whole migration
- **Write state as you go.** Update `MIGRATION.md` after EVERY file, not at the end of a
  batch: mark `⏳` before touching a file, `✓` with the resulting notes when done. If you
  are stopped mid-batch, the next agent loses at most one file.
- **`backup_folder/` is the queue.** A legacy file still in `backup_folder/` is not
  migrated. Single notes are moved out (never copied), so no note exists twice.
- **Never delete.** Split and merged originals go to `Inbox/_trash/`. `backup_folder/`
  is deleted by the human at the end, never by you.
- **Fidelity.** The human's text is moved verbatim. You add structure only (title,
  frontmatter, headings, wikilinks) and split text into atomic notes (AGENTS.md).
- **Links never break.** On rename, rewrite `[[Old]]`, `[[Old|`, `[[Old#`, `![[Old` in
  every `.md` file, `backup_folder/` included (Obsidian CLI `rename` does this). When a
  note is split, point links to the original at the most relevant part and log it.
- **Decisions are binding.** What the human approved under `## Decisions` holds for every
  later agent. Change it only with new approval, and write the change there.
- **Stopping.** When you are about to stop (context or token limit, the human ends the
  session), write a `## Handoff` entry: date, your tool/model, what is done, what is in
  progress, the exact next action. Then stop.
- Log every action in `Logs/sediment-log.md` under `## YYYY-MM-DD HH:MM — sediment-migrate`
  (from Phase 2 on), as AGENTS.md says.

## Phase 0 — Preflight (read-only)
1. Confirm you were started at the vault root (it contains `.obsidian/`) and that
   `.sediment-method/` exists.
2. Ask the human to copy the WHOLE vault folder somewhere outside the vault (or zip it)
   and to confirm. Do not continue without this confirmation, even if the vault uses
   git: the copy is the backup you can trust.
3. Count top-level items, `.md` files and other files. Create `MIGRATION.md` from
   `.sediment-method/implementation/obsidian/migration/MIGRATION.template.md`; fill in the
   date, your tool/model and the counts.
4. **Broken-link baseline.** List the links that are already broken now, before anything
   moves, and write them under `## Baseline` in `MIGRATION.md`. Phase 7 compares against
   this list. (Measured later, links broken by your own moves would look "old".)
5. **Language and format.** Ask the human, one question at a time, with English as the
   default for each answer:
   - Note language: the language of the prose you write and of headings inside notes.
   - Technical terms: keep canonical English terms (recommended) or translate them.
   - Titles: language and patterns. Show the English patterns of `STANDARDS.md` §3.1 and,
     if a locale exists for the chosen language
     (`.sediment-method/implementation/obsidian/locales/<code>.md`), its patterns.
   - Structural names (`STANDARDS.md` §2.4): English or localized.
   - Your replies: the language the human writes in, or a fixed one.
   Write the answers under `## Decisions › Language and format`. Tick Phase 0.

## Phase 1 — Stage the old vault
1. Create `backup_folder/`.
2. Move every top-level item into it EXCEPT hidden items (any name starting with `.`:
   `.obsidian/`, `.sediment-method/`, `.git/`, `.trash/`, `.claude/`…), `backup_folder/`
   and `MIGRATION.md`. Use plain moves: names stay the same, so name-only links keep
   resolving. Links with a folder path (`[[Old folder/Note]]`) stop resolving; they are
   rewritten as `[[Note]]` when their note is migrated.
3. Write the list of moved top-level items into `MIGRATION.md`. Tick Phase 1.

## Phase 2 — Install the scaffold
1. Copy everything in `.sediment-method/implementation/obsidian/vault/` (hidden folders
   included) to the vault root. Never overwrite a file that exists; report it instead.
2. Create the folders: `Inbox/_trash/`, `Notes/`, `Maps/`, `Logs/`,
   `Attachments/images/`, `Attachments/pdfs/`, `Attachments/media/`, `Attachments/files/`.
3. Copy `.agents/skills/` to `.claude/skills/` (Claude Code reads only that one).
4. Apply `## Decisions › Language and format` (skip if everything is English): fill
   `STANDARDS.md` §2.1, §2.3 and §2.4, the title patterns of §3.1 and the "Do not use"
   column of the glossary from the locale if one exists, otherwise propose the values
   and get approval. Translate the human-facing text of `Home.md`, `Dashboard.md`,
   `Research Inbox.md`, `Research Backlog.md` and the note headings of `Templates/` into
   the note language, using the structural names of §2.4. Never translate `AGENTS.md`,
   the skills, property names or values, map names or map section headings.
5. The human applies the Obsidian settings (you never edit `.obsidian/`). Paste the
   checklist from `.sediment-method/implementation/obsidian/README.md` § Obsidian
   settings into `MIGRATION.md` and ask the human to tick it. Continue meanwhile.
6. Tick Phase 2. From now on every new agent session loads `AGENTS.md`, which points here.

## Phase 3 — Inventory and plan (read-only, except writing the plan)
1. Scan `backup_folder/` and write `Logs/YYYY-MM-DD migration inventory.md`
   (`type: log`): folder tree (3 levels) with note counts; file types; notes with
   frontmatter or tags and which keys; numbered names (`01 Foo`); daily notes and other
   dated files; duplicate names; links with folder paths; attachments and where they are
   used; `.canvas`, `.excalidraw`, `.base` files; old templates; very long notes that
   likely hold several concepts.
2. Propose the plan, in the human's language:
   - **Areas** (5–12) and **topic maps** with a one-line description each. Legacy
     folders are a hint, not a rule: group by concept. Topics that cut across areas
     (Testing, Performance) get their own area (AGENTS.md "Home rule").
   - **Mapping:** each legacy folder → its target map(s). Numbered names give the
     reading order inside maps.
   - **Special files:** daily/dated notes → `Logs/` (`type: log`); old templates → keep
     in `backup_folder/` or adapt; `.canvas`/`.excalidraw`/`.base` → rewrite as Markdown
     (mermaid, tables) with approval, or keep in `backup_folder/`.
   - **Default `origin` for legacy notes:** `human_generated` or empty (the audit then
     lists them). Notes that clearly came from an AI chat → ask per note.
   - **Approval mode:** `per batch` (show the plan of each batch, wait) — the default —
     or `exceptions only` (apply single-note moves without asking; still ask for
     merges, new maps and anything unclear).
   - **Batch list:** batches of at most 15 notes, grouped by legacy folder, in an order
     that builds general concepts before specific ones.
3. After approval, write `## Decisions` and `## Batches` in `MIGRATION.md`. Tick Phase 3.

## Phase 4 — Maps
1. Create every approved map from `Templates/Area Map.md` / `Templates/Topic Map.md`
   with `description`, `folder`, `up`; create its folder under `Notes/`.
2. List area maps in `Home.md` and topic maps in their parent maps, each line as
   `- [[<Map>]] — <description>`. Tick Phase 4.

## Phase 5 — Batches (repeat until the batch list is done)
For the batch under **Next**:
1. Copy its file list into `## Current batch` as `- [ ] backup_folder/<path>`.
2. Read the files. For each decide, like `sediment-settle` Phase 1: SINGLE (one concept),
   SPLIT (several concepts, or general + specific), LOG (dated work log), MERGE (same
   concept as an existing note), ATTACHMENT, SKIP (stays in `backup_folder/`, with the
   reason), UNCLEAR (goes to `Inbox/` for a later settle). Title per STANDARDS.md,
   home map, other maps and section, relinks. A title must be unique across the vault,
   `backup_folder/` included: if a legacy file not yet migrated has the same name, it is
   probably the same concept, so plan a MERGE or a more specific title.
3. Approval mode `per batch`: show the table
   `File | Action | Resulting title(s) | type | Home map | Other maps` and wait.
   Mode `exceptions only`: show only merges, new maps, SKIP and UNCLEAR, and wait for those.
4. Apply file by file, and update `MIGRATION.md` after each one:
   - mark `⏳`;
   - SINGLE: rename to the title (links rewritten), add frontmatter (`status: settled`
     or `raw` if thin; `origin` per Decisions), keep the body, add wikilinks, move to
     `Notes/<home folder>/`;
   - SPLIT: create each part in its home with its own frontmatter, the original text
     distributed verbatim; parts link each other; rewrite links to the original; move
     the original to `Inbox/_trash/`;
   - LOG: rename `YYYY-MM-DD <topic>`, `type: log`, move to `Logs/`;
   - MERGE: append verbatim under `## <label> (YYYY-MM-DD)` of the existing note,
     original to `Inbox/_trash/`;
   - attachments the file uses: rename and move per STANDARDS.md §7, update embeds;
   - add every resulting note to its maps (right section and position) and apply relinks;
   - mark `✓ → [[Note A]], [[Note B]]`.
5. Batch done: check the links of the touched files; replace `## Current batch` with one
   line under `## Batches` (`✓ Batch N — X files → Y notes`); set **Next**.
6. If 5+ notes need a map that does not exist, propose it (approval), then add it to
   `## Decisions` and create it as in Phase 4.

## Phase 6 — Leftovers
List what is still in `backup_folder/` (SKIP files with reasons, unused attachments,
anything missed). Ask the human per group: migrate, move to `Inbox/`, or leave for
deletion. Tick Phase 6.

## Phase 7 — Verify and close
1. Run the structure checks of `sediment-audit` Phase 1 on the whole vault. Compare broken
   links with the `## Baseline` of Phase 0: there must be no new ones.
2. Write the final summary into `MIGRATION.md`: notes created, splits, merges, logs, maps,
   notes without `origin`, open questions.
3. Tell the human: check the vault, then delete `backup_folder/` yourself, and run
   `sediment-audit` for the remaining fixes.
4. Close: set `type: log` in `MIGRATION.md` and move it to `Logs/YYYY-MM-DD migration.md`.
   Without `MIGRATION.md` at the root, later sessions no longer resume the migration.
