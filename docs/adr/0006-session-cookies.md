# 6. Sessions in first-party cookies

23 Nov 2026 · Accepted

## Situation

Browsers need a sign-in that scripts cannot steal, on a site served from one address.

## Decision

Keep short access and rotating refresh tokens in HttpOnly cookies, with a CSRF token on every change. Admins also need an authenticator app, first set up with a one-time code from the server. The web app forwards `/api`, so everything is one origin.

## What follows

An injected script cannot read a session. The API needs the web app's proxy to pass on the visitor's address, protected by a shared key.
