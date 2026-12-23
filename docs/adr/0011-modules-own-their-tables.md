# 11. Modules own their queries and tables

23 Dec 2026 · Accepted

## Situation

All modules share one generated `store` package, so any of them could run any query. 66 uses crossed a module boundary, stock was changed by three modules and the order tables by five.

## Decision

A module runs only the queries it owns and changes only its own tables. What others may ask for is in its `api.go`, called inside the caller's transaction. Where two modules need each other, one gets a function from `cmd/api` instead of an import. Stock, the audit log and webhook de-duplication are modules of their own. `internal/architecture` checks both rules and has no exceptions list left to grow.

Checkout and orders share the order tables: checkout creates and confirms an order, orders does everything after that.

## What follows

Changing how a module stores its data touches that module. Read queries may still join another module's tables, because splitting those would make lists slower; the store package stays shared.
