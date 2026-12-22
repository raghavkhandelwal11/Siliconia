# Assessment action plan

21 Dec 2026 · Source: third-party *Siliconia project assessment report* (score 7.2/10), checked against the code on main.

This plan turns every finding in the report into a task. It adds no new features: each task fixes or hardens something the BRD and TRS already ask for.

## How we work through it

- **One task = one branch = one pull request per repository.** A task that touches both repos gets one pull request in each, backend first. Each task is a GitHub issue in this repo (issues 68 to 98), under milestones M7–M10; skipped items are closed issues kept for the record.
- **Each pull request can be reverted on its own.** Database changes follow expand-then-contract, so reverting a pull request never needs a manual data fix.
- **Order:** P0 first, inside each milestone top to bottom. Milestones can overlap.
- **Free services only.** Tasks marked **Skip (paid)** or **Skip (not code)** stay listed so the report is fully covered, but they are not built now.

## Summary

| Milestone | Theme | Tasks | Findings covered |
| --- | --- | --- | --- |
| M7 | Security hardening | 8 | L1–L8, P3 |
| M8 | Data safety and privacy | 8 | D1–D5, privacy |
| M9 | Performance and scale | 4 | P1, P2, P4, P5 |
| M10 | Quality, operations and maintainability | 9 | E1–E5, A1–A4, L9, UX, docs |
| | **Total** | **29** to build, 2 listed as skipped | |

## M7 Security hardening

Done when: no configuration mistake can weaken authentication, limits hold with Redis down and count real visitors, and the supply chain is pinned.

| ID | Task | Findings | Repo | Priority · Size |
| --- | --- | --- | --- | --- |
| T7.1 | **Safe configuration defaults.** Default `APP_MODE` to `prototype`. The API refuses to start without real secrets unless `APP_MODE=local` or `ci` is set explicitly. Admin routes re-read the account's role and status from the database instead of trusting the token. The default pool sizes become API 10 and worker 10. | L1, P3 | Backend | P0 · S |
| T7.2 | **Limits fail closed.** When Redis is down, OTP send and verify and the launch-deal gate refuse with 503 instead of passing. Guest browsing falls back to an in-memory per-process limiter. | L2 | Backend | P0 · M |
| T7.3 | **Real visitor IP.** Netlify forwards the visitor's address with a secret header. The backend trusts `X-Forwarded-For` only when that secret matches (or from Caddy for direct traffic), so per-IP limits count visitors, not Netlify. | L3 | Both | P0 · S |
| T7.4 | **Admin authenticator hardening.** The first authenticator enrolment needs a one-time setup code printed by `make admin` / `run.sh admin`, not only an SMS code. Store the last used time step so a code cannot be reused within its 90 s window. | L4 | Backend | P1 · S |
| T7.5 | **Test inbox narrowed.** The inbox shows only the messages for the number you type, and only for 10 minutes. It is rate-limited, and it turns off with `FEATURE_TEST_INBOX=false`. The test banner stays hidden, but the sign-in page notes that it is a demo. | L5 | Both | P1 · S |
| T7.6 | **Ledger protected in the database.** The API connects as a non-owner role (migrations keep the owner role). That role has no UPDATE, DELETE or TRUNCATE on ledger and audit tables, and a trigger also blocks TRUNCATE. | L6 | Backend | P1 · M |
| T7.7 | **Strict script policy.** Move the theme script and hydration data to a per-request nonce and drop `'unsafe-inline'` from `script-src`. | L7 | Frontend | P2 · M |
| T7.8 | **Supply chain.** Upgrade go-jose past the 3 advisories. Pin GitHub Actions by commit SHA and `staticcheck` by version. Remove the committed 20 MB `demo` binary from the backend repo and ignore it. Add an SBOM and a test coverage report to CI. | L8, E4 | Both | P1 · S |

## M8 Data safety and privacy

Done when: a lost server loses at most minutes of data and nothing unreadable, and every person can see, correct, export and delete their data as the DPDP Act requires.

