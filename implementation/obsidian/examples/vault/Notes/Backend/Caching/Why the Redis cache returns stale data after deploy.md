---
type: troubleshooting
status: settled
origin: human_generated
up:
  - "[[Backend Caching MOC]]"
related:
  - "[[How to do rate limiting in Redis]]"
tags: [redis]
created: 2026-11-30
---

# Why the Redis cache returns stale data after deploy

## Symptom

after deploy users saw old prices for ~10 min.

## Cause

new code changed the cached value format but the keys stayed the same, TTL was 10 min.

## Fix

put a version in the key prefix: `v2:price:{id}`. Old keys just expire.
we also publish an invalidation event, see [[Cache invalidation]]
