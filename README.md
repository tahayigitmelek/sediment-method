<p align="center">
  <img src="assets/banner.svg" alt="Sediment: capture fast, an AI places your notes, you read in layers" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/format-plain%20Markdown-informational.svg" alt="Plain Markdown">
  <img src="https://img.shields.io/badge/tool-agnostic-success.svg" alt="Tool-agnostic">
</p>

<p align="center">
  <b>Write notes without thinking about where they go.<br>
  An AI splits, titles, places and links them. You only approve.</b>
</p>

<p align="center">
  <a href="#2-three-stages-stream--settle--strata">How it works</a> ·
  <a href="#3-seven-principles">Principles</a> ·
  <a href="#15-implementations">Implementations</a>
</p>

---

**Sediment** is a method for personal knowledge management (PKM) with an AI agent as your helper. You capture notes fast, with no title and no folder. Once a week the AI turns them into clean, linked notes and places them in maps. Over time your notes settle into readable layers, like sediment at the bottom of a river.

- **No "where do I put this?"** You never choose a folder. A simple rule does.
- **Your words stay yours.** The AI adds structure around your text. It never rewrites it.
- **You can always tell who wrote what.** Every note is marked as written by you, by an AI, or both.
- **Nothing is lost.** The AI never deletes; every change is logged and can be undone.
- **Plain Markdown, no scripts.** The rules are text files any agent can read. The method does not depend on one tool.

