# 1. Free services and simulators only

23 Nov 2026 · Accepted

## Situation

The prototype has no budget. Real payment, SMS, courier and identity services cost money or need a registered company.

## Decision

Use only free tiers. Payment, shipping, payouts, identity checks and SMS are simulators that behave like the real services, including signed webhooks, failures and delays. Each sits behind an interface in `internal/provider`.

## What follows

Every journey can be tried end to end at no cost, and a real provider is added as one adapter. The server is small, limits are low, and nothing here proves how a real provider behaves.
