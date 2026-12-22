# 7. A script nonce on every page, no whole-page caching

22 Dec 2026 · Accepted

## Situation

The assessment (L7) asked for a strict content security policy. A fresh nonce per visit means a page cannot be cached whole at the edge.

## Decision

Keep the nonce and cache the data that pages are built from instead.

## What follows

Injected scripts do not run. The first byte takes about a second on Netlify's free plan, so the 300 ms goal of T9.3 is not met.
