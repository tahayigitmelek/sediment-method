---
type: system
status: raw
origin: ai_generated
---

# Migration

> The single state record of this migration. Whichever AI is opened reads this file first and continues from the **Next** line. Procedure: `.agents/skills/sediment-migrate/SKILL.md` (before Phase 2: `.sediment-method/implementation/obsidian/vault/.agents/skills/sediment-migrate/SKILL.md`).

**Next:** Phase 0 — Preflight

| | |
|---|---|
| Started | YYYY-MM-DD |
| Started by | <tool / model> |
| Old vault | <N> top-level items · <N> `.md` files · <N> other files |
| External backup | [ ] The human copied the whole vault outside it (date, location) |

## Phases

- [ ] **0. Preflight** — external backup confirmed, counts, broken-link baseline, language and format, this file
- [ ] **1. Stage** — `backup_folder/` created, old content moved into it
- [ ] **2. Install** — scaffold copied, folders created, skills copied to `.claude/skills/`, language applied
- [ ] **3. Inventory and plan** — inventory log written, plan approved (Decisions, Batches)
- [ ] **4. Maps** — approved maps created, Home updated
- [ ] **5. Batches** — all batches done
- [ ] **6. Leftovers** — decision made for everything left in `backup_folder/`
- [ ] **7. Verify and close** — checks, summary, this file moved to `Logs/`

## Baseline (Phase 0)

<!-- Links that were already broken before the migration: - [[Target]] in <file>. Phase 7 checks that no new broken links appeared. -->

## Staged items (Phase 1)

<!-- Top-level items moved into backup_folder/ -->

## Obsidian settings (Phase 2, ticked by the human)

<!-- Copied from .sediment-method/implementation/obsidian/README.md § Obsidian settings -->

## Decisions

<!-- Approved by the human. Every later agent follows them. A change needs new approval and is written here with its date. -->

### Language and format

- **Note language:** English
- **Technical terms:** canonical English
- **Titles:** English patterns (`STANDARDS.md` §3.1)
- **Structural names:** English
- **Agent replies:** the language the human writes in

### Structure

- **Areas:**
- **Topic maps:** <!-- map name — description -->
- **Legacy folder → map:** <!-- backup_folder/<folder> → <Map> -->
- **Special files:** <!-- daily notes → Logs/, old templates, canvas/excalidraw -->
- **Default origin for legacy notes:** <!-- human_generated | empty -->
- **Approval mode:** <!-- per batch | exceptions only -->
- **Batch size:** 15

## Batches

<!-- Filled in Phase 3. A finished batch becomes one line: ✓ Batch N — X files → Y notes -->

- [ ] Batch 1 — `backup_folder/<folder>/` (<N> files)

## Current batch

<!-- Files of the batch in progress. ⏳ before each file, ✓ → [[Note]] when done. Emptied when the batch is done. -->

## Open questions

<!-- Questions waiting for the human -->

## Handoff

<!-- Every agent adds an entry before it stops: date, tool/model, what is done, what is in progress, the exact next step. Newest on top. -->

## Summary (Phase 7)

<!-- Notes created, splits, merges, logs, maps; notes without origin; open questions -->
