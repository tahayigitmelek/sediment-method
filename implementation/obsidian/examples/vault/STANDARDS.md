---
type: system
status: settled
origin: human_generated
aliases: [Standards, Sediment Standards]
---

# Sediment Standards

> The shared standards for every note in this vault. An AI reads this file before writing, naming or editing anything. When a rule changes, only this file changes. Rationale: `.sediment-method/README.md`.

## 1. Scope

| Who wrote it | How the standard applies |
|---|---|
| Everything the AI writes (titles, properties, headings, links, `[!ai]` blocks, AI drafts) | **Mandatory** |
| Your own text (`human_generated` parts) | **Untouched** (fidelity). The AI only adds aliases and reports mismatches in the erosion check. |

## 2. Language

### 2.1 Vault language

| Setting | Value |
|---|---|
| Note language (prose the AI writes, headings inside notes) | English |
| Technical terms | English, canonical form from the glossary (§8) |
| Titles | English, patterns in §3.1 |
| Structural names (§2.4) | English |
| Agent replies | The language the human writes in |

These values are set when Sediment is installed (the `sediment-migrate` skill asks). For another language, a locale in `.sediment-method/implementation/obsidian/locales/` gives ready values, or the AI proposes them.

### 2.2 Rules

- Technical terms use their canonical form (§8). For a term not in the glossary the AI uses the common English form and proposes adding it.
- Code, commands, identifiers, product and library names are written as they are and never translated.
- A note written entirely in another language stays in that language. The AI never translates notes.

### 2.3 Language-specific rules

<!-- Filled from the locale when the vault language is not English, e.g. how suffixes attach to English terms. -->

None.

### 2.4 Structural names

Skills refer to the canonical names. If the vault uses localized names, they are listed here and skills use them.

| Canonical | In this vault | Where |
|---|---|---|
| `Applications` | `Applications` | Last section of a general concept note; links to its technology-specific notes |
| `Capture` | `Capture` | `Research Inbox.md`: where raw lines are written |
| `Now` | `Now` | `Research Backlog.md`: at most 5 items being researched |
| `Other` | `Other` | `Research Backlog.md`: items without an area |
| `Done` | `Done` | `Research Backlog.md`: completed items with date |
| `Open items` | `Open items` | Research notes: unanswered questions |
| `Extracted` | `Extracted` | Logs: links to concept notes created from the log |

Map sections (`Start here`, `Core`, `Deep dives`, `Troubleshooting`, `Open questions`, `Related maps`) and map names stay English in every vault.

## 3. Titles and file names

### 3.1 Note titles

A title explains the content on its own.

1. **Canonical terms.** Terms appear in their glossary form (§8).
2. **No prefixes.** No ` - `, `:` or prefixes like `Spring - `.
3. **Technology names only in technology-specific notes**, as part of the sentence: `in Spring`, `in Postgres`. General concept notes do not name a technology.
4. **Sentence case:** first letter upper case, the rest lower case. Proper names and identifiers stay as written: `npm`, `kubectl`, `EXPLAIN ANALYZE`, `@Transactional`.
5. **Length:** 2–10 words. No question marks: `Why … matters`, `How … works`.
6. **Unique:** a title is unique across the vault. On a collision make the title more specific, never add a prefix: `Introduction` → `Introduction to Kafka`.
7. **Search alias:** technology-specific notes get a short alias: `How to prevent race conditions in Spring` → `spring race condition`.

**Patterns**

| `type` | Pattern | Example |
|---|---|---|
| `concept` | `<Concept>` or `How <concept> works` | `Race condition`, `How a B-tree index works` |
| `concept` (technology-specific) | `<Concept> in <Technology>` | `Isolation levels and race conditions in Postgres` |
| `howto` | `How to <task> [in <Technology>]` | `How to find slow queries in Postgres` |
| `troubleshooting` | `Why <symptom>` | `Why the Docker build cache gets invalidated` |
| `snippet` | `<What it does> in <Language>` | `Retry decorator with exponential backoff in Python` |
| `comparison` | `When to use <A> vs <B>` | `When to use REST vs gRPC` |
| `decision` | `<Choice> for <project>` | `SQS as the queue for the order service` |
| `reference` | `<Topic> cheat sheet` | `Git cheat sheet` |
| `log` | `YYYY-MM-DD <topic>` (only in `Logs/`); daily notes are just `YYYY-MM-DD` | `2026-11-28 payment service double charge debug` |
| `map` | Area: `<Area> MOC` · topic and sub-topic: `<Area> <Topic> MOC` (§3.2) | `Backend MOC`, `Backend Concurrency MOC` |

