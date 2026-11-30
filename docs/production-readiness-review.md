# Siliconics production readiness review

30 Nov 2026 · Live, editable version: [Claude Doc](https://claude.ai/artifact/DwdDV8ff3LsShx6LGG4wQP)

Siliconics is sound on concurrency, upgrades and recovery from restarts, but two gaps stop it being production-grade today: catalogue search slows about 100× at 20,000 products, and backups live only on the server. Both are fixable on free resources; this review found and fixed a third (backups had never run).

## Scorecard

Three of the four principles are met for a demo-scale launch; data retrieval needs off-server backups before real customers use it.

| Principle | Rating | Strongest evidence | Biggest gap |
| --- | --- | --- | --- |
| Smooth operability | Good | Recovers by itself from database and Redis restarts; health checks every 5 minutes; deploys roll back automatically | Alerts reach only the simulated inbox; no outside uptime monitor; one server with no spare |
| Old data retrieval | Needs work | Restore drill matched every table in 2.8 s; full audit log; orders kept forever | Backups sit on the same server; no point-in-time recovery; encryption key has no safe copy |
| Ease of upgrade | Good | Versioned API, OpenAPI contract checked in CI, 15 reversible migrations, admin-editable business rules, provider adapters | Rollback restores code but not the database schema; no staging server for the backend |
| Concurrency and heavy traffic | Good now, at risk at scale | No overselling with 5,000 buyers on 50 units; 123 requests/s on the free server with 0 errors | Search slows ~100× at 20,000 products; all visitors share Netlify's few addresses for rate limits |

## What we tested

Six tests were run on 30 Nov 2026, on the live Oracle server where it was safe and on a local copy where it was not; all but one passed.

| Test | Where | Result |
| --- | --- | --- |
| Server health check: uptime, memory, disk, logs, updates | Live server | Up 3 days, 472 MB memory free, disk 13% used, security updates on. **Backups had never run** (fixed, see last section) |
| Backup restore drill: restore last night's dump into a scratch database and compare | Live server | Passed: 256 KB dump restored in 2.8 s; all 10 tables checked matched row for row |
| Capacity ramp: 5 → 60 simultaneous users on the API for 4 minutes | Live server | Passed: 13,109 requests, 0 errors, 123 requests/s at peak, 95% under 338 ms |
| Data growth: same endpoints with 29 vs 20,909 products | Local copy | **Failed target**: listing and search went from 6–9 ms to 650–735 ms per request |
| Database restart under traffic | Local copy | Passed: 1 failed request (about 0.5 s), then recovered by itself |
| Redis restart under traffic | Local copy | Passed: no failed requests |

Earlier test suites still apply: 7 browser journeys for every role in three browsers nightly, accessibility checks on about 20 pages, and a backend integration suite that includes a 5,000-buyer launch-day race.

## Smooth operability

The app keeps itself running through ordinary failures, but nobody outside the server would hear about an outage.

**What is in place**

- Every service restarts by itself after a crash or reboot; a database restart cost one request, a Redis restart none.
- The API shuts down gracefully, finishing in-flight requests before a deploy.
- Synthetic checks run every 5 minutes; two failures in a row open an incident, and the admin health page shows 30-day uptime.
- Daily jobs reconcile payments with the gateway, verify every Electrons balance against its ledger, and purge expired data.
- Deploys wait for a health check and roll back to the previous version on failure.
- Ubuntu security updates install automatically; HTTPS certificates renew automatically.

**Gaps**

- **Alerts go nowhere real.** Incident alerts are sent to admins through the simulated SMS/email inbox, so no person is notified.
- **Monitoring lives on the server it monitors.** If the server stops, so do the checks.
- **No error tracking or central logs.** Errors are only in container logs on the server, and those logs have no size cap.
- **One server, no spare.** A lost server means rebuilding from the runbook (about 30 minutes) plus restoring data.
- **Automatic deploys are switched off** until the GitHub secrets are set, so updates are manual today.
- **Oracle can reclaim an idle Always Free server**; upgrading the account to Pay As You Go removes that risk at no cost.

## Old data retrieval

Backups restore correctly, but they sit on the server they protect, so losing that server would lose the data too.

**What is in place**

- A nightly compressed database dump at 02:45 IST, keeping the last 7 nights. The restore drill rebuilt every table exactly in 2.8 s.
- Business records are kept for good: orders, sub-orders with a full status history, payments, refunds, returns and the append-only Electrons ledger.
- An append-only audit log records every admin action; settings keep a version history.
- Admins can export orders, payouts and the audit log as CSV.
- Retention is deliberate: sign-in codes and sessions go after 30 days, processed webhooks after 90, read notifications after 180, in line with DPDP data minimisation.

**Gaps**

- **No off-server copy.** Backups live on the same disk as the database.
- **The encryption key has no safe copy.** Bank details and PAN numbers are encrypted with a key held only in the server's settings file; without it a restored backup cannot decrypt them.
- **Up to a day of data can be lost.** Backups are nightly, with no point-in-time recovery.
- **Restore is only tested by hand.** Nothing checks automatically that each night's backup restores.
- **Uploaded photos are not backed up.** Product images are on the server's disk outside the database dump.

## Ease of upgrade

The design absorbs new requirements well; the main risk is a database change that an automatic rollback cannot undo.

**What is in place**

- **Versioned API** (`/api/v1`) described by one OpenAPI contract; the web app's client is generated from it, and CI fails if the two drift apart.
- **15 database migrations, each with a rollback step**, applied automatically before the new API starts.
- **Business rules are settings, not code**: commission, GST, fees, reward rates and limits are edited by admins with history, no deploy needed.
- **Paid providers plug in behind adapters**: payments, shipping, payouts, KYC and SMS each sit behind an interface, with real providers planned in `paid-later/`.
- **Every change goes through CI**: lint, unit and integration tests, contract checks, security scans and a build; Dependabot proposes dependency updates.
- **The code is split by business area** (catalogue, checkout, returns, programmes, admin and so on), so a change stays local.

**Gaps**

- **Rollback brings back old code, not the old schema.** If a migration removes or renames a column, the rolled-back API breaks.
- **No backend staging server.** The web app gets a Netlify preview per change; the backend goes straight to the live server.
- **No feature switches.** New behaviour is either on for everyone or not deployed.
- **One API version, no deprecation plan** for when `/api/v2` is needed (for example a mobile app on an older version).

## Concurrency and heavy traffic

The free server comfortably handles today's catalogue under heavy load; the risk is search at a larger catalogue, not the number of shoppers.

**Live capacity test** (k6 against siliconics.duckdns.org, API only, 30 Nov 2026; 13,109 requests, 0 errors; target: 95% of answers under 3 s)

| Simultaneous users | Requests/s | Median | 95th percentile |
| --- | --- | --- | --- |
| 5 | 8 | 61 ms | 82 ms |
| 10 | 22 | 64 ms | 99 ms |
| 20 | 45 | 65 ms | 113 ms |
| 40 | 86 | 87 ms | 193 ms |
| 60 | 123 | 107 ms | 338 ms |

The test stopped at 60 users to protect the live demo, so no breaking point was reached. The server's ⅛ core can burst for short periods, so a sustained hour may be slower than these 4 minutes.

**What keeps concurrent orders correct**

- Launch-day stock is guarded twice, by a Redis gate and a conditional database update: 5,000 simultaneous buyers bought exactly 50 of 50 units in the integration test.
- Orders carry an idempotency key, so a double-tap or a retried request never charges or reserves twice.
- Money and stock changes lock their rows (12 query files use row locks); payment, shipping and payout webhooks are de-duplicated.
- Background events go through an outbox read with `SKIP LOCKED`, so several workers never handle the same event; failed jobs retry up to 10 times.
- A sub-order can be in only one payout batch (database key), even if two batches are drafted at once.

**Data growth: the same requests with 29 and 20,909 products** (median of 15 requests, local copy)

| Request | 29 products | 20,909 products |
| --- | --- | --- |
| Product listing | 9 ms | 659 ms |
| Search "phone" | 6 ms | 655 ms |
| Search, page 50 | 5 ms | 735 ms |
| Category, sorted by price | 14 ms | 149 ms |
| Search suggestions | 4 ms | 50 ms |
| Product page | 3 ms | 3 ms |

Each search runs four queries (results, total count and the filter counts), and each one rebuilds every product's price, stock and cover photo from scratch: about 150 ms apiece at 20,909 products.

**Gaps**

- **Search does not scale with the catalogue** (above); on the ⅛-core server with many shoppers this becomes multi-second pages.
- **Rate limits count Netlify, not visitors.** Every visitor reaches the backend from a few Netlify addresses, so all share 600 requests a minute and 10 sign-in codes an hour per address: real users would see "Too many requests" long before the server is busy.
- **The database connection budget is full.** The API and the worker may each open 20 connections; PostgreSQL on this server allows 40 in total.
- **One API process on one server.** Fine at this scale, but there is no second copy to share load or take over.

## Recommendations

Five changes should land before real customers (P0), about 4–5 working days in all; every item below uses only free services.

| Priority | Change | Principle | Free resource | Effort |
| --- | --- | --- | --- | --- |
| P0 | Copy each night's backup and the photo folder off the server, kept 30 days | Old data | Oracle Object Storage (20 GB free) or Cloudflare R2 (10 GB free) | 0.5 day |
| P0 | Keep a safe copy of the server's secrets, above all the encryption key | Old data | A password manager | 1 hour |
| P0 | Make search fast at scale: a precomputed product-listing table updated when products or stock change, full-text and trigram indexes, filters counted in one query, popular searches cached for 30 s | Concurrency | PostgreSQL and Redis already running | 2–3 days |
| P0 | Rate-limit real visitors, not Netlify: Netlify forwards the visitor's address with a secret header, and the backend trusts it only with that secret | Concurrency | Netlify proxy headers | 0.5 day |
| P0 | Real alerts: an outside check of the site every 5 minutes, and incident alerts by real email | Operability | UptimeRobot (50 monitors free), Brevo (300 emails/day free) | 2 hours |
| P1 | Cap container logs and add error tracking for the API and the web app | Operability | Docker log rotation, Sentry (5,000 errors/month free) | 0.5 day |
| P1 | Check every night that the latest backup restores, and alert if it does not | Old data | The server itself (the drill from this review, scripted) | 0.5 day |
| P1 | A backend staging server for testing changes before the live one | Upgrade | Oracle's second Always Free AMD server | 0.5 day |
| P1 | Safe migrations rule: add first, remove a release later, with a CI check against dropping or renaming columns | Upgrade | GitHub Actions | 0.5 day |
| P1 | Turn on automatic deploys with rollback | Operability | GitHub Actions (secrets in the runbook) | 1 hour |
| P1 | Fit database connections to the server: cap the API and the worker at 10 each (40 today, Postgres's whole limit) | Concurrency | Configuration | 1 hour |
| P1 | Upgrade Oracle to Pay As You Go with a ₹100 budget alert, so the free server is never reclaimed | Operability | Oracle (still free within limits) | 15 min |
| P2 | Feature switches in the settings table: turn features on for some users first | Upgrade | PostgreSQL | 1 day |
| P2 | Point-in-time recovery from continuous database logs | Old data | WAL-G to the same free object storage | 1 day |
| P2 | Let Netlify's edge serve catalogue pages to guests for 60 s, absorbing traffic spikes | Concurrency | Netlify CDN | 0.5 day |
| P2 | An API deprecation policy for a future `/api/v2` | Upgrade | Documentation | 2 hours |
| P2 | A monthly 30-minute sustained load test on the live server | Concurrency | k6 (already in the nightly workflow) | 1 hour |

## Already fixed during this review

The nightly backup had never run since the server went live; it now runs, and a scheduled run was verified.

- **Cause:** Ubuntu Minimal ships without `cron`, the scheduler that starts the backup, and the backup log pointed at a folder the backup user cannot write to.
- **Fix on the live server:** installed and enabled `cron`, moved the log next to the backups, and confirmed a cron-started backup ran (two backups now on the server).
- **Fix in the setup script** for any new server: [Siliconia_Backend#29](https://github.com/raghavkhandelwal11/Siliconia_Backend/pull/29).
