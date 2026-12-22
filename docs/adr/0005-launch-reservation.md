# 5. Launch stock: Redis in front, PostgreSQL decides

23 Nov 2026 · Accepted

## Situation

Thousands may press Buy on a few deal units in the same second. Selling one too many is not acceptable.

## Decision

Redis turns away most of the crowd quickly; a conditional update in PostgreSQL, with a CHECK constraint, gives out each unit. If Redis is wrong or down, the database still never oversells.

## What follows

Fast and safe. The two counters can drift, so a sweep corrects Redis from the database.
