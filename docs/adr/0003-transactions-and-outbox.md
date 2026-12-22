# 3. One transaction, then the outbox

23 Nov 2026 · Accepted

## Situation

An order changes stock, payment, Electrons and messages. If the server stops half way, these must not disagree.

## Decision

Change everything in one PostgreSQL transaction, and write what should happen next to the `outbox` table in the same transaction. The worker delivers it, repeating until it succeeds. Refunds follow the same rule since M10: recorded first, sent after, retried while the gateway is down.

## What follows

Nothing is lost when a process stops. Everything downstream must cope with receiving an event twice.