**Examples**

| Bad | Why | Good |
|---|---|---|
| `Spring - preventing race conditions` | Prefix | `How to prevent race conditions in Spring` |
| `Index` | Vague | `Why column order matters in a composite index` |
| `What is dependency injection in Spring` (if it explains the general concept) | Needless technology name | `Dependency injection` |
| `My Redis notes 2` | Number, source-oriented | `How to do rate limiting in Redis` |

### 3.2 Maps, system files and folders

- **Map names start with their area:** area map `<Area> MOC`, topic and sub-topic maps `<Area> <Topic> MOC` (`Security MOC`, `Security Authentication MOC`, `Security OAuth2 MOC`). There are no unprefixed topic maps, so the same topic name in two areas never collides.
- **Map names and map section headings are English.**
- **System files have fixed English names:** `Home.md`, `Research Backlog.md`, `Research Inbox.md`, `STANDARDS.md`, `Dashboard.md`, `AGENTS.md`.
- **Folder names are English** and come from the topic map name without the area prefix and " MOC": `Backend Concurrency MOC` → `Notes/Backend/Concurrency/`. A sub-topic map (its first `up` is a topic map) has no folder of its own; it reuses its parent's: `Security OAuth2 MOC` → `Notes/Security/Authentication/`.
- No numbers, dates or emoji in file or folder names. The only exception: dated files in `Logs/` (`YYYY-MM-DD <topic>`).
- Never use these characters in file names: `/ \ : * ? " < > | # ^ [ ]`.

## 4. Properties

Property names are English and lower case. No values outside the lists. Dates are `YYYY-MM-DD`. Links inside properties are quoted: `"[[Note name]]"`.

| Property | Required | Values | Rule |
|---|---|---|---|
| `type` | yes | `concept` `howto` `troubleshooting` `snippet` `comparison` `decision` `reference` `map` `backlog` `research-inbox` `log` `system` | `log` only in `Logs/`. `system` only for operating files at the vault root (`STANDARDS.md`, `Dashboard.md`, `MIGRATION.md` during a migration). `log` and `system` files are listed only by `Home.md`, never by an area or topic map, and never count as orphans. |
| `status` | yes | `raw` `settled` `bedrock` | The AI writes only `raw` or `settled`; `bedrock` is the human's decision |
| `origin` | yes | `human_generated` `ai_generated` `mixed` | §5 |
| `up` | notes in `Notes/` and maps (not `Home`) | list of `"[[Map]]"` | **The first item is home**: it decides the folder of the note or map (and the area prefix of a map). Other items only link. |
| `related` | no | list of `"[[Note]]"` | Extra links; a technology-specific note lists its general concept here |
| `aliases` | no | list of text | Search aliases, canonical terms |
| `tags` | no | lower case with hyphens: `python`, `spring-boot` | Technology or language only; topics are maps |
| `source` | no | URL, book or `"[[file.pdf]]"` | Only if the content has a source; never invented |
| `ai_source` | no | chat link or id | Only for notes that came from an AI chat |
| `created` | no | `YYYY-MM-DD` | |
| `description` | maps: yes | 1–2 sentences | What the map covers (and, if useful, what it does not). Written by the AI and kept current; does not affect `origin`. Repeated on every line that lists the map: `- [[Backend Caching MOC]] — <description>`. |
| `folder` | maps: yes (not `Home`) | `"<Area>"` or `"<Area>/<Topic>"` | Folder of the notes whose home is this map (relative to `Notes/`) |

## 5. Origin (who produced the content)

`origin` is a marker, not a restriction.

| `origin` | When |
|---|---|
| `human_generated` | You wrote the content. The AI only added structure: title, properties, headings, links, splitting. |
| `ai_generated` | The AI wrote the content: drafts you asked for, notes imported from AI chats. |
| `mixed` | The content has both your text and AI text. |

**Transitions**

- Captures are `human_generated` by default. If one looks pasted from an AI chat, the AI asks instead of assuming.
- If the AI adds content to a `human_generated` note (a merge or an addition you asked for), the note becomes `mixed` and the AI's text goes inside a `> [!ai]` callout.
- If you edit an `ai_generated` note, making it `mixed` or `human_generated` is your decision. The AI never changes it on its own.
- `origin` never blocks a status change. An `ai_generated` note can be `bedrock`. Your call.
- Notes from an AI chat get the chat link or id in `ai_source` (if there is one).
- Maps are pure structure (links, headings, `description`), so a map is `human_generated` even when the AI built it. It becomes `mixed` only if it holds AI prose beyond its `description`.
- Inbox captures have no frontmatter yet; settle adds it.

