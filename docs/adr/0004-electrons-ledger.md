# 4. Electrons are a ledger, not a number

23 Nov 2026 · Accepted

## Situation

Electrons are worth money, expire, can be pending, and are taken back when goods are returned.

## Decision

Store entries that are only ever added, and lots with their own expiry. The database role used by the app cannot change or delete an entry. A nightly check compares entries with balances and opens an incident if they differ.

## What follows

Any balance can be explained line by line. A correction needs a new entry and a second admin.
