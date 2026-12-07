---
type: concept
status: bedrock
origin: human_generated
up:
  - "[[Backend Concurrency MOC]]"
related:
  - "[[When to use optimistic vs pessimistic locking]]"
aliases: [race conditions, lost update]
created: 2026-11-30
---

# Race condition

A race condition happens when two threads (or processes) read and write the same data at the same time and the result depends on who runs first. Classic example: two requests read balance = 100, both add 10, both write 110. One update is lost.

![[race-condition-timeline.svg|700]]
*Figure: Two threads update the same balance and one update is lost.*

Why it happens:
- read → modify → write is not atomic
- no lock or version check between the read and the write

Kinds I have seen: lost update, check-then-act (if not exists → insert, twice), dirty read.

## Applications

- [[How to prevent race conditions in Spring]]
- [[Isolation levels and race conditions in Postgres]]
- [[How to test race conditions in Spring]]
