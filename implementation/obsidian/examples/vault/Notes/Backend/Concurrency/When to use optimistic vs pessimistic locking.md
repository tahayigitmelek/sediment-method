---
type: comparison
status: settled
origin: human_generated
up:
  - "[[Backend Concurrency MOC]]"
related:
  - "[[Race condition]]"
created: 2026-12-02
---

# When to use optimistic vs pessimistic locking

## Short answer

conflicts rare → optimistic. conflicts common or a retry is expensive (payment call!) → pessimistic.

## Comparison

| Criterion | Optimistic | Pessimistic |
|---|---|---|
| How | version column, check on write | `SELECT ... FOR UPDATE` |
| On conflict | exception, retry | second tx waits |
| Cost | cheap when no conflict | holds a lock, risk of deadlock |

## When to use which

double charge bug = pessimistic, because the side effect (calling the provider) cannot be retried safely.
