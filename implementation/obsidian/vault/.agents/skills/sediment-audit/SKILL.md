---
name: sediment-audit
description: Monthly Sediment erosion check — integrity, structure and hygiene report (broken links, name collisions, schema, missing origin, wrong home, lost and orphan notes, unlinked or oversized maps, big folders, duplicates, non-standard terms, missing links, raw notes, backlog and research inbox, trash), then apply what the user approves. Use when the user says audit, erosion check, or sediment-audit.
---

# Erosion check

Follow AGENTS.md. Phases 1–2 are read-only except for writing the report.

## Phase 1 — Collect
No scripts: read the files yourself. For large vaults, use search (grep for `[[`,
frontmatter keys) instead of opening every note.
1. Structure checks:
   - Broken links: `[[...]]` / `![[...]]` pointing to no existing note or file. Skip
     `Research Backlog.md`, `Research Inbox.md`, `Logs/sediment-log.md` (a history: it
     names old and future notes), `Templates/`, `Inbox/_trash/`, `backup_folder/` and code.
     A broken link listed in a closed migration's `## Baseline` is reported as "known".
   - Name collisions: two notes with the same name in different folders (`Inbox/_trash/`
     excluded).
   - Schema: notes in `Notes/` missing `type`, `status`, `origin` or `up`; values outside
     `STANDARDS.md` §4; folders deeper than `Notes/<Area>/<Topic>/`; folders without a
     map; files in `Logs/` without `type: log`; `system` files outside the root; maps
     without `description`, or map list lines whose description differs from it.
   - Wrong home: note folder ≠ `folder` of its first `up` map.
   - Lost notes and maps: a map in a note's or map's `up` does not link to it.
   - Orphans: notes no other note or map links to (backlog links do not count; `system`,
     `log`, `backlog` and `research-inbox` files are never orphans).
   - Unlinked maps: maps not linked from their parent map or `Home.md`.
   - Oversized maps (a section with more than 15 links), big folders (more than 300
     notes), lines waiting under the Capture heading of `Research Inbox.md`.
   - Raw notes: every note with `status: raw` (list only, no age limit).
   - Attachments (`STANDARDS.md` §7): files left in the `Attachments/` root, in the
     wrong subfolder or outside `Attachments/`; non-standard names; files no note
     embeds or links; files above the size limit; `.canvas` / `.excalidraw` / `.base`.
   - Count notes per `origin`.
2. Judgement checks (you):
   - Duplicate content: notes with different titles (or languages) covering the same concept.
   - Missing links: pairs of closely related notes where neither links the other (e.g.
     two solutions to the same problem). Propose the relink per AGENTS.md "Relinking".
   - Missing origin: for each note without `origin` propose a value with a one-line
     reason; if you cannot tell, say "unknown — ask".
   - Non-standard terms: in AI-written text only (`ai_generated` notes, `> [!ai]` blocks),
     words listed as "do not use" in the STANDARDS.md glossary. For human text, propose
     aliases only.
   - Backlog: open items whose note now exists; `[!question]` callouts not yet in the
     backlog.
   - Trash: count of files in `Inbox/_trash/` (list only; never delete).

## Phase 2 — Report
Write `Logs/YYYY-MM-DD erosion check.md` from `Templates/Erosion Check Report.md`
(drop empty sections) with these sections, in this order, each with
its count: 1 Broken links · 2 Name collisions · 3 Schema · 4 Origin missing ·
5 Wrong home · 6 Lost notes · 7 Orphans · 8 Unlinked maps · 9 Oversized maps ·
10 Big folders · 11 Duplicate content · 12 Non-standard terms · 13 Missing links ·
14 Raw notes · 15 Backlog and research inbox · 16 Trash · 17 Attachments. End with
the origin counts.
Every item is a checklist line with a concrete fix, e.g.
`- [ ] [[How JWT works]] → add to [[Security Authentication MOC]] › Core after [[Session-based authentication]]`.
Mark sections 3, 4, 5, 6, 8, 12, 13, 15 and 17 as "batch approval"; the others need per-item approval.
Tell the human the counts per section and ask what to apply.

## Phase 3 — Apply approved fixes; re-check the affected files; log.
End by suggesting one map for the human to read top to bottom.
