#redis

## rate limiting

fixed window: `INCR user:42:2026-12-04T10:05` + `EXPIRE 60`. Simple, but allows a burst of 2x at the window edge.

sliding window: sorted set, score = timestamp. `ZREMRANGEBYSCORE` old entries, `ZCARD`, `ZADD`. Do it in a Lua script or MULTI so it is atomic.

![[Pasted image 20261120101500.png]]

## stale cache after deploy

after deploy users saw old prices for ~10 min.
cause: new code changed the cached value format but the keys stayed the same, TTL was 10 min.
fix: put a version in the key prefix: `v2:price:{id}`. Old keys just expire.
we also publish an invalidation event, see [[Cache invalidation]]
