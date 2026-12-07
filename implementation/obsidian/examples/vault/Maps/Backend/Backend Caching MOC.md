---
type: map
status: settled
description: Application-side cache strategies and Redis usage.
origin: human_generated
folder: "Backend/Caching"
up:
  - "[[Backend MOC]]"
---

# Backend Caching MOC

## Core

- [[How to do rate limiting in Redis]]
- [[Cache stampede]]

## Troubleshooting

- [[Why the Redis cache returns stale data after deploy]]

## Open questions

- Does a lock or early refresh stop a stampede on one hot key? See [[Cache stampede]].

## Related maps

- [[Security MOC]] — Authentication, authorization and protecting APIs.
