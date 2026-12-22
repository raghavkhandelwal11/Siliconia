# 2. One backend, split into modules

23 Nov 2026 · Accepted

## Situation

The design covers many areas (orders, launches, rewards, creators), but the team is one or two people and the server has 1 GB of memory.

## Decision

Build one Go API and one worker from the same code, with a folder per business area, rather than separate services. A test (`internal/architecture`) stops a module using another module's queries; the exceptions that existed in December 2026 are listed there and may only shrink.

## What follows

Simple to run, and an order can be placed in one transaction. Modules share one database and are deployed together.
