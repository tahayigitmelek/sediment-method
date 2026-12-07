---
type: comparison
status: settled
origin: human_generated
up:
  - "[[Security Authentication MOC]]"
related:
  - "[[How JWT works]]"
  - "[[Session-based authentication]]"
created: 2026-12-02
---

# When to use JWT vs session cookies

## Short answer

browser app talking to its own backend → session cookie. many services / mobile clients / third parties → JWT (short-lived) + refresh token.

## Comparison

| Criterion | Session cookie | JWT |
|---|---|---|
| Server state | yes (session store) | no |
| Logout / revoke | instant | only at expiry, or a deny list |
| Works across services | needs a shared store | yes, any service can verify |
| XSS risk | low with HttpOnly | high if stored in localStorage |

## When to use which

default for our web app: sessions. JWT only for the public API.
