---
type: system
status: raw
origin: ai_generated
---

# Migration

> **Example.** This is what `MIGRATION.md` looked like at 22:50 on 2026-11-29, when the first agent ran out of context in the middle of a file. The next agent opens it, sees the `⏳` line and knows exactly where to continue. The finished version is in [`examples/vault/Logs/2026-11-30 migration.md`](../examples/vault/Logs/2026-11-30%20migration.md).
>
> The single state record of this migration. Whichever AI is opened reads this file first and continues from the **Next** line. Procedure: `.agents/skills/sediment-migrate/SKILL.md`.

**Next:** Phase 5 — Batch 1: check and finish the `⏳` file, then continue the batch

| | |
|---|---|
| Started | 2026-11-29 |
| Started by | Claude Code |
| Old vault | 9 top-level items · 10 `.md` files · 3 other files |
| External backup | [x] The human copied the whole vault outside it (2026-11-29, `~/Backups/vault-2026-11-29.zip`) |

## Phases

- [x] **0. Preflight** — external backup confirmed, counts, broken-link baseline, language and format, this file
- [x] **1. Stage** — `backup_folder/` created, old content moved into it
- [x] **2. Install** — scaffold copied, folders created, skills copied to `.claude/skills/`, language applied
- [x] **3. Inventory and plan** — inventory log written, plan approved (Decisions, Batches)
- [x] **4. Maps** — approved maps created, Home updated
- [ ] **5. Batches** — all batches done
- [ ] **6. Leftovers** — decision made for everything left in `backup_folder/`
- [ ] **7. Verify and close** — checks, summary, this file moved to `Logs/`

## Baseline (Phase 0)

- [[Cache invalidation]] in `01 Backend/01.02 Redis/Redis notes.md` (the note was never written)

## Staged items (Phase 1)

`01 Backend/` · `02 Security/` · `03 Testing/` · `Daily/` · `Templates/` · `attachments/` · `Architecture.canvas` · `Pasted image 20261120101500.png` · `Untitled.md`

## Obsidian settings (Phase 2, ticked by the human)

- [x] All settings from `implementation/obsidian/README.md` § Obsidian settings (ticked by the human at 22:10)

## Decisions

### Language and format

- **Note language:** English
- **Technical terms:** canonical English
- **Titles:** English patterns (`STANDARDS.md` §3.1)
- **Structural names:** English
- **Agent replies:** the language the human writes in

### Structure

- **Areas:** Backend, Security, Testing
- **Topic maps:** Backend Concurrency MOC, Backend Caching MOC, Backend Testing MOC (`up`: Backend MOC, Testing MOC), Security Authentication MOC
- **Legacy folder → map:** `01 Backend/01.01 Concurrency` → Backend Concurrency MOC · `01 Backend/01.02 Redis` → Backend Caching MOC · `01 Backend` → Backend MOC · `02 Security` → Security Authentication MOC · `03 Testing` → Testing MOC / Backend Testing MOC
- **Special files:** `Daily/` → `Logs/` · `Templates/Meeting.md` → leave in `backup_folder/` · `Architecture.canvas` → leave in `backup_folder/`
- **Default origin for legacy notes:** human_generated (`JWT.md`: ai_generated, confirmed by the human)
- **Approval mode:** per batch
- **Batch size:** 15

## Batches

- [ ] Batch 1 — `01 Backend/01.01 Concurrency/` + `03 Testing/` (3 files)
- [ ] Batch 2 — `01 Backend/01.02 Redis/`, `01 Backend/HTTP codes.md`, `Daily/` (3 files)
- [ ] Batch 3 — `02 Security/` (2 files)

## Current batch

Batch 1 · plan approved 22:35 (per batch)

| File | Action | Resulting title(s) | type | Home map | Other maps |
|---|---|---|---|---|---|
| `01.01.001 Race conditions.md` | SPLIT | Race condition · How to prevent race conditions in Spring | concept · howto | Backend Concurrency MOC | – |
| `01.01.002 Postgres isolation.md` | SINGLE | Isolation levels and race conditions in Postgres | concept | Backend Concurrency MOC | – |
| `03 Testing/testing.md` | SPLIT | Test pyramid · How to test race conditions in Spring | concept · howto | Testing MOC · Backend Testing MOC | – |

- [x] `backup_folder/01 Backend/01.01 Concurrency/01.01.001 Race conditions.md` ✓ → [[Race condition]], [[How to prevent race conditions in Spring]]
- [ ] ⏳ `backup_folder/01 Backend/01.01 Concurrency/01.01.002 Postgres isolation.md` — renamed to `Isolation levels and race conditions in Postgres.md`, frontmatter added; not yet moved, not yet in the map
- [ ] `backup_folder/03 Testing/testing.md`

## Open questions

## Handoff

- **2026-11-29 22:50 · Claude Code** — Phases 0–4 done, Batch 1 started. Context limit reached while working on `01.01.002 Postgres isolation.md` (see `⏳`). Next: check that file (it is still in `backup_folder/`, renamed, with frontmatter), move it to `Notes/Backend/Concurrency/`, add it to Backend Concurrency MOC › Deep dives, relink "isolation level" in [[How to prevent race conditions in Spring]], then do `testing.md`.

## Summary (Phase 7)
