# 8. Search in PostgreSQL

22 Dec 2026 · Accepted

## Situation

Search was slow at 20,000 products and found nothing for a typing mistake. A search engine needs memory the free server does not have.

## Decision

Keep a `product_listing` table with everything a product card shows, and use full-text and trigram indexes on it.

## What follows

4 to 38 ms at 20,000 products and no extra service. Ranking is basic; far beyond that size a search engine is worth another look.
