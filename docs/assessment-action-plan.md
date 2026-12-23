# Assessment action plan

Written 21 Dec 2026 · Status updated 22 Dec 2026 · Source: third-party *Siliconia project assessment report* (score 7.2/10), checked against the code on main.

This plan turns every finding in the report into a task. It adds no new features: each task fixes or hardens something the BRD and TRS already ask for.

## Where we stand (22 Dec 2026)

**Both findings the report rates High are fixed and live**: L1 (admin sign-in could be forged) and D1 (backups on the same disk as the database). The report has no higher rating than High. All its Medium findings (L2, L3, D2, D3) are fixed too.

- **Tasks:** 26 of 29 are finished. T10.3, T10.4 and T10.8 are built, but each still needs a step from the owner. Of the 12 P0 tasks, 11 are finished; the other is T10.3.
- **Findings:** of the 28 numbered findings, 17 are fixed, 8 are partly fixed, 1 is open and 2 are accepted because they need money or more people. See [Status of every finding](#status-of-every-finding).

**Still to do**

| What | Who | Issue |
| --- | --- | --- |
| UptimeRobot monitors: the only warning if the whole server goes down (T10.3) | Owner sign-up | [#91](https://github.com/raghavkhandelwal11/Siliconia/issues/91) |
| Sentry error reports (T10.3) | Owner sign-up | [#91](https://github.com/raghavkhandelwal11/Siliconia/issues/91) |
| Staging server and deploys from GitHub (T10.4) | Owner: second Oracle server, GitHub secrets | [#92](https://github.com/raghavkhandelwal11/Siliconia/issues/92) |
| Rename the Netlify address to match the brand, or keep it (T10.8) | Owner decision | [#96](https://github.com/raghavkhandelwal11/Siliconia/issues/96) |

**Before real customers:** the live site is still a demo, with simulated payments and a test inbox for sign-in codes (L5). It also runs on one small server (P1).

## How we work through it

- **One task = one branch = one pull request per repository.** A task that touches both repos gets one pull request in each, backend first. Each task is a GitHub issue in this repo (issues 68 to 98), under milestones M7–M10; skipped items are closed issues kept for the record.
- **Each pull request can be reverted on its own.** Database changes follow expand-then-contract, so reverting a pull request never needs a manual data fix.
- **Order:** P0 first, inside each milestone top to bottom. Milestones can overlap.
- **Free services only.** Tasks marked **Skip (paid)** or **Skip (not code)** stay listed so the report is fully covered, but they are not built now.

## Summary

| Milestone | Theme | Tasks | Findings covered | Status |
| --- | --- | --- | --- | --- |
| M7 | Security hardening | 8 | L1–L8, P3 | Done |
| M8 | Data safety and privacy | 8 | D1–D5, privacy | Done |
| M9 | Performance and scale | 4 | P1, P2, P4, P5 | Done; home page speed target missed |
| M10 | Quality, operations and maintainability | 9 | E1–E5, A1–A4, L9, UX, docs | 6 done, 3 need the owner |
| | **Total** | **29** to build, 2 listed as skipped | | **26 done, 3 need the owner** |

## M7 Security hardening

Done when: no configuration mistake can weaken authentication, limits hold with Redis down and count real visitors, and the supply chain is pinned.

| ID | Task | Findings | Repo | Priority · Size | Status |
| --- | --- | --- | --- | --- | --- |
| T7.1 | **Safe configuration defaults.** Default `APP_MODE` to `prototype`. The API refuses to start without real secrets unless `APP_MODE=local` or `ci` is set explicitly. Admin routes re-read the account's role and status from the database instead of trusting the token. The default pool sizes become API 10 and worker 10. | L1, P3 | Backend | P0 · S | Done |
| T7.2 | **Limits fail closed.** When Redis is down, OTP send and verify and the launch-deal gate refuse with 503 instead of passing. Guest browsing falls back to an in-memory per-process limiter. | L2 | Backend | P0 · M | Done |
| T7.3 | **Real visitor IP.** Netlify forwards the visitor's address with a secret header. The backend trusts `X-Forwarded-For` only when that secret matches (or from Caddy for direct traffic), so per-IP limits count visitors, not Netlify. | L3 | Both | P0 · S | Done |
| T7.4 | **Admin authenticator hardening.** The first authenticator enrolment needs a one-time setup code printed by `make admin` / `run.sh admin`, not only an SMS code. Store the last used time step so a code cannot be reused within its 90 s window. | L4 | Backend | P1 · S | Done |
| T7.5 | **Test inbox narrowed.** The inbox shows only the messages for the number you type, and only for 10 minutes. It is rate-limited, and it turns off with `FEATURE_TEST_INBOX=false`. The test banner stays hidden, but the sign-in page notes that it is a demo. | L5 | Both | P1 · S | Done |
| T7.6 | **Ledger protected in the database.** The API connects as a non-owner role (migrations keep the owner role). That role has no UPDATE, DELETE or TRUNCATE on ledger and audit tables, and a trigger also blocks TRUNCATE. | L6 | Backend | P1 · M | Done |
| T7.7 | **Strict script policy.** Move the theme script and hydration data to a per-request nonce and drop `'unsafe-inline'` from `script-src`. | L7 | Frontend | P2 · M | Done |
| T7.8 | **Supply chain.** Upgrade go-jose past the 3 advisories. Pin GitHub Actions by commit SHA and `staticcheck` by version. Remove the committed 20 MB `demo` binary from the backend repo and ignore it. Add an SBOM and a test coverage report to CI. | L8, E4 | Both | P1 · S | Done |

**Results (21 Dec 2026).**

| Goal | Before | After | Met |
| --- | --- | --- | --- |
| Admin sign-in cannot be forged (L1) | a missing setting switched on public development keys | the server refuses to start without real keys, and every admin request is checked against a live session | Yes |
| Limits hold with Redis down (L2) | everything passed | counted in memory; launch deals answer 503 | Yes |
| Limits count real visitors (L3) | a forged address got past them | the visitor's real address is counted, checked on the live site | Yes |
| Ledger protected in the database (L6) | the app connected as the table owner | the app's own login cannot change or empty the ledger, checked on the live server | Yes |
| Only our own scripts run (L7) | inline scripts allowed | a new nonce for every page | Yes |
| Known vulnerabilities in backend packages (L8) | 3 advisories | none (`govulncheck`, run again 22 Dec) | Yes |

T7.2 changed while it was built: with Redis down, sign-in codes are still sent, but limited by an in-memory counter instead of being refused.

## M8 Data safety and privacy

Done when: a lost server loses at most minutes of data and nothing unreadable, and every person can see, correct, export and delete their data as the DPDP Act requires.

| ID | Task | Findings | Repo | Priority · Size | Status |
| --- | --- | --- | --- | --- | --- |
| T8.1 | **Off-site database backups.** Upload each nightly dump to Oracle Object Storage (free 20 GB, S3-compatible), keep 30 days, and have the restore check verify the remote copy. *Needs from you:* the bucket, namespace, region and access key (guide already given). | D1 | Backend | P0 · M | Done |
| T8.2 | **Back up files.** Product images and KYC uploads are copied nightly and incrementally to the same bucket. The restore runbook covers files as well as data. | D2 | Backend | P0 · S | Done |
| T8.3 | **Encryption key escrow and rotation.** Each encrypted value records the key version. A `rotate-key` command re-encrypts everything under a new master key. The runbook makes the escrow copy in a password manager a required step. | D3 | Backend | P1 · M | Done |
| T8.4 | **Point-in-time recovery.** Continuous WAL archiving with WAL-G to the same bucket, so a restore can go to any minute and not only last night. *Check first that it fits the 1 GB server; if not, run hourly dumps instead.* | D4 | Backend | P2 · M | Done, with 15-minute dumps |
| T8.5 | **Schema-aware rollback.** Deploy records the schema version before migrating. If the new release fails its health check, rollback runs the reversible down migrations back to that version before restarting the old image. | D5 | Backend | P2 · S | Done |
| T8.6 | **See, correct and export my data.** An account page and API to download everything held about you (JSON) and to correct your name, email and addresses (phone via OTP). | Privacy | Both | P0 · M | Done |
| T8.7 | **Delete my account and raise a grievance.** Deleting an account anonymises personal data while keeping the order, tax and ledger records the law requires, and signs the account out everywhere. Add a grievance request flow (API plus a page) with an acknowledgement and a deadline, which admins handle. | Privacy | Both | P0 · M | Done |
| T8.8 | **No account discovery.** Seller and creator sign-up no longer reveals that a number is registered (`PHONE_IN_USE` becomes a generic message plus an SMS to the owner). Customer-facing order numbers become short random references, so UUIDv7 creation times are not exposed in URLs. | Privacy | Both | P2 · S | Done |

**Results (22 Dec 2026).**

| Goal | Before | After | Met |
| --- | --- | --- | --- |
| Backups survive losing the server (D1) | on the same disk only | encrypted copies in Oracle Object Storage; one was downloaded, restored and matched with live data | Yes |
| Photos and KYC files backed up (D2) | no | all 56 files copied, restored and identical | Yes |
| Encryption key can be replaced (D3) | one key, no copy | key versions, a `rotate-key` command and an escrow step in the runbook | Yes |
| Data lost in the worst case (D4) | up to 24 hours | up to about 15 minutes | Yes |
| Rollback includes the database (D5) | code only | the schema goes back too | Yes |
| People can see, correct, export and delete their data, and raise a grievance | no | yes, on the account and privacy pages | Yes |

T8.4 uses its fallback, a dump every 15 minutes instead of continuous WAL archiving, because the server has 1 GB of memory. A restore goes to a 15-minute point, not to any minute.

## M9 Performance and scale

Done when: search and listing stay under 100 ms at 20,000 products, guests get cached pages, and images are sized for where they are shown.

| ID | Task | Findings | Repo | Priority · Size | Status |
| --- | --- | --- | --- | --- | --- |
| T9.1 | **Fast search, part 1: read model.** A precomputed product-listing table (price, stock, rating, cover image) updated when products or stock change, with full-text and trigram indexes. Listing and search read from it. | P2 | Backend | P0 · L | Done |
| T9.2 | **Fast search, part 2: queries.** Count filters in one query, use keyset paging instead of OFFSET, and cache popular searches for 30 s. Fuzzy matching gives "Did you mean…" for typos (report: typo search returns nothing). | P2, UX | Both | P0 · M | Done |
| T9.3 | **Faster pages for guests.** Since T7.7 every page carries a fresh script nonce, so whole pages can no longer be cached at the edge. Instead cache what the pages are built from: catalogue and product API responses (`s-maxage` with `stale-while-revalidate`, fetch cache in the web app), and remove the duplicate session calls for anonymous visitors. Target: home TTFB under 300 ms. | P4 | Both | P1 · M | Done, speed target missed |
| T9.4 | **Right-sized images.** Generate 160, 480 and 960 px WebP versions at upload (with a backfill for existing images) and serve them with `srcset` / `next/image`. Product images get the product name as alt text. Move leaf components back to server components where possible. | P5, a11y | Both | P1 · M | Done |
| — | **More than one server.** Live capacity is limited to one small free VM (123 req/s against a 1,000 req/s launch target). T9.1–T9.4 raise what that one VM handles. Real horizontal scale needs a paid host. | P1 | — | **Skip (paid)** | Not built |

**Results (22 Dec 2026).**

| Goal | Before | After | Met |
| --- | --- | --- | --- |
| Search and listing at 20,000 products (database time on a laptop, no cache, median) | up to 1,794 ms | 4 to 38 ms | Yes |
| Guest pages: session calls per page | up to 3 | 0 from the third page view (the first two set the guest mark) | Yes |
| Catalogue API responses cached at the edge | browser only | Netlify edge, 30 s | Yes |
| Photo on a product card (live demo photo) | 22 KB | under 2 KB | Yes |
| Home page time to first byte under 300 ms (live, warm) | 0.83 to 0.93 s | 0.76 to 1.28 s | **No** |

The home page target is not reachable on this setup. The sign-in page, which loads no catalogue data,
takes 0.6 to 1.1 s as well, so the wait is Netlify's free function building a page for each visitor,
not our server (a live search answers in about 0.06 s after connecting). Reaching 300 ms needs either
whole pages cached at the edge, which means giving up the per-visit script nonce from T7.7, or paid
hosting nearer to visitors.

To repeat the search measurement: `make perf-search` in the backend repository.

## M10 Quality, operations and maintainability

Done when: every money-moving module has tests, a person is alerted to outages, changes reach a staging server before production, and code is organised by business area.

| ID | Task | Findings | Repo | Priority · Size | Status |
| --- | --- | --- | --- | --- | --- |
| T10.1 | **Tests for orders, returns, membership and shipping.** Integration tests for the money and stock paths, including refunds, partial returns and courier events. Make `POST /orders/{id}/pay` return the existing payment session when called twice. | E1, L9 | Backend | P0 · M | Done |
| T10.2 | **Tests for reviews, issues, notify and the M3/M4 handlers.** Cover the reward pools, voting, issue escalation and notification preferences. | E1 | Backend | P0 · M | Done |
| T10.3 | **Alerts reach a person.** Incident alerts by real email through Brevo's free tier, errors to Sentry's free tier (API and web), and the UptimeRobot monitors. *Needs from you:* Brevo and Sentry sign-ups (free, no card). | E2 | Both | P0 · S | Emails live; Sentry and UptimeRobot to do |
| T10.4 | **Staging server and automatic deploys.** A second free AMD micro runs staging. Merges to main deploy to staging automatically, and production deploys on a tag with rollback. Set the GitHub secrets so deploys run without a person. *Needs from you:* creating the second VM when Oracle has capacity. | A4, E3 | Backend | P1 · M | Built, not switched on |
| T10.5 | **Feature switches.** Admin settings switch a feature on for everyone, for nobody, or for a percentage or list of accounts. Both apps read them, so new work can ship switched off. | A4 | Both | P2 · S | Done |
| T10.6 | **Code organised by business area.** Rename `m3http`, `m4http`, `m5.sql` and `components/m3`–`m5` into domain packages. Split `checkout.go` (1,025 lines), `ProductEditor.tsx` (732) and `Portals.tsx` (637). Add an import boundary check so a module uses only its own queries. Moves only, no behaviour change. | A1, A2, A3 | Both | P2 · M | Done |
| T10.7 | **Usability and accessibility fixes.** The colour picker no longer offers storage sizes. Move "Admin sign-in" off the customer screen (direct link only). Fix hydration error #418 on the product page and the 16 controls under 24 px. | UX, a11y | Frontend | P1 · S | Done |
| T10.8 | **One brand name and search visibility.** Use "Siliconics" everywhere a person sees it. Rename the Netlify site address to match (free; *your decision*). Add robots rules and a sitemap, so indexing can be switched on with one setting when test mode ends. | UX, SEO | Frontend | P2 · S | Done except the rename decision |
| T10.9 | **Documentation.** Write a proper docs-repo README, an ADR folder with the main decisions so far, and Markdown copies of the BRD and TRS. Mark the LLD's unbuilt parts (OpenTelemetry tracing) as planned, and write a CONTRIBUTING and onboarding guide. | Docs, E5 | Docs | P2 · S | Done |
| — | **Bus factor of one.** Needs more people; T10.9's onboarding guide makes it easier for someone to join. | E5 | — | **Skip (not code)** | Not built |

**Results (22 Dec 2026).**

| Goal | Before | After | Met |
| --- | --- | --- | --- |
| Tests on the money modules (statements covered) | orders 82%, returns 75%, membership 62%, shipping 73% | 82%, 78%, 79%, 77% | Yes |
| Tests on reviews, issues, notifications, creators and promoters | 74%, 80%, 51%, 71% | 86%, 82%, 81%, 81% | Yes |
| A person is alerted to outages | messages to the test inbox only | real emails through Brevo: a test outage on the live server sent one when it started and one when it ended, and both arrived. Sentry and UptimeRobot are not set up | **Partly: needs your sign-ups** |
| Changes reach staging before the live site | deploys by hand | staging on merge, live on a tag, one command to go back | **Needs the second server** |
| Code by business area | files named after milestones | one folder per area, checked on every pull request | Yes |

The set-up steps for the two open rows are in the [runbook](oracle-setup.md#alerts-staging-and-automatic-deploys-m10).
`internal/architecture` listed 66 places where a module used another module's queries; all are gone since 23 Dec 2026.

Writing the T10.1 tests uncovered five real faults, all fixed: a courier update that arrived
before the parcel was saved was lost, which could leave an order on "Shipped"; a prepaid buyer was not refunded, and the units not
returned to stock, when a parcel came back undelivered; a refund was lost if the payment gateway was down; a membership
payment that arrived late kept both the membership and the returned Electrons; and the creator reward weights in Admin
settings were ignored.

## Second assessment (23 Dec 2026)

The assessors scored version 2 at **7.9/10**, up from 7.2, and confirmed that every attack that worked before now fails.
The overall score is the mean of 15 areas. It counts Modularity as 6, from the first, shallower review, not the 8.7 of the detailed one.

| Still open in the report | What we did or need |
| --- | --- |
| N1 (new, Low): search slow just after a bulk load | Fixed: the first search after a bulk load refreshes the table's statistics. Text searches at 20,000 products went from 152–199 ms to 10–41 ms |
| Privacy: internal IDs show when they were made | Fixed for new accounts, orders, payments, returns, issues, reviews, addresses, claims, memberships and grievances. Older rows keep their IDs |
| P4: slow first visit | Better: public pages now come from Netlify's cache ([decision 12](adr/0012-cached-pages-with-a-nonce.md)). Measured from India on the deploy preview: 0.12 s to the first byte for each further page (was 0.45 s) and about 0.9 s for a new visitor, most of it the connection. The first visit after 9 idle minutes took 2.1 s |
| E4: images not signed | Fixed: the image live since 23 Dec is signed, and the signature verifies |
| Listing.tsx is 544 lines | Fixed: split into five files, the largest 253 lines |
| Nightly journeys | Not in the report: the admin journey had failed since 22 Dec, because the test did not know about the setup code from T7.4. Repaired |
| E3: automated deploy off | Built. The owner has chosen to keep releases manual for now |
| E2: no central log store | Owner: Sentry sign-up (#91) |
| A1: 66 cross-module queries | Fixed: none left, and CI allows none. Stock, the audit log and webhook de-duplication became modules of their own, and no table is changed by two modules except the order tables, which checkout creates and orders runs ([decision 11](adr/0011-modules-own-their-tables.md)) |
| L5, A4 (staging), P1, E5, web address | Unchanged: they need the end of the demo, a second server, paid hosting, more people, or the owner's decision |

## Status of every finding

Checked on 22 Dec 2026 against the code on main, the live site and the results above.

| Finding | Status | What is true now |
| --- | --- | --- |
| **L1 High** Admin token forgeable | Fixed | Real keys are required and admin sessions are checked on every request |
| **L2 Medium** Limits fail open without Redis | Fixed | In-memory limits; launch deals refuse |
| **L3 Medium** Visitor address can be forged | Fixed | Trusted only with the proxy key |
| **L4 Low** Weak authenticator enrolment | Fixed | One-time setup code; each code works once |
| **L5 Low** Public test inbox | Partly | Shows one number's last 10 minutes and is rate-limited. It stays on while the site is a demo; `FEATURE_TEST_INBOX=false` turns it off |
| **L6 Low** Ledger protected only by the app | Fixed | Separate database login and a TRUNCATE trigger |
| **L7 Low** Inline scripts allowed | Fixed | Nonce on every script |
| **L8 Low** Supply chain | Fixed | go-jose upgraded, Actions pinned, binary removed |
| **L9 Info** Payment can start twice | Fixed | The second call returns the existing payment |
| **D1 High** Backups on the same disk | Fixed | Encrypted off-site copies every 15 minutes |
| **D2 Medium** Files not backed up | Fixed | Copied nightly to the same place |
| **D3 Medium** Single master key | Fixed | Can be rotated. The owner keeps the escrow copy, which we cannot check from here |
| **D4 Low** Up to 24 hours of data loss | Partly | About 15 minutes; no restore to an exact minute |
| **D5 Low** Rollback leaves the schema | Fixed | Schema and code go back together |
| **P1** One small server | Accepted | Needs paid hosting |
| **P2** Slow search | Fixed | 4 to 38 ms at 20,000 products |
| **P3** Pools equal the database limit | Fixed | 10 + 10 of 40 connections |
| **P4** Home page not cached | Partly | Its data is cached and guest sign-in calls are gone. The first byte still takes about 1.1 s, and longer after a quiet spell |
| **P5** Unoptimised images | Partly | Images are sized for where they are shown. The number of client components did not go down: 80 of 186 files (the report counted 75 of about 180) |
| **A1** Every module can reach every table | Fixed | Two checks refuse it: a module runs only its own queries and changes only its own tables. The generated package is still shared, and some reads join other tables |
| **A2** Folders named after milestones | Fixed | Named by business area |
| **A3** Large files | Fixed | The three named files are split. The largest file is now `launch.go`, 750 lines |
| **A4** No feature switches or staging | Partly | Switches are live; staging waits for the second server |
| **E1** Money modules untested | Fixed | 77 to 86% of statements covered |
| **E2** Nobody is alerted | Partly | Outage emails work. No Sentry, UptimeRobot or central log store yet |
| **E3** Automated deploy off | Open | Built; the owner keeps releases manual for now |
| **E4** Unpinned tooling | Fixed | Tools pinned, SBOM and coverage in CI, images signed since 23 Dec |
| **E5** One contributor | Accepted | The onboarding guide helps the next person |

Findings without a number:

| Area | Status | What is true now |
| --- | --- | --- |
| Data rights and grievances | Fixed | T8.6 and T8.7 |
| Sign-up reveals registered numbers | Fixed | Generic message, and the owner of the number is told by SMS |
| UUIDv7 shows creation time | Fixed for new records | Random IDs since 23 Dec; older records keep theirs |
| Accessibility and usability | Fixed | Colour picker, typo suggestions, admin link, alt text, small controls and error #418 |
| Brand name and search engines | Partly | "Siliconics" is used across the site; the web address is undecided. Indexing stays off while the site is a demo |
| Documentation | Fixed | T10.9 |

## Findings already addressed

- **P3 pools equal the DB limit:** the live server already runs `DATABASE_MAX_CONNS=10`. T7.1 makes it the default.
- **Restore never tested:** a nightly restore check has run since 30 Nov (`deploy/vm/restore-check.sh`). T8.1 extends it to the off-site copy.
- **Rollback and unsafe migrations:** CI blocks destructive migrations (`scripts/check-migrations.sh`), and `api/VERSIONING.md` sets the v2 policy. T8.5 completes the rollback side.

## Coverage check

| Report area | Tasks |
| --- | --- |
| Security L1–L9 | T7.1–T7.8, T10.1 (L9) |
| Privacy | T8.6, T8.7, T8.8 |
| Data integrity D1–D5 | T8.1–T8.5 |
| Performance P1–P5 | T7.1 (P3), T9.1–T9.4, skip (P1) |
| Architecture A1–A4 | T10.4, T10.5, T10.6 |
| Engineering E1–E5 | T7.8 (E4), T10.1–T10.4, T10.9, skip (E5) |
| Accessibility and usability | T9.2, T9.4, T10.7, T10.8 |
| Documentation | T10.9 |
