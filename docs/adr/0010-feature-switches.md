# 10. Feature switches are settings

22 Dec 2026 · Accepted

## Situation

New work should be able to ship switched off, without another service.

## Decision

Keep each switch as a `features.<name>` row in the settings table: on, off, a share of accounts, or a list. The API decides and the web app asks it. A share uses a hash of the account, so it only grows.

## What follows

Changes are versioned and audited like any setting and take effect within a minute. Guests only get what is on for everyone, because their pages are shared copies.
