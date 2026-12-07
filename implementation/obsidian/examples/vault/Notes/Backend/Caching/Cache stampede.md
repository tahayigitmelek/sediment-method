---
type: concept
status: raw
origin: human_generated
up:
  - "[[Backend Caching MOC]]"
related:
  - "[[Why the Redis cache returns stale data after deploy]]"
created: 2026-12-02
---

# Cache stampede

many requests miss the cache at the same moment (key expired) and all hit the db.
fix: lock / early refresh / jitter on TTL?

> [!question] Jitter on the TTL spreads expiry across many keys, but it does not help when many requests hit one hot key. Is a lock or early refresh meant for that case?
