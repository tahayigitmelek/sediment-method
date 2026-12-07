---
type: reference
status: settled
origin: human_generated
up:
  - "[[Backend MOC]]"
aliases: [http codes]
created: 2026-11-30
---

# HTTP status code cheat sheet

| code | meaning |
|---|---|
| 200 | OK |
| 201 | Created (return Location header) |
| 204 | No Content |
| 400 | Bad Request: validation |
| 401 | Unauthorized: not logged in (really "unauthenticated") |
| 403 | Forbidden: logged in but not allowed |
| 404 | Not Found |
| 409 | Conflict: version clash, duplicate |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests (rate limit) |
| 503 | Service Unavailable |