This page explains the method itself. To use it in a specific tool, see [Implementations](#15-implementations).

## What settle does to one note

![A raw capture becomes two atomic notes](assets/settle-example.svg)

You wrote one quick note about two topics. Settle proposes two notes with clear titles, properties and a home. You say `ok`. Your sentences do not change.

## Contents

1. [Why Sediment?](#1-why-sediment)
2. [Three stages](#2-three-stages-stream--settle--strata)
3. [Seven principles](#3-seven-principles)
4. [Structure: the home rule](#4-structure-the-home-rule)
5. [Maps](#5-maps)
6. [Anatomy of a note](#6-anatomy-of-a-note)
7. [Origin and fidelity](#7-origin-and-fidelity)
8. [Settle step by step](#8-settle-step-by-step)
9. [Research flow](#9-research-flow)
10. [What the AI may and may not do](#10-what-the-ai-may-and-may-not-do)
11. [Maintenance: the erosion check](#11-maintenance-the-erosion-check)
12. [Standards](#12-standards)
13. [Migrating an existing collection](#13-migrating-an-existing-collection)
14. [Where the ideas come from](#14-where-the-ideas-come-from)
15. [Implementations](#15-implementations)

## 1. Why Sediment?

Classic folder structures ask you to put every note in **one place at the moment you write it**. Knowledge does not work like that. A note on "rate limiting with Redis" belongs to Caching, Backend and Security at the same time. So:

- **Capture gets slow.** "Where do I put this?" delays the note, or it ends up in `Uncategorized/`.
- **Numbers pile up.** Names like `01.02.04.001` keep an order, but inserting a note breaks everything.
- **Context gets lost.** A note in one folder is invisible from the other areas it belongs to.
- **Processing never happens.** Organizing notes is the most boring job, so it is always postponed.

Sediment splits the work into three jobs: **capture** (Stream), **placement** (Settle) and **reading** (Strata). The AI does the placement. You decide.

## 2. Three stages: Stream → Settle → Strata

![Stream → Settle → Strata](assets/sediment-flow.svg)

| Stage | What happens | Who |
|---|---|---|
| **Stream** | Fast capture. No title, no place, no format. | You, without thinking |
| **Settle** | Splitting, titling, adding properties, moving home, adding to maps, linking | The AI proposes, you approve |
| **Strata** | Reading from maps, studying, reviewing | You |

*Strata* means layers of rock. Here it is the part of your collection you read: Home → area maps → topic maps → notes. It has no tool or file of its own; it is what forms after settle.

A note's maturity is tracked with `status`:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> raw: captured / incomplete
    raw --> settled: one concept, good title, at home, in a map, linked
    settled --> bedrock: verified by you
    bedrock --> settled: doubtful again
```

Only you can mark a note `bedrock`.

## 3. Seven principles

1. **Do not decide while capturing.** A new note gets a temporary unique name (a timestamp). Settle gives it a real title later.
2. **One note, one concept.** Notes follow concepts, not sources (book, course, project). A general concept and its use in a specific technology are separate notes.
3. **The title is an API.** A title explains the note on its own: not `Index`, but `Why column order matters in a composite index`.
4. **A note has one home and many maps.** You do not choose the folder; the home rule does.
5. **Order lives in maps.** No numbers in file names. Reading order is kept in maps.
6. **The AI proposes, you decide.** The AI never deletes, never merges without asking and never "fixes" your text. Everything it writes is marked.
7. **A little maintenance, often.** Settle weekly, erosion check monthly. No big clean-ups.

## 4. Structure: the home rule

Folders are a **tree**: a file lives in exactly one place. Maps are a **graph**: a note can be listed in many maps. Sediment keeps the two apart.

![The home rule](assets/home-rule.svg)

- A note's `up` property lists the maps it belongs to. **The first map is the note's home**: the note lives in that map's folder. The other maps only link to it.
- Folders are at most two levels deep: `Notes/<Area>/<Topic>/`. Finer groups are made with maps.
- Every folder has a map; no folder exists without one. A sub-topic map uses its parent's folder, so splitting a map never moves notes.
- Links use note names (`[[Note name]]`), not folder paths. Moving a note never breaks a link. That is why note names are unique across the whole collection.

```
Notes/
└── <Area>/
    ├── <note>                  ← notes whose home is the area map
    └── <Topic>/<note>          ← notes whose home is a topic map
Maps/
└── <Area>/
    ├── <Area> MOC
    └── <Area> <Topic> MOC
Inbox/   Logs/   Attachments/   Templates/
```

## 5. Maps

A map (Map of Content, MOC) is the **learning path** of an area or topic. It lists notes and smaller maps in reading order.

```mermaid
flowchart TD
    H[Home] --> B[Backend MOC]
    H --> S[Security MOC]
    H --> T[Testing MOC]
    B --> BC[Backend Concurrency MOC]
    B --> BT[Backend Testing MOC]
    T --> BT
    S --> SA[Security Authentication MOC]
    BC --> RC([Race condition])
    BC --> SP([How to prevent race conditions in Spring])
    BT --> TS([How to test race conditions in Spring])
    T --> TP([Test pyramid])
```

**Levels.** Home → area maps → topic maps → (sub-topic maps) → notes.

**Names.** Area maps are `<Area> MOC`. Topic and sub-topic maps are `<Area> <Topic> MOC`. The area prefix means the same topic name in two areas never collides. The folder name is the map name without the area and " MOC": `Backend Concurrency MOC` → `Notes/Backend/Concurrency/`.

**Descriptions.** Every map has a 1–2 sentence `description`, repeated on every line that links to the map. You see what is inside without opening it:

```markdown
- [[Backend Caching MOC]] — Application-side cache strategies and Redis usage.
```

**Topic map sections** always come in this order, empty ones left out: `Start here` → `Core` → `Deep dives` → `Troubleshooting` → `Open questions` → `Related maps`. Area maps use free groups.

**Topics that cross areas.** Testing, Performance or Observability show up in many areas. Such a topic gets its own area for the general ideas (`Testing MOC`, `Test pyramid`). Area-specific maps get two `up` entries: `Backend Testing MOC` → `up: [Backend MOC, Testing MOC]`. The first `up` decides the map's area, name and folder; the second lists it in `Testing MOC` too. One file, two ways in, no copies.

**When to split or open a map**
- A section with more than 15 links is split into a sub-map.
- When 5 notes gather on a topic that has no map, the AI proposes a new topic map (the same rule works for new areas).
- No map for a single note.
- Opening, splitting and restructuring maps always need your approval.

## 6. Anatomy of a note

### 6.1 Properties

| Property | Required | Values / rule |
|---|---|---|
| `type` | yes | `concept` `howto` `troubleshooting` `snippet` `comparison` `decision` `reference` `map` `backlog` `research-inbox` `log` `system` |
| `status` | yes | `raw` `settled` `bedrock` |
| `origin` | yes | `human_generated` `ai_generated` `mixed` (section 7) |
| `up` | placed notes and maps | List of maps; the first one is home |
| `related` | no | Related notes |
| `aliases` | no | Search names, canonical terms |
| `tags` | no | Technology or language only; topics are handled by maps |
| `source` | no | URL, book or file; never invented |
| `ai_source` | no | Link to the AI chat a note came from |
| `description` | maps | 1–2 sentences |
| `folder` | maps | Folder of the notes whose home is this map |

New captures in the inbox have no properties yet. Settle adds them.

### 6.2 Types and title patterns

Titles use canonical terms and have no prefixes or numbers. A technology name appears only in notes about that technology, as part of the sentence.

| `type` | For | Pattern | Example |
|---|---|---|---|
| `concept` | Explaining an idea | `<Concept>` / `How <concept> works` | `Race condition` |
| `howto` | Doing a task step by step | `How to <task> [in <Tech>]` | `How to find slow queries in Postgres` |
| `troubleshooting` | Symptom → cause → fix | `Why <symptom>` | `Why the Docker build cache gets invalidated` |
| `snippet` | Reusable code | `<What it does> in <Language>` | `Retry decorator with exponential backoff in Python` |
| `comparison` | Choosing between two options | `When to use <A> vs <B>` | `When to use REST vs gRPC` |
| `decision` | A decision in a project (like an ADR) | `<Choice> for <project>` | `SQS as the queue for the order service` |
| `reference` | Quick-lookup table | `<Topic> cheat sheet` | `HTTP status code cheat sheet` |
| `map` | Map | `<Area> MOC` / `<Area> <Topic> MOC` | `Backend Concurrency MOC` |
| `log` | Dated record; only Home links logs, never an area or topic map | `YYYY-MM-DD <topic>` | `2026-11-28 payment service double charge debug` |
| `backlog`, `research-inbox` | Research flow files | fixed names | `Research Backlog` |
| `system` | Files that run the collection | fixed names | `STANDARDS`, `Dashboard` |

Patterns follow the language of your collection; English is the default (see [Standards](#12-standards)).

### 6.3 General concept and application

A general concept and its use in a specific technology are separate notes:

```mermaid
flowchart LR
    RC["Race condition<br/>(general, no technology)"]
    SP["How to prevent race<br/>conditions in Spring"]
    PG["Isolation levels and<br/>race conditions in Postgres"]
    RC -- "## Applications" --> SP
    RC -- "## Applications" --> PG
    SP -. related .-> RC
    PG -. related .-> RC
```

The general note ends with an `## Applications` section. The specific notes list the general note in `related`.

## 7. Origin and fidelity

The AI may write content, but everything it writes is marked. This is a label, not a limit: in the note graph you always see which note came from you and which from an AI.

| `origin` | When |
|---|---|
| `human_generated` | You wrote the content. The AI only added structure (title, properties, headings, links, splitting). |
| `ai_generated` | The AI wrote the content: drafts you asked for, notes copied from AI chats. |
| `mixed` | Both kinds of text are in the note. |

Maps are pure structure, so they count as `human_generated` even when the AI builds them.

**The fidelity rule:** the AI never rewrites, summarizes, "improves" or translates your text. It only adds structure and splits text into notes. If it thinks something is wrong, it leaves the text alone and adds a `> [!question]`. If it must add something to your note, it goes into a `> [!ai]` block and the note becomes `mixed`.

```mermaid
flowchart LR
    C[Captured note] -->|default| H[human_generated]
    C -->|looks pasted from an AI chat| Q{AI asks you}
    Q --> H
    Q --> A[ai_generated]
    H -->|"AI added an [!ai] block"| M[mixed]
    A -->|"you edited it (your call)"| M
```

## 8. Settle step by step

Weekly, or when the inbox has 15–20 notes. The AI first shows a **plan**. You approve. Then it applies the plan and logs every step.

```mermaid
sequenceDiagram
    actor You
    participant AI
    participant Notes as Your notes
    You->>AI: settle
    AI->>Notes: Read inbox, maps, notes
    AI->>You: Plan table + relinks + questions
    You->>AI: "ok" / "all except 3" / "2: home should be X"
    AI->>Notes: Copy original → Inbox/_trash/
    AI->>Notes: Split, title, add properties, move home
    AI->>Notes: Add to maps, relink, update backlog
    AI->>Notes: Write log
    AI->>You: Summary
```

A plan looks like this:

| Inbox file | Action | Resulting title(s) | type | Home map → folder | Other maps |
|---|---|---|---|---|---|
| `202612051032.md` | SPLIT | Kafka consumer group · Kafka rebalancing · Why a Spring Kafka listener leaves the group | concept · concept · troubleshooting | Backend MOC → `Backend` | – |
| `202612061120.md` | MERGE | → `How JWT works` | – | – | – |

1. **Read and sort:** one concept, several concepts, or a dated log?
2. **Split:** one note per concept; general and specific are separated.
3. **Compare with existing notes:** if the concept already exists, propose a merge (needs approval).
4. **Title:** replace the timestamp name with a standard title.
5. **Fill properties:** `type`, `status`, `origin`, `up` (first one is home).
6. **Link:** add links in the new note where notes are really related.
7. **Relink:** up to 3 older notes get a link to the new note. If the right phrase is already in the old note, that phrase becomes the link and its words stay the same: `[[Isolation levels and race conditions in Postgres|isolation level]]`. Otherwise the new note is added to `related`.
8. **Add to maps:** in the right section and position of every map in `up`.
9. **Move home:** an untouched copy of the original goes to `Inbox/_trash/`, the note moves home, attachments get standard names and folders.
10. **Update the backlog and report.**

## 9. Research flow

Topics you want to research have their own flow.

```mermaid
flowchart LR
    RI["Research Inbox<br/>one line, from your phone"] -->|"triage: AI cleans up"| RB["Research Backlog<br/>each item = link to a note not written yet"]
    RB -->|click the link| N["Note in the inbox<br/>title ready"]
    N -->|settle| S["Settled note"]
    S -->|item closed| RB
    S -->|"[!question], open items"| RB
```

- **Capture:** write one line in the `Research Inbox` without thinking: `- k8s hpa custom metric?`
- **Triage:** the AI turns each line into a standard title, removes duplicates, adds it to the `Research Backlog` under an area heading and removes the line from the inbox (the original line is logged).
- **Research:** every backlog item is a link. Click it and the note opens with its title ready.
- **Close:** when the note is settled, the item is ticked and moved to `Done`. Open questions in notes are proposed as new items.

## 10. What the AI may and may not do

| The AI may | The AI asks first to | The AI never |
|---|---|---|
| Propose titles, fill properties, split notes | Merge two notes | Delete files (it moves them to the trash) |
| Add links, turn a phrase in an old note into a link | Open a map, folder or area; restructure a map | Rewrite, summarize or translate your text |
| Title an inbox note and move it home | Rename a note outside the inbox, a map or a folder | Invent sources |
| Add notes to maps, keep map descriptions current | Change the `origin` of an `ai_generated` / `mixed` note | Mark AI text as `human_generated` |
| Triage the research inbox, close backlog items | Add backlog items outside triage | Decide `bedrock` |
| Write drafts when asked (`ai_generated`) | Change more than 10 files outside an approved plan | |

**Undo.** Every change is written to an action log (old and new path for moves, the phrase for relinks, the original line for triage). A trash folder replaces deleting; the original of every processed inbox note stays there until you empty it. Git is welcome but not needed.

## 11. Maintenance: the erosion check

Monthly, 15–20 minutes. The AI scans the collection and writes a report. Every item is a concrete fix; you pick what to apply.

| Group | Checks |
|---|---|
| Integrity | Broken links · name collisions · schema errors · missing origin |
| Structure | Wrong home · lost notes and maps (a map in `up` does not list them) · orphans · unlinked maps · oversized maps (a section with more than 15 links) · big folders (more than 300 notes) |
| Hygiene | Duplicate content · non-standard terms (AI text only) · missing links between related notes · raw notes · backlog and research inbox · trash · attachments |

The last step: read one map from top to bottom and fix its order by hand if needed. This keeps maps real learning paths.

## 12. Standards

Language, terms and format rules live in **one standards file**. The agent rules point to it, so a rule change touches only that file.

- **Language:** chosen once, at install time; English by default. Technical terms keep their usual English form in every language (`index`, `transaction`, `race condition`). Code and product names are never translated. A ready Turkish setting is included.
- **Glossary:** the preferred terms and the forms to avoid. It applies only to text the AI writes; your text never changes.
- **Titles:** the patterns in section 6.2, in your language.
- **Attachments:** Markdown first (Mermaid for diagrams, code blocks for code, tables for tables). When a file is needed it goes into a folder by type (`images/`, `pdfs/`, `media/`, `files/`), with a lower-case name with hyphens (`race-condition-timeline.svg`) and a size limit.
- **Markdown only:** no canvases, whiteboards or database views. Your knowledge stays readable in any tool.

## 13. Migrating an existing collection

Migration uses the settle logic too. It runs in small batches and records every step in a state file, so it can start with one AI and finish with another.

```mermaid
flowchart LR
    A[External backup<br/>+ broken-link baseline<br/>+ language] --> B[Old content<br/>into backup_folder]
    B --> C[Install scaffold]
    C --> D[Inventory + plan<br/>approval]
    D --> E[Maps]
    E --> F[Batches<br/>≤15 notes]
    F --> F
    F --> G[Leftovers]
    G --> H[Verify, close]
```

- The old content goes into a staging folder, which **is the queue**: every note not yet migrated is there, and a migrated note leaves it. No note exists twice.
- Old folders are a hint for areas and topics, not a rule. Old numbers set the reading order in maps once, then disappear.
- Every note is processed like in settle: split, titled, moved home, added to maps. The text stays word for word.
- Links that were already broken are listed before anything moves, so the final check can prove the migration broke nothing.

## 14. Where the ideas come from

| Idea | Source |
|---|---|
| Atomic, concept-based, densely linked notes; "the title is an API" | Andy Matuschak, [Evergreen notes](https://notes.andymatuschak.org/Evergreen_notes) |
| Permanent notes, a growing link network, processing fleeting notes, timestamp names | Niklas Luhmann's Zettelkasten; Sönke Ahrens, *How to Take Smart Notes*; [zettelkasten.de](https://zettelkasten.de/introduction/) |
| Maps of Content, the Home note | Nick Milo, [Linking Your Thinking](https://www.linkingyourthinking.com/) |
| Regular processing of an inbox | Tiago Forte, [PARA / Building a Second Brain](https://fortelabs.com/blog/para/) |

**What Sediment adds**

- **An AI does the processing.** The step classic methods postpone most becomes a step where you only approve.
- **The home rule.** A simple answer to "folders or links?": one physical home, many maps. The AI picks the folder, so folders cause no friction.
- **Fidelity.** The AI never writes your content, only structure around it. Your notes stay yours.
- **Origin.** Everything an AI produces is labeled.
- **Relink.** Links go from old notes to new ones too, without changing the old note's words.
- **Order without numbers.** Order lives in maps; map descriptions show what is inside without opening them.
- **Research tied to notes.** Every backlog item is a link to a note not written yet.
- **Resumable migration.** Migration moves forward in small steps through a state file; different AIs can take turns.
- **Tool independence.** All rules are plain Markdown files. There are no scripts.

## 15. Implementations

The method above does not name a tool. An implementation turns it into the files, settings and agent instructions of one tool.

| Tool | Status | Start here |
|---|---|---|
| Obsidian | Ready | [implementation/obsidian/README.md](implementation/obsidian/README.md) |

**Another tool?** Put the same principles into that tool's files and settings under `implementation/<tool>/`. This page stays the same. Contributions are welcome.

## License

[MIT](LICENSE)
