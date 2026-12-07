---
type: concept
status: raw
origin: ai_generated
up:
  - "[[Security OAuth2 MOC]]"
related:
  - "[[PKCE]]"
aliases: [authorization code flow]
tags: [oauth2]
created: 2026-12-02
---

# How the OAuth2 authorization code flow works

> [!ai] Drafted by an AI. Update `status` after you have read and verified it.

## Summary

The authorization code flow lets an app get an access token for a user without ever seeing the user's password. The user logs in at the authorization server, the app receives a short-lived code, and the app exchanges that code for tokens on a back channel.

## How it works

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Auth as Authorization server
    participant API
    User->>App: Click "Log in"
    App->>Auth: Redirect with client_id, redirect_uri, scope, state
    User->>Auth: Log in and consent
    Auth->>App: Redirect back with code and state
    App->>Auth: POST code + client credentials
    Auth->>App: Access token (+ refresh token)
    App->>API: Request with access token
```

1. The `state` value protects against CSRF: the app checks it comes back unchanged.
2. The code is useless without the client credentials, so a stolen code alone is not enough.
3. Public clients (mobile, single-page apps) cannot keep a secret, so they add [[PKCE]].

## Sources

- RFC 6749, section 4.1
