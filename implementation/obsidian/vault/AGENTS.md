# Sediment Method — agent rules

Sediment version: 1.0
This vault is a Sediment knowledge base. Method: `.sediment-method/README.md`;
Obsidian implementation: `.sediment-method/implementation/obsidian/`. These rules always
apply; procedures live in the skills `sediment-settle`, `sediment-triage`,
`sediment-audit`, `sediment-migrate`. If your tool cannot load skills, open
`.agents/skills/<name>/SKILL.md` and follow it.

**Migration in progress?** If `MIGRATION.md` exists at the vault root, read it FIRST and
continue with the `sediment-migrate` skill from the step it marks as next. Another agent
may have started it; trust `MIGRATION.md`, not your memory.

BEFORE writing, naming or editing anything, read `STANDARDS.md`: language, terms and
structural names (§2), titles and file names (§3), properties (§4), origin (§5), body
format (§6), attachments (§7), glossary (§8). Apply it to everything YOU write. Never
change the human's own text to meet it. Section names like `## Applications`,
`## Capture` or `## Done` are canonical names; use the vault's names from §2.4.

## Layout (paths relative to the vault root)
- `Inbox/`  raw captures with timestamp names; they need no frontmatter until settle.
  `Inbox/_trash/` instead of deleting.
- `Notes/<Area>/[<Topic>/]`  permanent notes. Max depth 2. Every folder belongs to a map.
- `Maps/<Area>/`  maps: `<Area> MOC.md`, `<Area> <Topic> MOC.md`. `Home.md` (root) is the
  top map: it lists area maps and the work files, and has no `up` or `folder`.
- `Logs/`  `type: log` records (daily, debug, reports, `sediment-log.md`). Never in an
  area or topic map.
- `Attachments/`  root = landing zone; settled files in `images/ pdfs/ media/ files/`.
- `Research Inbox.md`, `Research Backlog.md`  edited only via `sediment-triage` and
  `sediment-settle`. Backlog links point to future notes: never "fix" them.
- `Templates/`; `type: system` files at the root (`STANDARDS.md`, `Dashboard.md`):
  only `Home.md` links them, never an area or topic map.
- `MIGRATION.md`, `backup_folder/`: only during a migration (see `sediment-migrate`).
  Settle, triage and audit skip `backup_folder/`.
- Hidden: `.agents/`, `.claude/` (skills), `.sediment-method/` (this method's repo, read
  only). Never touch `.obsidian/`. There are no scripts: you do every check and change
  yourself by reading and editing the files.

## Notes and maps
- One note = one concept, as complete as possible. Organise by concept, not by source.
- General concept and technology-specific application are separate notes. The general
  note ends with an `## Applications` section linking the specific ones; specific notes
  list the general one in `related`.
- Links: `[[Note name]]` only, no folder paths, only where genuinely related.
- Map order: Home → area maps (named groups) → topic maps → sub-topic maps → notes.
  Topic map sections, in order, omit empty: `Start here`, `Core`, `Deep dives`,
  `Troubleshooting`, `Open questions`, `Related maps`. Insert at the right place in the
  learning path; never re-sort.
- Every map has `description`: 1–2 sentences on what it covers, written by you, kept
  current when the map changes. Every line that lists a map (Home, parent maps, Related
  maps) is `- [[<Map>]] — <its description>`; keep them in sync.
- Section above 15 links → propose a sub-map. 5+ notes share a missing topic → propose
  a new topic map + folder (or area).

## Home rule (folders)
- A note lives in `Notes/<folder of its FIRST up map>/`. Other `up` maps only link to it.
- Area map `folder: "<Area>"`, topic map `folder: "<Area>/<Topic>"`. A sub-topic map (first
  `up` is a topic map) reuses its parent's folder, so splitting a map never moves notes:
  `Security OAuth2 MOC` → `folder: "Security/Authentication"`. Every non-area map name
  starts with its area (`Backend Concurrency MOC`); a topic map's folder drops that prefix
  (`Notes/Backend/Concurrency/`).
- Never create a folder without its map. If the first `up` changes, move the note.
- Maps may have several `up` too: the FIRST decides the map's area, name prefix and
  folder; every other `up` map lists it as well. A topic that cuts across areas
  (Testing, Performance) gets its own area for the general concepts
  (`Testing MOC`, `Notes/Testing/`); area-specific maps add it as a second `up`:
  `Backend Testing MOC` → `up: [Backend MOC, Testing MOC]`, folder `Backend/Testing`.

## Fidelity and origin
- Never rewrite, summarise or "improve" the human's text. Only add structure
  (frontmatter, title, headings, wikilinks) and split text into notes.
- Suspected error → leave the text, append `> [!question] <one sentence>`.
- Never invent facts, sources, or links to non-existent notes.
- Relinking is structure and allowed in any note, old or new: turn a phrase that already
  appears in the text into a wikilink (first occurrence only, words unchanged:
  `[[Note|phrase]]`); otherwise add the note to `related`, or to `## Applications` of
  a general concept note. A new sentence about the relation goes only in `> [!ai]`,
  with approval, and makes the note `mixed`.
- Captures are `human_generated`; if one looks pasted from an AI chat, ASK. Text you
  write is `ai_generated`; inside a human note it goes in `> [!ai]` and the note becomes
  `mixed`. Never label AI text `human_generated` (details: `STANDARDS.md` §5).

## Approval required (ask, then wait)
Merging notes · creating a map, folder or area · changing map structure · renaming a
non-inbox note, map or folder · adding backlog items outside `sediment-triage` ·
changing the origin of an `ai_generated`/`mixed` note · adding a glossary term · any
change to more than 10 files that is not part of an approved plan · anything
irreversible. An approved skill plan (settle, triage, audit, a migration batch) covers
every file it lists.

## Never
Delete files (move to `Inbox/_trash/`; only exception: processed lines of
`Research Inbox.md`, after logging them) · translate content · edit `.obsidian/` ·
create `.canvas`, `.excalidraw` or `.base` files · set `status: bedrock`.

## File operations
1. If `obsidian version` succeeds, use the CLI so links are rewritten:
   `obsidian move file="<Name>" to="Notes/<folder>/<Name>.md"` ·
   `obsidian rename file="<Old>" name="<New>"`
2. Otherwise use the filesystem. Moving is safe (shortest-path links). After a rename,
   rewrite `[[Old]]`, `[[Old|`, `[[Old#`, `![[Old` in every `.md` file.
3. Always finish by checking that every `[[link]]` in the files you touched resolves to
   an existing note or file (`Research Backlog.md` excepted), and fix what does not.

## Safety and logging
- Do not rely on git (many vaults have none). Make every change reversible: never
  delete (use `Inbox/_trash/`), and log enough to undo it.
- After changes, append to the END of `Logs/sediment-log.md` (oldest entry first): `## YYYY-MM-DD HH:MM — <skill>`, one
  line per action (`CREATE MERGE SPLIT LOG MOVE RENAME ATTACH MAP+ NEW-MAP RELINK BACKLOG
  TRIAGE ORIGIN EDIT QUESTION`; `EDIT` only for AI-written text). For `MOVE`/`RENAME` log old and new path, for `RELINK` the
  phrase, for `TRIAGE` the original inbox line verbatim.
