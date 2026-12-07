---
type: log
status: settled
origin: human_generated
created: 2026-11-28
---

# 2026-11-28 payment service double charge debug

payment service double charge in prod. two requests for the same order within 30ms.
both read status=PENDING, both called the payment provider.
tried: adding @Transactional → still happens.
root cause: check-then-act race, no lock.
fix: `SELECT ... FOR UPDATE` on the order row + idempotency key on the provider call.
TODO: read more about idempotency

## Extracted

- [[Race condition]]
- [[How to prevent race conditions in Spring]]