## 6. Body format

- The first line is `# <Title>`, identical to the file name.
- Heading levels are not skipped (`#` → `##` → `###`).
- Callout types are fixed:
  - `> [!question]` a doubt of the AI or an open question
  - `> [!ai]` text the AI added to a human note
- Code blocks carry a language tag: ` ```python `.
- Links use the note name only: `[[Note name]]`, never a folder path. When a phrase in the text becomes a link, its words stay the same: `[[Note name|phrase]]`. A note links to another note once (first occurrence).

## 7. Attachments (images, PDFs and other files)

### 7.1 Markdown first

| Content | Preferred | Add as a file |
|---|---|---|
| Flow, sequence, architecture, state diagram | ` ```mermaid ` block in the note | `svg` if Mermaid cannot draw it |
| Code | Code block with a language tag | Never (no `.java` or `.py` files) |
| Table, small data | Markdown table | `csv` for a large data set |
| Terminal output, error message | ` ```text ` block | Never (paste the text, not a screenshot) |
| UI, chart, photo, hand drawing | – | Image file |
| Article, book chapter, official document | Link in `source` | `pdf` only if the link may disappear |

Non-Markdown Obsidian formats such as Canvas (`.canvas`), Excalidraw and Bases (`.base`) are not used.

### 7.2 Folders

Attachments are grouped by **file type**, not by area.

```
Attachments/
├── <new files>     ← landing zone: every file pasted or dropped into Obsidian lands here
├── images/         ← png, jpg, jpeg, webp, gif, svg
├── pdfs/           ← pdf
├── media/          ← mp3, m4a, wav, mp4, webm, mov
└── files/          ← csv, json, yaml, txt, sql, zip, docx, xlsx, pptx and others
```

- The `Attachments/` root is temporary: settle renames files to the standard, moves them to a subfolder and updates embeds.
- No folders below the subfolders.
- Attachments live nowhere else in the vault (no files in `Notes/` or `Inbox/`).

### 7.3 File names

- Format: `<note-topic>-<description>.<ext>`, lower-case ASCII letters, digits and hyphens only.
  - Good: `race-condition-timeline.svg`, `postgres-explain-analyze-output.png`, `rfc-7519-jwt.pdf`
  - Bad: `Pasted image 20261204103015.png`, `Screenshot 2026-12-04 at 10.30.15.png`, `diagram final.png`
- Unique across the vault. On a collision make the description more specific.
- Lower-case extension: `.png`, not `.PNG`.

### 7.4 Format and size

| Kind | Format | Size limit | Note |
|---|---|---|---|
| Screenshot | `png` | 1 MB | Crop to the relevant area |
| Photo, hand drawing | `jpg` or `webp` | 1 MB | |
| Vector diagram | `svg` | 1 MB | Try Mermaid first |
| Animation | `gif` or `webp` | 5 MB | |
| PDF | `pdf` | 20 MB | Do not store whole books; link them |
| Audio, video | `m4a`, `mp4` | 20 MB | Larger: do not store, link |
| Office files | convert to `pdf` | 20 MB | Editable original in `files/` if needed |

### 7.5 Usage in notes

- Images are embedded with an italic caption line below:
  ```markdown
  ![[race-condition-timeline.svg|600]]
  *Figure: Two threads updating the same counter lose one increment.*
  ```
  Width `|600`–`|800`.
- Embed a single PDF page: `![[rfc-7519-jwt.pdf#page=5]]`. A PDF used as a source also goes into `source`: `source: "[[rfc-7519-jwt.pdf]]"`.
- Other files are linked: `[[order-load-test-results.csv]]`.
- Every attachment is used by at least one note.
- Images generated by an AI get `(AI-generated)` in their caption (attachments have no frontmatter).

## 8. Terminology glossary

The **Canonical** column is used everywhere the AI writes. The human's own wording is never changed; the canonical term can be added to `aliases`. In a non-English vault, **Do not use** lists the translations to avoid (see the locale).

| Canonical | Do not use | Note |
|---|---|---|
| database | DB, data base | `DB` is fine inside code and identifiers |
| Postgres | PG | `PostgreSQL` is fine as an alias |
| Kubernetes | K8S | `k8s` as an alias |
| JavaScript | Javascript, JS (in titles) | |
| TypeScript | Typescript, TS (in titles) | |
| authentication | authn (in prose) | |
| authorization | authz (in prose) | |
