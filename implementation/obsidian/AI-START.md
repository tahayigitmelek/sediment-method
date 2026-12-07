# AI start: Sediment Method in an Obsidian vault

You are an AI agent started at the root of an Obsidian vault. This repository is cloned
inside it as `.sediment-method/` (a hidden folder, so Obsidian does not index it). Read
this file, decide which case applies, and follow it. Talk to the human in the language
they write in.

## Which case?

| What you see at the vault root | Case | Do this |
|---|---|---|
| `MIGRATION.md` exists | A migration is in progress (maybe started by another agent) | Read `MIGRATION.md` completely, then follow the `sediment-migrate` skill from its **Next** line. |
| `AGENTS.md` with "Sediment Method" and no `MIGRATION.md` | Sediment is already installed | Follow `AGENTS.md`. Daily work: `sediment-settle`, `sediment-triage`, `sediment-audit`. |
| An existing vault with notes, no Sediment files | Migration not started | Explain the plan below in 5 lines and ask the human to confirm. Then follow `implementation/obsidian/vault/.agents/skills/sediment-migrate/SKILL.md` from Phase 0. |
| An empty vault (only `.obsidian/`) | New install | From `sediment-migrate`, do Phase 0 step 5 (language and format, answers kept in your reply, no `MIGRATION.md`) and Phase 2 (install the scaffold), then point the human to `implementation/obsidian/README.md` § Obsidian settings. |

## The migration plan, in short

1. **Preflight:** the human copies the whole vault somewhere outside it, you note the links
   that are already broken, and the human chooses the language and format of the notes
   (English by default).
2. **Stage:** all current content (not hidden folders like `.obsidian/` or `.git/`) moves
   into `backup_folder/`.
3. **Install:** the Sediment scaffold (rules, standards, templates, skills, Home) is copied in
   and set to the chosen language.
4. **Inventory and plan:** you scan `backup_folder/` and propose areas, maps and batches;
   the human approves.
5. **Maps**, then **batches** of at most 15 notes: each legacy note is split into atomic
   notes, titled per `STANDARDS.md`, given frontmatter, moved to its home folder and
   added to its maps. The human's text is never rewritten.
6. **Leftovers**, **verify**, **close.**

Every step is recorded in `MIGRATION.md` as it happens. When your context or tokens run
out, write a Handoff entry there and stop: the next agent (any tool) continues from it.

## Files you will use

| Path (inside `.sediment-method/`) | What |
|---|---|
| `README.md` | The method itself, tool-agnostic |
| `implementation/obsidian/README.md` | How Sediment is implemented in Obsidian, settings, daily use |
| `implementation/obsidian/vault/` | The scaffold copied to the vault root in Phase 2 |
| `implementation/obsidian/vault/.agents/skills/` | The four skills; `sediment-migrate` is the procedure above |
| `implementation/obsidian/migration/MIGRATION.template.md` | Template for `MIGRATION.md` |
| `implementation/obsidian/migration/MIGRATION.example.md` | What a `MIGRATION.md` looks like mid-way, after a handoff |
| `implementation/obsidian/examples/vault/` | A finished example vault: what good output looks like |
| `implementation/obsidian/MIGRATION-GUIDE.md` | The migration explained for the human |
| `implementation/obsidian/locales/<code>.md` | Ready language settings (e.g. `tr.md` for Turkish) |

Never modify `.sediment-method/`: it is the human's copy of this repository.
