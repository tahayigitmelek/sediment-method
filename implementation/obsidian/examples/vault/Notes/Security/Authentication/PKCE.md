---
type: concept
status: settled
origin: human_generated
up:
  - "[[Security OAuth2 MOC]]"
related:
  - "[[How the OAuth2 authorization code flow works]]"
aliases: [proof key for code exchange]
tags: [oauth2]
created: 2026-12-02
---

# PKCE

app makes a random `code_verifier`, sends only its hash (`code_challenge`, S256) with the login redirect. when it swaps the code for a token it sends the verifier. a stolen code is useless without it.
needed for mobile + SPA because they cannot hide a client secret. now recommended for every client.
