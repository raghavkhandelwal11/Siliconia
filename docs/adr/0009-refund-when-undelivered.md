# 9. A parcel that comes back is refunded

22 Dec 2026 · Accepted

## Situation

The requirements do not say what happens when a courier returns a parcel undelivered. Prepaid buyers kept neither the goods nor the money.

## Decision

Treat it like a cancellation: refund what was paid, give back Electrons used, take back Electrons pending, and return the units to stock.

## What follows

No buyer loses money. A replacement that comes back undelivered is still handled by support.
