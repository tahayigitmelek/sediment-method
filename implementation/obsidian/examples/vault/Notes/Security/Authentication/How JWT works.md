---
type: concept
status: settled
origin: ai_generated
ai_source: "ChatGPT, 2026-11-18 (link not saved)"
up:
  - "[[Security Authentication MOC]]"
related:
  - "[[When to use JWT vs session cookies]]"
aliases: [JWT, JSON Web Token]
created: 2026-11-30
---

# How JWT works

> [!ai] Imported from an AI chat (see `ai_source`). Update `status` after you have read and verified it.

Sure! Here's a clear explanation of how JWT works.

A **JSON Web Token (JWT)** has three parts separated by dots: `header.payload.signature`.

1. **Header**: the algorithm, e.g. `{"alg": "HS256", "typ": "JWT"}`.
2. **Payload**: the claims, e.g. `sub`, `exp`, `iat`, roles.
3. **Signature**: `HMAC(base64url(header) + "." + base64url(payload), secret)`.

The server does not store the token. On each request it checks the signature and `exp`. That makes JWT good for stateless authentication, but a token cannot be revoked before it expires unless you keep a deny list.

Key points:
- The payload is only encoded, not encrypted. Never put secrets in it.
- Keep access tokens short-lived (5–15 minutes) and use refresh tokens.
