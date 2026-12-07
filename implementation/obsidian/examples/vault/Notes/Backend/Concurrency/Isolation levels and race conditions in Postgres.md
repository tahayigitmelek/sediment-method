---
type: concept
status: settled
origin: mixed
up:
  - "[[Backend Concurrency MOC]]"
related:
  - "[[Race condition]]"
aliases: [postgres isolation, postgresql isolation levels]
tags: [postgres]
created: 2026-11-30
---

# Isolation levels and race conditions in Postgres

Postgres default = READ COMMITTED. Each statement sees data committed before the statement started. So read-then-write in two transactions → lost update is possible.

REPEATABLE READ: Postgres throws `could not serialize access due to concurrent update` instead of losing the update. App must retry.

SERIALIZABLE: strongest, more retries.

Related: [[Race condition]]

> [!ai] Summary table, added on request (2026-12-02).
> | Level | Lost update possible? | What the app must do |
> |---|---|---|
> | READ COMMITTED | yes | lock the row or use an atomic update |
> | REPEATABLE READ | no, fails with SQLSTATE `40001` | retry the transaction |
> | SERIALIZABLE | no, fails with SQLSTATE `40001` | retry the transaction |
