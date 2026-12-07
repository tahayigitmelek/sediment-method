---
type: howto
status: settled
origin: human_generated
up:
  - "[[Backend Testing MOC]]"
related:
  - "[[Race condition]]"
  - "[[How to prevent race conditions in Spring]]"
aliases: [spring concurrency test]
tags: [spring-boot, java]
created: 2026-11-30
---

# How to test race conditions in Spring

to reproduce [[Race condition|race conditions]]: start N threads with an `ExecutorService`, make them wait on a `CountDownLatch`, release all at once, then assert the final balance.
run against a real Postgres (Testcontainers), H2 does not lock the same way.
