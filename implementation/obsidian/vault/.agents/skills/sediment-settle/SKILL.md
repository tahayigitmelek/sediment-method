---
name: sediment-settle
description: Settle raw notes from Inbox/ into the Sediment knowledge base (split, title, frontmatter incl. origin, link, add to maps, move to the home folder, update the research backlog). Use when the user says settle, process inbox, sediment-settle, or asks where an inbox note belongs.
---

# Settle the inbox

Follow AGENTS.md at all times. Scope: the files the user named; if none, every `.md`
directly in `Inbox/` (not `_trash/`). If more than 15 files, take the oldest 15 and say so.

## Phase 1 — Read (no writes)
1. Read every inbox file in scope.
2. Read `STANDARDS.md`. Build an index: every map in `Maps/**` (name, `folder`, `up`,
   section headings, links) and every note in `Notes/**` (title, `aliases`, `up`,
   `origin`). For large vaults, search (grep key terms) instead of reading every note.
   Read the open items of `Research Backlog.md`.
3. For each inbox note decide:
   - kind: single concept / several concepts (SPLIT) / general + specific (SPLIT) /
     dated work log (LOG)
   - overlap: search existing notes by meaning, aliases and key terms, in any language.
     Strong overlap → MERGE proposal instead of a new note.
   - title per STANDARDS.md (replaces the timestamp name; notes created from the backlog
     keep their title unless it breaks a naming rule). Check it is unique across the
     vault; on a collision make it more specific or propose a MERGE.
   - origin: captures are `human_generated`; drafts the human asked you to write are
     `ai_generated`; if a capture looks pasted from an AI chat, add it to the questions.
   - home map (first `up`) → folder; other maps; exact section and position in each map.
   - new map/folder/area needed? Only per AGENTS.md thresholds, as a proposal.
   - 0–5 related existing notes to link FROM the new note; matching backlog item;
     backlog proposals.
   - relink: up to 3 existing notes that should link TO the new note (see AGENTS.md
     "Relinking"): for each, the exact phrase to turn into a link, or `related`, or
     `## Applications`.

## Phase 2 — Propose (no writes)
Show the human, in their language:
1. Table: `Inbox file | Action | Resulting title(s) | type | origin | Home map → folder | Other maps | Approval?`
2. Relink list: `Existing note → how (phrase / related / Applications) → new note`.
   Applied with the plan; the human may strike items.
3. Numbered questions: everything in AGENTS.md "Approval required", plus anything ambiguous.
Then STOP and wait. Accept answers like "ok", "all except 3", "2: home should be X".

## Phase 3 — Apply (only what was approved)
For each approved item, first copy the inbox file unchanged to `Inbox/_trash/` (same
name). This is the undo copy; the human empties the trash whenever they want.
1. CREATE: rename the inbox file to its title, write the frontmatter (status `settled`,
   or `raw` if too thin; `origin` as decided), keep the body verbatim (only structure
   added), add wikilinks,
   then move it to `Notes/<home folder>/` per AGENTS.md "File operations".
   ATTACH: for every embed/link in the note that points to a file in the `Attachments/`
   root, rename it per STANDARDS.md 7.3 (`<note-topic>-<description>.<ext>`), move it to
   `Attachments/<images|pdfs|media|files>/`, update the embed, and add a caption line
   under images. No approval needed (same as renaming inbox notes).
   SPLIT: one file per concept in `Inbox/`, each linking its siblings; then move each
   home; remove the original from `Inbox/` after all parts exist (its copy is in the trash).
2. MERGE: append the new content verbatim under `## <short label> (YYYY-MM-DD)` in the
   existing note; add aliases/related; if the two origins differ, set the note to
   `mixed` (AI-written parts inside `> [!ai]`); remove the inbox file (its copy is in the trash).
3. LOG: rename to `YYYY-MM-DD <topic>`, move to `Logs/`, add the frontmatter of
   `Templates/Debug Log.md` (do NOT restructure the human's text into its headings),
   and fill `## Extracted` with links to the concept notes created from it.
   Research notes (made from `Templates/Research.md`): keep their headings; propose
   every open item under `## Open items` as a backlog item.
4. NEW MAP (if approved): create it from `Templates/` with `folder`, `up` and
   `description`, create its folder under `Notes/`, link it as
   `- [[<Map>]] — <description>` from its parent map (or `Home.md` for a new area), and
   move notes whose home it becomes.
5. MAP+: insert `- [[Title]]` into each chosen map section at the chosen position.
   RELINK: apply the relink list to the existing notes; change no words of their text.
   If a map's scope changed, update its `description` and every line that lists it.
6. BACKLOG (`Research Backlog.md`): tick items matched by a settled note and move them
   to `## Done` with today's date. Add approved new items under the right area
   heading as `- [ ] [[<title>]] — <reason>`, children indented under the general
   concept. Proposals come from `> [!question]` callouts, `Open questions` sections and
   `## Open items` of research notes; never add them without approval.
7. Check the files you touched: links resolve, each moved note is in its home folder
   and listed in every map of its `up`; fix anything this run introduced.
8. Log per AGENTS.md.

## Phase 4 — Report
Short summary: counts per action and per origin, maps touched, backlog changes, open
`[!question]`s. If `Research Inbox.md` has waiting lines, suggest `/sediment-triage`.