| ID | Task | Findings | Repo | Priority · Size |
| --- | --- | --- | --- | --- |
| T8.1 | **Off-site database backups.** Upload each nightly dump to Oracle Object Storage (free 20 GB, S3-compatible), keep 30 days, and have the restore check verify the remote copy. *Needs from you:* the bucket, namespace, region and access key (guide already given). | D1 | Backend | P0 · M |
| T8.2 | **Back up files.** Product images and KYC uploads are copied nightly and incrementally to the same bucket. The restore runbook covers files as well as data. | D2 | Backend | P0 · S |
| T8.3 | **Encryption key escrow and rotation.** Each encrypted value records the key version. A `rotate-key` command re-encrypts everything under a new master key. The runbook makes the escrow copy in a password manager a required step. | D3 | Backend | P1 · M |
| T8.4 | **Point-in-time recovery.** Continuous WAL archiving with WAL-G to the same bucket, so a restore can go to any minute and not only last night. *Check first that it fits the 1 GB server; if not, run hourly dumps instead.* | D4 | Backend | P2 · M |
| T8.5 | **Schema-aware rollback.** Deploy records the schema version before migrating. If the new release fails its health check, rollback runs the reversible down migrations back to that version before restarting the old image. | D5 | Backend | P2 · S |
| T8.6 | **See, correct and export my data.** An account page and API to download everything held about you (JSON) and to correct your name, email and addresses (phone via OTP). | Privacy | Both | P0 · M |
| T8.7 | **Delete my account and raise a grievance.** Deleting an account anonymises personal data while keeping the order, tax and ledger records the law requires, and signs the account out everywhere. Add a grievance request flow (API plus a page) with an acknowledgement and a deadline, which admins handle. | Privacy | Both | P0 · M |
| T8.8 | **No account discovery.** Seller and creator sign-up no longer reveals that a number is registered (`PHONE_IN_USE` becomes a generic message plus an SMS to the owner). Customer-facing order numbers become short random references, so UUIDv7 creation times are not exposed in URLs. | Privacy | Both | P2 · S |

## M9 Performance and scale

Done when: search and listing stay under 100 ms at 20,000 products, guests get cached pages, and images are sized for where they are shown.

| ID | Task | Findings | Repo | Priority · Size |
| --- | --- | --- | --- | --- |
| T9.1 | **Fast search, part 1: read model.** A precomputed product-listing table (price, stock, rating, cover image) updated when products or stock change, with full-text and trigram indexes. Listing and search read from it. | P2 | Backend | P0 · L |
| T9.2 | **Fast search, part 2: queries.** Count filters in one query, use keyset paging instead of OFFSET, and cache popular searches for 30 s. Fuzzy matching gives "Did you mean…" for typos (report: typo search returns nothing). | P2, UX | Both | P0 · M |
| T9.3 | **Faster pages for guests.** Since T7.7 every page carries a fresh script nonce, so whole pages can no longer be cached at the edge. Instead cache what the pages are built from: catalogue and product API responses (`s-maxage` with `stale-while-revalidate`, fetch cache in the web app), and remove the duplicate session calls for anonymous visitors. Target: home TTFB under 300 ms. | P4 | Both | P1 · M |
| T9.4 | **Right-sized images.** Generate 160, 480 and 960 px WebP versions at upload (with a backfill for existing images) and serve them with `srcset` / `next/image`. Product images get the product name as alt text. Move leaf components back to server components where possible. | P5, a11y | Both | P1 · M |
| — | **More than one server.** Live capacity is limited to one small free VM (123 req/s against a 1,000 req/s launch target). T9.1–T9.4 raise what that one VM handles. Real horizontal scale needs a paid host. | P1 | — | **Skip (paid)** |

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

