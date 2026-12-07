---
type: concept
status: settled
origin: human_generated
up:
  - "[[Security Authentication MOC]]"
related:
  - "[[When to use JWT vs session cookies]]"
aliases: [sessions, session cookie]
created: 2026-11-30
---

# Session-based authentication

server creates a session after login, stores it (memory / redis / db), sends the id in a cookie.
cookie flags: HttpOnly, Secure, SameSite=Lax.
logout = delete the session on the server. Instant revoke, this is the big plus vs JWT.
scaling: needs a shared session store (redis) when there is more than one instance.
