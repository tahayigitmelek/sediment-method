---
type: howto
status: settled
origin: human_generated
up:
  - "[[Backend Concurrency MOC]]"
related:
  - "[[Race condition]]"
  - "[[When to use optimistic vs pessimistic locking]]"
  - "[[How to test race conditions in Spring]]"
aliases: [spring race condition]
tags: [spring-boot, java]
created: 2026-11-30
---

# How to prevent race conditions in Spring

@Transactional alone is NOT enough. It gives you a transaction, but with the default [[Isolation levels and race conditions in Postgres|isolation level]] two transactions can still read the same row and both write.

Options:
1. Optimistic locking: add `@Version` to the entity. Second writer gets `OptimisticLockException` → retry.
2. Pessimistic locking: `@Lock(LockModeType.PESSIMISTIC_WRITE)` on the repository method → `SELECT ... FOR UPDATE`.
3. Atomic update in SQL: `UPDATE account SET balance = balance + :x WHERE id = :id`.

```java
@Entity
public class Account {
    @Id Long id;
    @Version Long version;
    BigDecimal balance;
}
```
