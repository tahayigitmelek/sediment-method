---
name: sediment-triage
description: Turn the raw lines in Research Inbox.md into clean, deduplicated items in Research Backlog.md (proper note titles per STANDARDS.md, grouped by area, general concept before technology-specific children), then remove the processed lines and log their original text. Use when the user says triage, research inbox, sediment-triage, or asks to clean up research topics.
---

# Triage the research inbox

Follow AGENTS.md and STANDARDS.md at all times.

## Phase 1 — Read (no writes)
1. Read `STANDARDS.md`, `Research Inbox.md` and `Research Backlog.md`.
2. Scope: list items (`- ...`) under `## Capture` in `Research Inbox.md`. Ignore
   everything above that heading (instructions and examples) and empty `- ` lines.
3. Build an index of existing note titles and aliases (`Notes/**`, `Inbox/**`) and of the
   area headings in the backlog / area maps in `Maps/**`.
4. For each line decide:
   - DUPLICATE: same topic already open in the backlog, or a note already exists
     (compare meaning, not only words; any language). Say which one.
   - ITEM: a clean backlog item `- [ ] [[<title>]] — <reason>`:
     - title per STANDARDS.md (vault language §2.1, canonical terms, pattern per note
       type from §3.1, no `<Tech> - ` prefix); unique
       across the vault.
     - reason: the human's own words from the line (after `—` if present), lightly
       trimmed; never invent motivation. If the line has no reason, leave it empty.
     - split a line that holds a general concept AND a technology-specific application
       into a parent item and an indented child item.
     - area: the backlog heading matching an existing area map; otherwise `## Other`.
   - UNCLEAR: you cannot form a confident title. Do not guess.

## Phase 2 — Propose (no writes)
Show a table: `Inbox line | Action (ITEM / DUPLICATE / UNCLEAR) | Backlog item(s) | Area`.
Then list: new area headings needed, new glossary terms you would propose for
STANDARDS.md (approval required), and questions for UNCLEAR lines.
STOP and wait. Accept "ok", "all except 3", "2: title should be X".

## Phase 3 — Apply (only what was approved)
1. Check sync: re-read `Research Inbox.md`; if it changed since Phase 1 (e.g. a phone
   capture), only touch the approved lines.
2. Insert each ITEM under its area heading in `Research Backlog.md` (create the heading
   above `## Other` if approved). Children are indented one tab under their parent.
3. Remove processed lines (ITEM and DUPLICATE) from `Research Inbox.md`. Read and write
   the file in one step. Leave UNCLEAR lines in place with an indented
   `> [!question] <your question>` under them.
4. Append to `Logs/sediment-log.md` under `## YYYY-MM-DD HH:MM — sediment-triage`:
   `TRIAGE "<original line verbatim>" → [[<title>]]` (or `→ DUPLICATE of [[...]]`).
5. Log per AGENTS.md.

## Phase 4 — Report
Counts (items added, duplicates, unclear), areas touched, and the current `## Now`
items so the human can pick what to research next.
