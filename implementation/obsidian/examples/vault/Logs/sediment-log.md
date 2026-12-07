---
type: log
status: settled
origin: ai_generated
---

# Sediment log

Every change the AI makes in the vault is recorded here. New entries are added at the end.

## 2026-11-29 21:40 — sediment-migrate
- MOVE 9 top-level items → `backup_folder/` (list in [[2026-11-30 migration]])
- CREATE scaffold: `AGENTS.md`, `CLAUDE.md`, `STANDARDS.md`, `Home.md`, `Dashboard.md`, `Research Inbox.md`, `Research Backlog.md`, `Templates/`, `.agents/skills/`, `.claude/skills/`

## 2026-11-29 22:20 — sediment-migrate
- NEW-MAP [[Backend MOC]], [[Security MOC]], [[Testing MOC]] (listed in [[Home]])
- NEW-MAP [[Backend Concurrency MOC]], [[Backend Caching MOC]], [[Backend Testing MOC]], [[Security Authentication MOC]]

## 2026-11-29 22:45 — sediment-migrate (Batch 1)
- SPLIT `backup_folder/01 Backend/01.01 Concurrency/01.01.001 Race conditions.md` → [[Race condition]], [[How to prevent race conditions in Spring]]; original → `Inbox/_trash/01.01.001 Race conditions.md`
- ATTACH `backup_folder/attachments/race condition timeline.svg` → `Attachments/images/race-condition-timeline.svg`

## 2026-11-29 23:40 — sediment-migrate (Batch 1, continued)
- RENAME `backup_folder/01 Backend/01.01 Concurrency/01.01.002 Postgres isolation.md` → `Isolation levels and race conditions in Postgres.md`
- MOVE `Isolation levels and race conditions in Postgres.md` → `Notes/Backend/Concurrency/`
- RELINK "Related: `[[01.01.001 Race conditions]]`" in [[Isolation levels and race conditions in Postgres]] → `[[Race condition]]` (the split part about the general concept)
- RELINK "isolation level" in [[How to prevent race conditions in Spring]] → [[Isolation levels and race conditions in Postgres]]
- SPLIT `backup_folder/03 Testing/testing.md` → [[Test pyramid]], [[How to test race conditions in Spring]]; original → `Inbox/_trash/testing.md`
- RELINK "race conditions" in [[How to test race conditions in Spring]]: `[[01 Backend/01.01 Concurrency/01.01.001 Race conditions|…]]` → `[[Race condition|race conditions]]`
- MAP+ [[Backend Concurrency MOC]] › Start here, Core, Deep dives · [[Backend Testing MOC]] › Core · [[Testing MOC]] › Start here

## 2026-11-30 10:15 — sediment-migrate (Batch 2)
- RENAME `backup_folder/01 Backend/HTTP codes.md` → [[HTTP status code cheat sheet]]; MOVE → `Notes/Backend/`
- SPLIT `backup_folder/01 Backend/01.02 Redis/Redis notes.md` → [[How to do rate limiting in Redis]], [[Why the Redis cache returns stale data after deploy]]; tag `#redis` → `tags: [redis]`; original → `Inbox/_trash/Redis notes.md`
- ATTACH `backup_folder/Pasted image 20261120101500.png` → `Attachments/images/redis-rate-limit-sliding-window.png`
- LOG `backup_folder/Daily/2026-11-28.md` → [[2026-11-28 payment service double charge debug]]
- MAP+ [[Backend Caching MOC]] › Core, Troubleshooting · [[Security MOC]] › Protecting APIs · [[Backend MOC]] › Start here

## 2026-11-30 11:10 — sediment-migrate (Batch 3)
- RENAME `backup_folder/02 Security/JWT.md` → [[How JWT works]]; ORIGIN ai_generated (confirmed by the human: pasted from ChatGPT)
- RENAME `backup_folder/02 Security/Sessions.md` → [[Session-based authentication]]
- MAP+ [[Security Authentication MOC]] › Start here, Core

## 2026-11-30 11:40 — sediment-migrate (Phases 6–7)
- QUESTION leftovers: `Templates/Meeting.md`, `Architecture.canvas`, `Untitled.md` → left in `backup_folder/` for the human to delete
- MOVE `MIGRATION.md` → `Logs/2026-11-30 migration.md`

## 2026-12-01 09:30 — sediment-audit
- CREATE [[2026-12-01 erosion check]]
- RELINK `related` of [[How to prevent race conditions in Spring]] + [[How to test race conditions in Spring]]
- BACKLOG + [[Cache invalidation]] (approved)
- EDIT "authn" → "authentication" in [[How JWT works]] (ai_generated text)

## 2026-12-02 19:05 — sediment-settle
- CREATE [[Cache stampede]] (raw) from `Inbox/202612021015.md`; copy → `Inbox/_trash/202612021015.md`
- QUESTION [[Cache stampede]]: jitter vs one hot key
- CREATE [[SQS as the queue for the order service]] from `Inbox/202612021022.md`; copy → `Inbox/_trash/`
- ATTACH `Attachments/order load test.csv` → `Attachments/files/order-load-test-results.csv`
- CREATE [[Retry decorator with exponential backoff in Python]] from `Inbox/202612021031.md`; copy → `Inbox/_trash/`
- CREATE [[When to use optimistic vs pessimistic locking]] from `Inbox/202612021047.md`; copy → `Inbox/_trash/`
- RELINK `related` of [[How to prevent race conditions in Spring]] and [[Race condition]] → [[When to use optimistic vs pessimistic locking]]
- CREATE [[When to use JWT vs session cookies]] (opened from the backlog, title kept); copy → `Inbox/_trash/`
- BACKLOG ✓ [[When to use JWT vs session cookies]] → Done
- NEW-MAP [[Security OAuth2 MOC]] (approved; listed in [[Security Authentication MOC]] › Deep dives; folder reused: `Security/Authentication`)
- CREATE [[PKCE]] from `Inbox/202612021103.md`; copy → `Inbox/_trash/`
- CREATE [[How the OAuth2 authorization code flow works]] (AI draft asked by the human, ai_generated, raw)
- ORIGIN [[Isolation levels and race conditions in Postgres]] human_generated → mixed (summary table added in `> [!ai]` on request)
- LOG [[2026-12-01]] › Extracted → [[Retry decorator with exponential backoff in Python]]
- MAP+ [[Backend Caching MOC]] › Core, Open questions · [[Backend MOC]] › Decisions, Snippets · [[Backend Concurrency MOC]] › Core · [[Security Authentication MOC]] › Core · [[Security OAuth2 MOC]] › Start here, Core

## 2026-12-03 08:45 — sediment-triage
- TRIAGE "- k8s hpa custom metric?" → [[How to use custom metrics with Kubernetes HPA]]
- TRIAGE "- idempotency for payments!! — the double charge bug" → [[Idempotency]] + child [[How to make payment requests idempotent in Spring]]
- TRIAGE "- refresh token rotation how" → [[How refresh token rotation works]]
- TRIAGE "- slow queries postgres" → [[How to find slow queries in Postgres]]
- TRIAGE "- race condition spring" → DUPLICATE of [[How to prevent race conditions in Spring]]
- QUESTION "- the thing from friday's standup" left in [[Research Inbox]] (unclear)
