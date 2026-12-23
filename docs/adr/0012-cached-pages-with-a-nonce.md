# 12. Cached pages, each with its own nonce

23 Dec 2026 · Accepted

## Situation

Building every page for every visit took about a second, and up to 5 seconds after a quiet spell (assessment P4). The nonce of [decision 7](0007-strict-script-policy.md) stood in the way of caching.

## Decision

Netlify keeps a copy of each public page. These pages hold nothing about the visitor: sign-in, prices, stock and countdowns load in the browser. An edge function writes the visitor's own nonce, made by `proxy.ts`, into the copy before it is sent. An old copy is still served while a new one is made: for up to a day for fixed pages, 5 minutes for categories and products.

## What follows

Measured from India: each further page starts in 0.12 s instead of 0.45 s. A new visitor gains little, because most of that wait is the connection to Netlify, and the first visit after a quiet spell still took 2.1 s in one test.

The script policy is as strict as before. A page must not contain anything personal when it is listed in `cachedPages` (`next.config.ts`), and `netlify.toml` must list the same pages; a test compares the two.
