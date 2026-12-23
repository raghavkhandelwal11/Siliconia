# 7. A script nonce on every page

22 Dec 2026 · Accepted · caching part replaced by [12](0012-cached-pages-with-a-nonce.md) on 23 Dec 2026

## Situation

The assessment (L7) asked for a strict content security policy. A fresh nonce per visit means a page cannot simply be cached whole at the edge.

## Decision

Keep the nonce and cache the data that pages are built from instead.

## What follows

Injected scripts do not run. The first byte takes about a second on Netlify's free plan, so the 300 ms goal of T9.3 is not met.