| ID | Task | Findings | Repo | Priority · Size |
| --- | --- | --- | --- | --- |
| T10.1 | **Tests for orders, returns, membership and shipping.** Integration tests for the money and stock paths, including refunds, partial returns and courier events. Make `POST /orders/{id}/pay` return the existing payment session when called twice. | E1, L9 | Backend | P0 · M |
| T10.2 | **Tests for reviews, issues, notify and the M3/M4 handlers.** Cover the reward pools, voting, issue escalation and notification preferences. | E1 | Backend | P0 · M |
| T10.3 | **Alerts reach a person.** Incident alerts by real email through Brevo's free tier, errors to Sentry's free tier (API and web), and the UptimeRobot monitors. *Needs from you:* Brevo and Sentry sign-ups (free, no card). | E2 | Both | P0 · S |
| T10.4 | **Staging server and automatic deploys.** A second free AMD micro runs staging. Merges to main deploy to staging automatically, and production deploys on a tag with rollback. Set the GitHub secrets so deploys run without a person. *Needs from you:* creating the second VM when Oracle has capacity. | A4, E3 | Backend | P1 · M |
| T10.5 | **Feature switches.** Admin settings switch a feature on for everyone, for nobody, or for a percentage or list of accounts. Both apps read them, so new work can ship switched off. | A4 | Both | P2 · S |
| T10.6 | **Code organised by business area.** Rename `m3http`, `m4http`, `m5.sql` and `components/m3`–`m5` into domain packages. Split `checkout.go` (1,025 lines), `ProductEditor.tsx` (732) and `Portals.tsx` (637). Add an import boundary check so a module uses only its own queries. Moves only, no behaviour change. | A1, A2, A3 | Both | P2 · M |
| T10.7 | **Usability and accessibility fixes.** The colour picker no longer offers storage sizes. Move "Admin sign-in" off the customer screen (direct link only). Fix hydration error #418 on the product page and the 16 controls under 24 px. | UX, a11y | Frontend | P1 · S |
| T10.8 | **One brand name and search visibility.** Use "Siliconics" everywhere a person sees it. Rename the Netlify site address to match (free; *your decision*). Add robots rules and a sitemap, so indexing can be switched on with one setting when test mode ends. | UX, SEO | Frontend | P2 · S |
| T10.9 | **Documentation.** Write a proper docs-repo README, an ADR folder with the main decisions so far, and Markdown copies of the BRD and TRS. Mark the LLD's unbuilt parts (OpenTelemetry tracing) as planned, and write a CONTRIBUTING and onboarding guide. | Docs, E5 | Docs | P2 · S |
| — | **Bus factor of one.** Needs more people; T10.9's onboarding guide makes it easier for someone to join. | E5 | — | **Skip (not code)** |

**Results (22 Dec 2026).**

| Goal | Before | After | Met |
| --- | --- | --- | --- |
| Tests on the money modules (statements covered) | orders 82%, returns 75%, membership 62%, shipping 73% | 82%, 78%, 79%, 77% | Yes |
| Tests on reviews, issues, notifications, creators and promoters | 74%, 80%, 51%, 71% | 86%, 82%, 81%, 81% | Yes |
| A person is alerted to outages | messages to the test inbox only | email and Sentry are built, tested against stand-ins only | **Needs your sign-ups** |
| Changes reach staging before the live site | deploys by hand | staging on merge, live on a tag, one command to go back | **Needs the second server** |
| Code by business area | files named after milestones | one folder per area, checked on every pull request | Yes |

The set-up steps for the two open rows are in the [runbook](oracle-setup.md#alerts-staging-and-automatic-deploys-m10).
66 places where a module still uses another module's queries are listed in `internal/architecture`; the list may only shrink.

Writing the T10.1 tests uncovered five real faults, all fixed: a courier update that arrived
before the parcel was saved was lost, which could leave an order on "Shipped"; a prepaid buyer was not refunded, and the units not
returned to stock, when a parcel came back undelivered; a refund was lost if the payment gateway was down; a membership
payment that arrived late kept both the membership and the returned Electrons; and the creator reward weights in Admin
settings were ignored.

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
