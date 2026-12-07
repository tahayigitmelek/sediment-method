---
type: howto
status: settled
origin: human_generated
up:
  - "[[Backend Caching MOC]]"
  - "[[Security MOC]]"
related:
  - "[[Why the Redis cache returns stale data after deploy]]"
aliases: [redis rate limit]
tags: [redis]
created: 2026-11-30
---

# How to do rate limiting in Redis

fixed window: `INCR user:42:2026-12-04T10:05` + `EXPIRE 60`. Simple, but allows a burst of 2x at the window edge.

sliding window: sorted set, score = timestamp. `ZREMRANGEBYSCORE` old entries, `ZCARD`, `ZADD`. Do it in a Lua script or MULTI so it is atomic.

![[redis-rate-limit-sliding-window.png|700]]
*Figure: Requests counted in a sliding window; the last ones go over the limit.*
