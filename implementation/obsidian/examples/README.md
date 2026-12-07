# Examples

Two small vaults that hold the same knowledge, before and after Sediment. Open either one in Obsidian with **Open folder as vault**.

| Folder | What it is |
|---|---|
| [`legacy-vault/`](legacy-vault/) | A typical vault before migration: numbered folders, notes that mix several topics, a text pasted from an AI chat, a daily note that is really a debug log, a canvas, a pasted image, an empty note. |
| [`vault/`](vault/) | The same notes after migration, plus one week of normal use: a settle, a triage and an erosion check. Some captures are still waiting in the inbox, so you can see both sides. |

The [migration guide](../MIGRATION-GUIDE.md) walks through how one became the other. [`../migration/MIGRATION.example.md`](../migration/MIGRATION.example.md) shows the migration state file in the middle of a handoff between two AIs.

> The example vault leaves out the files that are the same in every vault (`AGENTS.md`, `CLAUDE.md`, `Templates/`, `.agents/skills/`). They live in [`../vault/`](../vault/). Maps here are smaller than the rules ask for (for example `Security OAuth2 MOC` has two notes), so that every case fits in a few files.

## Where to find each case

### Stream: captures waiting in the inbox

| Case | File | What settle will do |
|---|---|---|
| Several concepts in one capture | `Inbox/202612051032.md` | SPLIT into consumer groups, rebalancing and a Spring Kafka note |
| Looks pasted from an AI chat | `Inbox/202612051410.md` | Ask you: `human_generated` or `ai_generated`? |
| A dated work log | `Inbox/202612060915.md` | LOG into `Logs/2026-12-06 …`, extract concept notes |
| Overlaps an existing note | `Inbox/202612061120.md` | Propose a MERGE into `How JWT works` |
| A pasted screenshot in the landing zone | `Attachments/Pasted image 20261206112045.png` | ATTACH: rename, move to `Attachments/images/`, add a caption |
| A note opened from a backlog link | `Inbox/How to use custom metrics with Kubernetes HPA.md` | Keep the title, place it, close the backlog item, offer its open items as new ones |
| Research lines, one unclear | `Research Inbox.md` | Triage the clear lines; the unclear one keeps its `[!question]` |

### Settle: what placed notes look like

| Case | File |
|---|---|
| General concept with `## Applications` | `Notes/Backend/Concurrency/Race condition.md` |
| Technology-specific note, search alias, `related` to the general note | `Notes/Backend/Concurrency/How to prevent race conditions in Spring.md` |
| Relink: an existing phrase turned into a link, words unchanged | "isolation level" in the Spring note above |
| One home, two maps (`up` with two entries) | `Notes/Backend/Caching/How to do rate limiting in Redis.md` |
| Note whose home is an area map | `Notes/Backend/HTTP status code cheat sheet.md` |
| Every note type | concept, howto, troubleshooting (`Why the Redis cache…`), snippet (`Retry decorator…`), comparison (`When to use…`), decision (`SQS as the queue…`), reference (`HTTP status code cheat sheet`) |
| Image with caption | `Race condition.md`, `How to do rate limiting in Redis.md` |
| Linked data file used as `source` | `SQS as the queue for the order service.md` → `Attachments/files/order-load-test-results.csv` |
| Mermaid instead of an image file | `How the OAuth2 authorization code flow works.md` |

### Origin and status

| Case | File |
|---|---|
| `human_generated` (your text, structure added) | almost every note |
| `ai_generated`, imported from an AI chat, `ai_source` filled | `How JWT works.md` |
| `ai_generated` draft you asked for, `status: raw` | `How the OAuth2 authorization code flow works.md` |
| `mixed`: your text plus an `> [!ai]` block | `Isolation levels and race conditions in Postgres.md` |
| `status: raw` with a `> [!question]` from the AI | `Cache stampede.md` |
| `status: bedrock` (your decision) | `Race condition.md` |

### Maps (the Strata you read)

| Case | File |
|---|---|
| Top map | `Home.md` |
| Area maps with free groups | `Maps/Backend/Backend MOC.md`, `Maps/Security/Security MOC.md` |
| Topic map with the fixed sections, including `Open questions` | `Maps/Backend/Backend Caching MOC.md` |
| Cross-area topic: own area + map with two `up` | `Maps/Testing/Testing MOC.md`, `Maps/Backend/Backend Testing MOC.md` |
| Sub-topic map that reuses its parent's folder | `Maps/Security/Security OAuth2 MOC.md` (`folder: Security/Authentication`) |
| Map descriptions repeated on every line that lists the map | `Home.md`, `Backend MOC.md` |

### Research flow

| Case | File |
|---|---|
| `Now` with a parent item and an indented child | `Research Backlog.md` |
| Items under area headings, a finished item under `Done` | `Research Backlog.md` |
| Item added from a known broken link | `[[Cache invalidation]]` in `Research Backlog.md` |

### Logs, undo and maintenance

| Case | File |
|---|---|
| Every AI action, with old and new paths | `Logs/sediment-log.md` |
| Debug log with `## Extracted` | `Logs/2026-11-28 payment service double charge debug.md` |
| Daily note with `## Extracted` | `Logs/2026-12-01.md` |
| Migration inventory | `Logs/2026-11-29 migration inventory.md` |
| Closed migration state file | `Logs/2026-11-30 migration.md` |
| Erosion check report | `Logs/2026-12-01 erosion check.md` |
| Undo copies: processed inbox files and split originals | `Inbox/_trash/` |
| A link that was broken before the migration and stays known | `[[Cache invalidation]]` in `Why the Redis cache returns stale data after deploy.md` |
