<!-- Markdown copy of Technical_Requirements.docx, for reading and searching here. The Word file is the signed version. -->

**SILICONICS**

Technical Requirements Specification

------------------------------------------------------------------------

Functional and non-functional requirements, architecture, data, integrations and acceptance criteria for building the Siliconics electronics marketplace.

| **Document details** |  |
|:---|:---|
| Document | Technical Requirements Specification (TRS) |
| Project | Siliconics |
| Version | 1.3 (Draft) |
| Date | 23 November 2026 |
| Status | Draft for technical review |
| Intended readers | Developers, architects, QA, DevOps, project manager |
| Companion document | Business Requirements Document v1.1 (BRD). Every requirement here traces to a BRD requirement (BR-…) or a client decision (D-…). |
| Sources | Problem Statement; Functional Requirements Checklist; Non Functional Requirements; client decisions of 23 and 24 Nov 2026 (section 3) |

# Contents

1\. Introduction

2\. System overview

3\. Client decisions recorded for this version

4\. Technology stack

5\. Users, roles and access control

6\. Functional requirements

7\. Business rules and calculations

8\. Non-functional requirements

9\. Data model overview

10\. Integrations and simulated providers

11\. API and engineering standards

12\. Environments, deployment and operations

13\. Testing and acceptance

14\. Legal and regulatory compliance

15\. Assumptions and open questions

16\. Traceability to the BRD

17\. Change history

# 1. Introduction

## 1.1 Purpose

This document tells the delivery team exactly what to build for Siliconics and how well it must work. It turns the business requirements into precise, testable functional requirements (what the system does) and non-functional requirements (how fast, secure, available and accessible it must be), and fixes the technical approach for version 1.

## 1.2 Relationship to the Business Requirements Document

The BRD is the stable, non-technical description of the business and changes rarely. This TRS is the technical counterpart and is expected to change as design decisions are made. When the two disagree, the BRD states the business intent and this document must be corrected to meet it, unless the client changes the BRD.

## 1.3 Conventions

| **Convention** | **Meaning** |
|:---|:---|
| FR-\<MODULE\>-NN | Functional requirement, for example FR-LAU-04 (launch deals, number 4). |
| NFR-\<AREA\>-NN | Non-functional requirement, for example NFR-PERF-01. |
| D-NN | A decision confirmed by the client (section 3). |
| A-NN / Q-NN | An assumption made by the team / an open question for the client (section 15). |
| Must / Should / Could | Must = required for launch. Should = expected; launch can proceed without it if agreed. Could = desirable. |
| Money | All amounts are Indian rupees (₹), stored as integer **paise**. 1 Electron = ₹1 and is stored as an integer. |
| Time | Stored in UTC; shown to users in Indian Standard Time (IST, UTC+05:30). |

## 1.4 Scope of version 1

- A responsive website (desktop, tablet and phone) for all five user types. No native mobile apps in v1 (D-04).

- Payments, shipping, payouts and KYC checks use **simulated providers** that behave like the real services (D-05, D-06). Switching to real providers is a later, configuration-plus-adapter change.

- **v1 is a prototype that runs entirely on free services (D-20).** No paid plan, AI API or real money is used. Everything in this document is free to run and test. Paid providers and paid production hosting are planned separately in the paid-later/ folder and are **not part of this build** (D-24).

- Email uses a free real provider. SMS and WhatsApp are simulated, with OTPs shown in a test inbox (D-21); real SMS and WhatsApp are planned in paid-later/. Google sign-in is real.

- Outside services sit behind adapters; this build uses only free services and simulators, listed in docs/free-services.md.

- English user interface, built so other languages can be added later (A-01).

- Out of scope for v1: native apps, EMI payments, international selling, real money movement.

# 2. System overview

Siliconics is a multi-seller electronics marketplace with five user types, a paid membership (Electra Membership), a reward-points ledger (Electrons), member-only launch deals on new Made in India products, and a review ecosystem of approved creators, verified promoters and verified buyers.

## 2.1 High-level architecture

Figure 1 shows what this build runs on: free services only (D-20). The paid production architecture is kept in paid-later/ (D-24).

<img src="media/image1.png" title="Prototype architecture" style="width:6.25in;height:3.46875in" alt="Siliconics prototype architecture on one free Oracle Cloud VM" />

*Figure 1. Prototype architecture (free). Caddy on one Oracle Cloud Always Free VM serves the web app and API from one HTTPS address. Payments, shipping, payouts, KYC, SMS and WhatsApp are simulators; email (Brevo), Google sign-in, storage (R2) and monitoring use free tiers. GitHub Actions deploys over SSH.*

## 2.2 Main modules

| **Module** | **Responsibility** |
|:---|:---|
| Auth & accounts (AUTH) | Phone OTP and Google sign-up/sign-in, sessions, profiles, addresses, role registration. |
| Catalogue & search (CAT) | Products, categories, specifications, images, search and filters. |
| Product page (PDP) | Role-based product detail page. |
| Cart & checkout (CHK) | Guest and signed-in carts, wishlist, stock reservation, Electrons and payment selection, COD rules. |
| Payments (PAY) | Payment orders, capture, webhooks, refunds via the payment provider adapter. |
| Orders & shipping (ORD) | Order and shipment lifecycle via the shipping provider adapter; tracking. |
| Returns & issues (ISS) | 7-day return/replacement, issue tickets and their tracking. |
| Electra Membership (MEM) | Purchase, auto-renewal mandates, benefits. |
| Launch deals (LAU) | Launch stock, deal-unit calculation, member-only sale, oversell protection. |
| Electrons (REW) | Ledger of earning, maturing, spending, expiry, reversals and creator cash-out. |
| Reviews (REV) | Buyer reviews, creator review votes, feedback to manufacturers. |
| Creators (CRE) / Promoters (PRO) | Onboarding, approval, demo requests, reviews, reward pools, promotions. |
| Sellers (SEL) | Onboarding, KYC, listings, fulfilment, payouts, verified tag. |
| Discovery (DIS) | Home page, products of the week, recommendations. |
| Notifications (NOT) | Email, SMS, WhatsApp and in-app messages. |
| Admin (ADM) / Health (HLT) | Admin console, configuration, approvals, reports; synthetic health monitoring. |

# 3. Client decisions recorded for this version

The following points were missing from the original documents and were confirmed by the client on 23 November 2026. They are binding for this version and should also be written back into the BRD.

| **ID** | **Topic** | **Decision** |
|:---|:---|:---|
| D-01 | Accounts and roles | Each non-admin account has exactly **one role**. A person who wants a second role (for example a buyer who wants to sell) registers a separate account. |
| D-02 | Admins | At most **3 admin accounts**. After signing in, an admin can switch into any role's view. |
| D-03 | Sign-in | **Mobile number + OTP** is the primary, highlighted method. **Google sign-in** is offered as a second option. |
| D-04 | Platform | Responsive website only. Front end in **React**; back end and database chosen by the team for latency, efficiency and security (section 4). |
| D-05 | Payments | A **simulated payment gateway** in v1 (UPI, credit card, net banking). |
| D-06 | Shipping | No real aggregator yet. A **simulated shipping aggregator** that behaves realistically. |
| D-07 | Revenue | Siliconics earns a **commission on each sale**; the rest is paid out to the seller. |
| D-08 | Seller payouts | **Weekly**, for orders whose 7-day return window has closed, minus commission. |
| D-09 | Returns | **7-day return or replacement** from delivery. Refunds go to the original payment method; Electrons are returned as Electrons. |
| D-10 | Launch stock | Siliconics **buys a limited number of launch units** from the seller at a discount. Part of that stock is sold to members at 80% off and the rest at the normal price. After this stock is sold, further sales happen at normal rates through the seller. |
| D-11 | Deal units | The system calculates the **largest number of 80%-off units that keeps Siliconics' profit at 4% or more of the purchase cost**. The rest of the launch stock is sold at the normal price (section 7.1). |
| D-12 | Deal limit per member | The **seller sets** the maximum discounted units one member may buy for each launch. |
| D-13 | Electrons timing | Electrons are **pending** at purchase and become **usable after the 7-day return window** closes. A cancellation or return removes them. |
| D-14 | Electrons expiry | Each batch of Electrons **expires 12 months after it becomes usable**, with reminders before expiry. |
| D-15 | Creator rewards | Each product has a **creator reward pool**, split by verified-buyer agrees and weighted so earlier reviewers get a bigger share (section 7.4). |
| D-16 | Creator cash-out | Creators can convert Electrons to money in their bank account: **minimum ₹250**, paid **weekly**, 1 Electron = ₹1. |
| D-17 | Creator criteria | At least **5,000 followers/subscribers** on one platform, active in the last 3 months, tech-related content; an admin makes the final decision. |
| D-18 | Membership renewal | Electra Membership **auto-renews** (opt-out) using a saved payment mandate; members can cancel at any time. |
| D-19 | Notifications | **Email, SMS, WhatsApp and in-app** notifications. |
| D-20 | Prototype on free services | v1 is a **prototype** that must run on **free services only**: no paid plans, no AI/LLM APIs, no real money. Paid services are integrated later; the code is ready for them behind adapters (24 Nov 2026). |
| D-21 | Prototype messaging | **SMS and WhatsApp are simulated** in the prototype; OTPs and messages appear in a protected test inbox. Email and Google sign-in are real (free). |
| D-22 | Production-like prototype | The prototype must behave as smoothly as production: same services, code, data model and flows. Only hosting, provider settings and capacity differ. |
| D-23 | Parallel CI | Continuous integration must support **parallel fixes and testing**: every pull request runs the full checks in parallel jobs, and nothing merges unless they pass. |
| D-24 | Paid plans kept separate | Everything that costs money (paid providers, production hosting, paid tools, MCP servers, AI services) is planned only in the paid-later/ folder. The main documents describe only the free build, so there is no confusion while building (24 Nov 2026). |

# 4. Technology stack

The client chose React for the front end and asked the team to choose the back end and database for the best latency, efficiency and security. The recommended stack is below; the reasons follow.

| **Layer** | **Choice** | **Why** |
|:---|:---|:---|
| Web front end | **React 19 with Next.js** (App Router), TypeScript, Tailwind CSS, Radix UI primitives | Next.js is React with server-side rendering: product and home pages load fast on mobile networks and are indexed well by search engines. Radix gives accessible components out of the box. |
| API and worker | **Go 1.23+** (chi router, pgx driver, sqlc for type-safe SQL) | Go handles thousands of concurrent requests with low, predictable latency and small memory use, which suits launch rushes of 1,000+ requests per second on modest servers. Compiled, statically typed, memory-safe, with a small dependency surface and a strong security record. |
| Architecture style | **Modular monolith** + separate background worker | One deployable API with strict internal module boundaries. Far simpler to build, test and operate than microservices at this scale, while still scaling horizontally. Modules can be split out later if needed. |
| Main database | **PostgreSQL 16** (managed, Multi-AZ, point-in-time recovery) | Full ACID transactions and row-level locking for money, stock and the Electrons ledger. Mature, fast, and rich in features (JSONB, full-text search, constraints). |
| Cache, counters, queue | **Redis 7** (managed) | Sub-millisecond cache, rate-limit counters, atomic launch-deal stock counters, background job queue (asynq) and live in-app notifications. |
| Search | PostgreSQL full-text + trigram search in v1; **Meilisearch** when the catalogue grows | No extra system to run at launch; a clear upgrade path for typo-tolerant search. |
| Files | S3-compatible **object storage** (Cloudflare R2 free or MinIO) | Images, review photos, invoices and encrypted KYC documents stay out of the database. |
| Hosting | **Free tier**: one Oracle Cloud Always Free VM with Docker Compose (section 12.1) | Always on, Indian region, no cost. Paid hosting is planned in paid-later/. |
| Infrastructure as code | **Docker Compose** + bootstrap script (local, CI, prototype VM) | The same container images run everywhere. |
| CI/CD | **GitHub Actions** + GitHub Container Registry (free) | Parallel test jobs on every pull request, automatic deploys from main (section 12.3). |
| Observability | **OpenTelemetry** → Grafana Cloud free tier; **Sentry** free tier for errors; UptimeRobot free | Logs, metrics and traces across web, API and worker, feeding the admin health monitor. |
| Testing tools | Go test, Vitest, **Playwright** (end-to-end), **k6** (load), axe-core (accessibility) | Covers every test type in section 13. |

|  |
|----|
| **Alternative considered:** Node.js (NestJS) for the API would let the whole team use TypeScript. It is a valid option if hiring Go developers is hard, but Go gives lower latency and memory use under the launch-rush load in NFR-CAP-02, which is why it is recommended. |

# 5. Users, roles and access control

## 5.1 Roles

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-ROLE-01 | Every account has exactly one role: Buyer, Seller, Promoter, Creator or Admin. The role is fixed at registration. | Must | D-01, BR-ACC-07 |
| FR-ROLE-02 | The same mobile number or Google account may be used for accounts of **different** roles, but only one account per role. Uniqueness is enforced on (verified phone, role) and (Google subject, role). | Must | D-01 |
| FR-ROLE-03 | Sign-in asks which kind of account to use when one phone number or Google account has more than one role account. | Must | D-01 |
| FR-ROLE-04 | A Buyer account is either a standard buyer or an Electra Member. Membership is a status on the Buyer account, not a separate role. | Must | BR-MEM-01 |
| FR-ROLE-05 | Guests (not signed in) can browse, search and use a cart, but cannot buy, review, vote or request anything. | Must | BR-ACC-03, 04 |
| FR-ROLE-06 | No more than **3 active admin accounts** can exist. Creating a fourth is rejected by the system (enforced in the database, not only the UI). Admin accounts are created only by an existing admin. | Must | D-02, BR-ACC-09 |
| FR-ROLE-07 | After signing in, an admin can **switch into the view of any role** (Buyer, Seller, Promoter, Creator) to support users and test features. While switched, a persistent banner shows the active role and every action is written to the audit log as "admin X acting as role Y". | Must | D-02 |
| FR-ROLE-08 | When switched into a role, an admin cannot complete real payouts, cash-outs or approvals on behalf of another user; test purchases are flagged as synthetic. | Must | A-02 |
| FR-ROLE-09 | Seller, Creator and Promoter accounts go through an approval lifecycle: Draft → Submitted → Under review → Approved / Rejected (with reason) → Suspended (by admin). Only Approved accounts can use role features. | Must | BR-ADM-01 |

## 5.2 Permission matrix

| **Capability** | **Guest** | **Buyer** | **Member** | **Seller** | **Creator** | **Promoter** | **Admin** |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Browse, search, cart | Yes | Yes | Yes | View | View | View | Yes |
| Buy, track orders, returns, issues | – | Yes | Yes | – | – | – | As role\* |
| Buy launch deal at 80% off | – | – | Yes | – | – | – | As role\* |
| Cash on delivery (\< ₹8,000) | – | – | Yes | – | – | – | – |
| Earn / spend Electrons on purchases | – | Yes | Yes | – | – | – | – |
| Buyer review, vote on creator reviews | – | Yes | Yes | – | – | – | – |
| Send feedback to manufacturer | – | Yes | Yes | – | – | – | – |
| List products, fulfil orders | – | – | – | Yes | – | – | As role\* |
| Request demo, post creator review | – | – | – | – | Yes | – | As role\* |
| Cash out Electrons to bank | – | – | – | – | Yes | See Q-03 | – |
| Promote products | – | – | – | – | – | Yes | As role\* |
| Approvals, configuration, reports | – | – | – | – | – | – | Yes |
| Health monitor | – | – | – | – | – | – | Yes |

*\* When switched into that role (FR-ROLE-07), within the limits of FR-ROLE-08.*

# 6. Functional requirements

## 6.1 Authentication and accounts (AUTH)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-AUTH-01 | Sign-up and sign-in screens present **mobile number + OTP** as the primary, visually highlighted option and **Continue with Google** as a secondary option. | Must | D-03 |
| FR-AUTH-02 | OTP: 6 digits, valid for 5 minutes, single use, at most 5 wrong attempts per OTP. Resend allowed after 30 seconds, at most 3 sends per number per 15 minutes. OTPs are stored only as hashes. | Must | D-03, NFR-SEC |
| FR-AUTH-03 | Indian mobile numbers only in v1 (+91, 10 digits, validated). | Must | A-03 |
| FR-AUTH-04 | Google sign-in uses OAuth 2.0 / OpenID Connect with PKCE. Accounts created with Google must verify a mobile number by OTP before their first order or role application (needed for delivery and SMS updates). | Must | D-03, A-04 |
| FR-AUTH-05 | Sessions use secure, HttpOnly, SameSite cookies: a short-lived access token (15 minutes) and a rotating refresh token (30 days, revoked on sign-out, reuse detection revokes the whole session family). | Must | NFR-SEC |
| FR-AUTH-06 | Admins must use a second factor (TOTP authenticator app) in addition to OTP. Admin sessions expire after 30 minutes of inactivity. | Must | NFR-SEC |
| FR-AUTH-07 | Users can see and sign out of their active sessions, edit their profile and manage delivery addresses (with Indian PIN code validation). | Must | BR-ACC |
| FR-AUTH-08 | Users can request account deletion. Personal data is erased or anonymised within 30 days, except records the law requires us to keep (invoices, tax records). | Must | NFR-PRIV |
| FR-AUTH-09 | A guest cart is kept against an anonymous device ID and merged into the account cart at sign-in (quantities added, capped by stock and limits). | Should | BR-ACC-06 |

## 6.2 Catalogue and search (CAT)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-CAT-01 | Products have: name, model name, brand/company, category, key specifications (structured, per category), description, MRP, selling price (≤ MRP), stock, images (at least 3, at most 10), warranty and replacement conditions, country of origin, "Made in India" flag, and optional variants (for example colour or storage). | Must | BR-CAT-04 |
| FR-CAT-02 | Products can be marked **Local (Made in India)** and **Launch exclusive**; both are filterable and can be featured on the home page. | Must | BR-CAT-02, 03 |
| FR-CAT-03 | Category tree managed by admins; each category defines its specification fields and the commission rate (D-07). | Must | D-07 |
| FR-CAT-04 | Search by keyword across name, model, brand and specifications, with filters (category, price range, brand, rating, Local, in stock, launch deals) and sorting (relevance, price, newest, rating, popularity). | Must | BR-CAT-01 |
| FR-CAT-05 | Search returns results in under 500 ms at the 95th percentile for the v1 catalogue size. | Must | NFR-PERF |
| FR-CAT-06 | Admins can hide any listing immediately (for example for policy breaches); hidden products cannot be bought. | Must | BR-ADM |

## 6.3 Product detail page (PDP)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-PDP-01 | The page renders the fields and actions for the viewer's role exactly as in the BRD product-page matrix (BR-PDP-01). Role-specific actions are also enforced by the API, not just hidden in the UI. | Must | BR-PDP-01 |
| FR-PDP-02 | Buyers see original price (MRP, struck through) and selling price with the discount %, stock left, Buy / Add to cart / Wishlist, and the Electrons they would earn (calculated with the rules in section 7.2 for their membership status). | Must | BR-PDP-03, 04 |
| FR-PDP-03 | During a live launch deal, members see **"Buy with 80% discount"** instead of the normal Buy button, the deal units remaining, and their personal limit (D-12). Non-members see the normal price and an invitation to join Electra Membership. | Must | BR-LAU-03 |
| FR-PDP-04 | Reviews are organised into tabs or collapsible sections: **Promoted by**, **Creator reviews** (default sort: most agreed), **Buyer reviews** (default sort: most helpful, with photos filter). Each section shows a summary first and loads more on demand (10 per page). | Must | BR-PDP-02 |
| FR-PDP-05 | Each creator review shows thumbs up / thumbs down counts; signed-in buyers can vote (FR-REV-04). | Must | BR-REV-02 |
| FR-PDP-06 | The company section shows description and links (website, LinkedIn, YouTube, others) and the verified tag if earned. | Must | BR-SEL-03, 04 |
| FR-PDP-07 | Promoters see a **Promote** button; creators see **Request product demo** and **Add review**. | Must | BR-PDP-01 |
| FR-PDP-08 | A "Similar and related products" carousel appears on every product page (section 6.16). | Must | BR-PDP-05 |

## 6.4 Cart, wishlist and checkout (CHK)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-CHK-01 | Cart holds products from multiple sellers. Prices and stock are re-validated at checkout; the buyer is told about any change before paying. | Must | BR-ACC-03 |
| FR-CHK-02 | Checkout requires sign-in and a verified mobile number. | Must | BR-ACC-04 |
| FR-CHK-03 | Placing an order **reserves stock for 10 minutes** while payment completes. Unpaid reservations are released automatically. | Must | BR-LAU-06 |
| FR-CHK-04 | Buyers can apply any whole number of available Electrons, from 1 up to the full payable amount. If Electrons cover the whole amount, no payment gateway step is needed. | Must | BR-REW-06 |
| FR-CHK-05 | Payment methods: UPI, credit card, net banking (via the payment adapter), Electrons, and cash on delivery when eligible. | Must | BR-PAY-01, 02 |
| FR-CHK-06 | Cash on delivery is offered only if **all** are true: buyer is an Electra Member; order value is **below ₹8,000** (A-05); the order contains no launch-deal units (A-06); the delivery PIN code supports COD. | Must | BR-PAY-03 |
| FR-CHK-07 | No EMI option is shown anywhere. | Must | BR-PAY-04 |
| FR-CHK-08 | Order placement is idempotent: retrying with the same idempotency key never creates a second order or charge. | Must | NFR-REL |
| FR-CHK-09 | One checkout creates one order with one sub-order (shipment) per seller; launch stock owned by Siliconics forms its own sub-order. | Must | D-10 |
| FR-CHK-10 | Wishlist: add/remove, move to cart, notify when back in stock or price drops (opt-in). | Should | BR-ACC-05 |

## 6.5 Payments (PAY)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-PAY-01 | All payment logic talks to a PaymentProvider interface. v1 uses the **simulated gateway** (section 10.2); a real gateway can be added as another implementation. | Must | D-05 |
| FR-PAY-02 | Payment states: Created → Pending → Captured / Failed / Expired; Refund states: Requested → Processing → Refunded / Failed. | Must | D-05 |
| FR-PAY-03 | The order is confirmed only after a signed, verified payment webhook (or a server-side status check), never from the browser redirect alone. | Must | NFR-SEC |
| FR-PAY-04 | Webhooks are verified (HMAC signature, timestamp within 5 minutes), processed idempotently, and stored for audit. | Must | NFR-SEC |
| FR-PAY-05 | Refunds return money to the original method and Electrons to the Electrons balance, in the same proportions as paid. | Must | D-09 |
| FR-PAY-06 | A daily job reconciles payments, refunds and orders with provider records and flags mismatches to admins. | Must | NFR-REL |
| FR-PAY-07 | Siliconics never stores card numbers or UPI PINs; card entry happens on the provider's page or hosted fields. | Must | NFR-SEC |
| FR-PAY-08 | Recurring mandates (UPI AutoPay / card standing instruction) are supported for membership auto-renewal (FR-MEM-04). | Must | D-18 |

## 6.6 Orders, shipping and tracking (ORD)

Each seller sub-order moves through these states. Every change is time-stamped and shown to the buyer in plain words.

| **State** | **Meaning** | **Can move to** |
|:---|:---|:---|
| PENDING_PAYMENT | Order placed, stock held for 10 minutes | CONFIRMED, EXPIRED |
| CONFIRMED | Payment captured (or COD accepted) | PACKED, CANCELLED |
| PACKED | Seller has packed the items | SHIPPED, CANCELLED |
| SHIPPED | Handed to courier, tracking number issued | OUT_FOR_DELIVERY, RTO |
| OUT_FOR_DELIVERY | With the delivery agent today | DELIVERED, RTO |
| DELIVERED | Received by buyer; 7-day return window starts | Return / replacement flow (6.7) |
| EXPIRED | Payment not completed in time; stock released | — (final) |
| CANCELLED | Cancelled before shipping; refund issued | — (final) |
| RTO | Returned to origin after failed delivery; refund issued | — (final) |

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-ORD-01 | Buyers see a clear order timeline with the current status, expected delivery date and courier tracking for every shipment. | Must | BR-ORD-01 |
| FR-ORD-02 | Buyers can cancel a sub-order before it is SHIPPED; payment and Electrons are refunded automatically. | Must | D-09 |
| FR-ORD-03 | All shipping goes through a ShippingProvider interface. v1 uses the **simulated aggregator** (section 10.3): PIN-code serviceability, delivery estimate, shipment creation with tracking (AWB) number, pickup, status updates by webhook, COD collection and RTO. | Must | D-06 |
| FR-ORD-04 | Sellers see new orders, mark them packed, generate the shipping label and invoice, and hand over for pickup. | Must | BR-SEL-02 |
| FR-ORD-05 | A GST-compliant tax invoice is generated for every delivered sub-order (seller or Siliconics as supplier, as applicable) and available to the buyer to download. | Must | NFR-COMP |
| FR-ORD-06 | Order status changes trigger notifications per the event catalogue (section 6.17). | Must | D-19 |

## 6.7 Returns, replacements and issues (ISS)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-ISS-01 | Buyers can request a **return or replacement** for any delivered item within **7 days of delivery**, choosing a reason and optionally adding photos (required for damaged or faulty items). | Must | D-09 |
| FR-ISS-02 | Return flow: Requested → Approved / Rejected (seller or admin, with reason) → Pickup scheduled → Picked up → Received & checked → Refunded (return) or Replacement shipped (replacement). | Must | D-09 |
| FR-ISS-03 | Raising any other issue (missing item, wrong item, payment problem, other) takes **at most 3 steps**: choose order/item → choose issue type → describe (optional photo) and submit. | Must | BR-ORD-02 |
| FR-ISS-04 | Issue states: Open → In progress → Waiting for customer → Resolved → Closed (auto-closes 7 days after Resolved, can be reopened before). The buyer sees status and the full message history. | Must | BR-ORD-03 |
| FR-ISS-05 | Every issue gets a first response within 24 hours (A-07); overdue issues are highlighted to admins. | Should | BR-ORD-02 |
| FR-ISS-06 | Returns reverse the item's pending Electrons and any creator or promoter reward linked to the item. | Must | D-13 |

## 6.8 Electra Membership (MEM)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-MEM-01 | Buyers can buy Electra Membership for **₹650 per year** (configurable by admin) using money, Electrons or a mix. | Must | BR-MEM-02, 03 |
| FR-MEM-02 | Membership lasts 365 days from activation. Renewal extends from the current expiry date, so no days are lost. | Must | BR-MEM |
| FR-MEM-03 | Membership benefits apply from the moment of activation: launch deals, 2% Electrons rate, COD eligibility. | Must | BR-MEM-04–06 |
| FR-MEM-04 | **Auto-renewal is on by default** (opt-out). At purchase the member authorises a recurring mandate (simulated UPI AutoPay / card standing instruction). The member can turn auto-renewal off at any time in their account. | Must | D-18 |
| FR-MEM-05 | Before each renewal charge, the member gets a pre-debit notification at least 24 hours in advance (plus reminders 7 days and 1 day before expiry). Failed renewals are retried up to 3 times over 3 days; then membership lapses with a notification. | Must | D-18, NFR-COMP |
| FR-MEM-06 | A member can renew manually at any time, including with Electrons. | Must | BR-MEM-03 |
| FR-MEM-07 | Turning off auto-renewal keeps benefits until the current period ends; the current period is not refunded (A-08). | Must | A-08 |

## 6.9 Launch deals (LAU)

|  |
|----|
| **How launch stock works (D-10, D-11):** Siliconics buys N units of a new local product from the seller at a discounted cost. The system calculates k, the largest number of units that can be sold at 80% off while Siliconics still makes at least 4% profit on what it paid. Those k units are sold to Electra Members first come, first served; the other N − k units are sold at the normal price. After all N units are sold, the product continues to sell at the normal price from the seller's own stock. |

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-LAU-01 | Admins create a launch with: product, seller, units bought (N), seller discount % or cost per unit (C), normal price (P), deal discount (default 80%), minimum profit (default 4% of cost), per-member limit (entered as agreed with the seller, D-12), start date and time, and how the normal-price stock opens (A-09). | Must | D-10–12 |
| FR-LAU-02 | The system calculates the number of deal units k with the formula in section 7.1, shows the expected revenue, profit and profit % for the plan, and blocks launches where k = 0 with a clear explanation. | Must | D-11 |
| FR-LAU-03 | Launch stock is owned by Siliconics and recorded as purchased inventory with its cost, separate from the seller's own stock. A purchase record (quantity, cost, seller invoice) is kept for accounting. | Must | D-10 |
| FR-LAU-04 | Launch states: Draft → Scheduled (countdown shown, members can opt in to an alert) → Live → Deal sold out → Normal-price stock on sale → Completed (all N units sold). | Must | BR-LAU |
| FR-LAU-05 | Only signed-in Electra Members can buy deal units, up to the per-member limit across all their orders for that launch. | Must | BR-LAU-01, BR-LAU-10 |
| FR-LAU-06 | Deal units are allocated **first come, first served** in the order reservations succeed. | Must | BR-LAU-02 |
| FR-LAU-07 | **Never oversell.** The deal-unit counter and per-member counter are decremented atomically; a database constraint guarantees remaining deal units can never go below zero. A unit is held for 10 minutes for payment, then returned to the pool if unpaid. | Must | BR-LAU-06 |
| FR-LAU-08 | When all deal units are sold (and none are held), the product shows **"All items on discount were purchased"** with Buy and Add to cart disabled. If held units are released, the deal re-opens automatically. | Must | BR-LAU-04 |
| FR-LAU-09 | Buy and Add to cart come back at the normal price when the normal-price stock opens (A-09) and, after launch stock runs out, when the seller's own stock is available. | Must | BR-LAU-05 |
| FR-LAU-10 | Launch-deal orders must be prepaid (no COD) (A-06). | Must | A-06 |
| FR-LAU-11 | During a launch, a **virtual waiting room** admits buyers to the deal page at a controlled rate when traffic exceeds a configured threshold, showing their place in the queue. | Should | NFR-CAP-02 |
| FR-LAU-12 | Each launch has a profit-and-loss report: units sold at deal and normal price, revenue, cost, profit and profit %. | Must | D-11 |

## 6.10 Electrons ledger (REW)

Electrons are implemented as an **append-only ledger**: balances are never edited directly, only derived from ledger entries. Each earning creates a **lot** with its own status and expiry date, which makes expiry, reversal and audit exact.

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-REW-01 | Ledger entry types: EARN_PURCHASE, EARN_CREATOR_POOL, EARN_PROMOTER, SPEND_ORDER, SPEND_MEMBERSHIP, REFUND, REVERSAL, EXPIRY, CASH_OUT, ADMIN_ADJUSTMENT (with reason and second-admin approval). | Must | BR-REW |
| FR-REW-02 | Earning on purchases follows section 7.2. The buyer's membership status **at the time the order is placed** decides the rate. | Must | BR-REW-03, 04 |
| FR-REW-03 | Earned Electrons are **Pending** until the item's return window closes (delivery + 7 days), then become **Available**. Cancelled or returned items reverse their pending Electrons. | Must | D-13 |
| FR-REW-04 | Each lot **expires 12 months after it becomes Available**. Reminders are sent 30 days and 7 days before expiry. | Must | D-14 |
| FR-REW-05 | Spending uses the lots that expire soonest first (FIFO by expiry date). | Must | D-14 |
| FR-REW-06 | Users see their available balance, pending balance, next expiry, and full history with links to the related orders. | Must | BR-REW |
| FR-REW-07 | Electrons cannot be transferred between accounts. | Must | A-10 |
| FR-REW-08 | All ledger writes happen in the same database transaction as the business event that causes them (order, refund, payout). | Must | NFR-REL |
| FR-REW-09 | Earning rates, thresholds, rounding and expiry period are admin configuration, not hard-coded. Changes apply only to orders placed after the change. | Must | BR-REW |

## 6.11 Creator cash-out (REW-CO)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-CO-01 | Creators can request cash-out of Available Electrons at **1 Electron = ₹1**, with a **minimum of 250 Electrons (₹250)** per request. | Must | D-16 |
| FR-CO-02 | Before the first cash-out, the creator completes payout KYC: PAN and bank account (account number + IFSC), checked through the KYC adapter (simulated PAN check and penny-drop in v1). | Must | D-16, NFR-COMP |
| FR-CO-03 | Requests are paid in a **weekly payout batch** (every Monday, covering requests made up to Sunday 23:59 IST) through the PayoutProvider adapter (simulated in v1). | Must | D-16 |
| FR-CO-04 | Electrons are moved to a "payout in progress" state when requested and deducted when paid; failed payouts return them to the balance with a notification. | Must | D-16 |
| FR-CO-05 | Tax deducted at source (TDS) is applied where required by law and shown on a payout statement; the rate and threshold are configuration (Q-05). | Must | NFR-COMP |

## 6.12 Reviews and feedback (REV)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-REV-01 | Buyers can review an item only after it is **delivered** (verified purchase): 1–5 stars, text up to 2,000 characters, up to 5 photos. One review per order item, editable. | Must | BR-REV-01 |
| FR-REV-02 | Reviews pass automatic checks (profanity, personal data, spam) before publishing; anyone can report a review and admins moderate reports. | Must | BR-ADM |
| FR-REV-03 | Buyer reviews can be marked helpful by other buyers; "most helpful" sorting uses these votes. | Should | BR-PDP-02 |
| FR-REV-04 | Signed-in buyers can give each creator review one thumbs up or thumbs down, and change it. Only votes from buyers with a **delivered purchase of that product** count towards creator rewards (marked "verified"). | Must | BR-REV-02, D-15 |
| FR-REV-05 | Buyers can send private product feedback to the manufacturer (category + message). Sellers see it in a feedback inbox and can reply once. | Should | BR-REV-03, BR-SEL-05 |

## 6.13 Creator programme (CRE)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-CRE-01 | Creator registration collects: name, verified mobile, email, social profiles (platform, URL, follower count, follower screenshot), content niche, sample content links, and acceptance of the current creator terms (version and time stored). | Must | BR-CRE-01, 03 |
| FR-CRE-02 | The system checks the stated minimum criteria: **at least 5,000 followers/subscribers on one platform**, activity in the last 3 months, tech-related content. Applications below the bar are flagged; an admin makes the final decision with a recorded reason. | Must | D-17, BR-CRE-02, 04 |
| FR-CRE-03 | Approved creators can **request a product demo** for unboxing, review and rating. The seller approves or declines; approved demos are shipped through the shipping adapter and tracked. The creator is expected to post a review within 30 days (A-11). | Must | BR-CRE-05 |
| FR-CRE-04 | Approved creators can post one review per product: rating 1–5, written review, and links to their video or post (YouTube, Instagram, Telegram), shown as an embed or link card. Each review records its publish time, which decides its rank (1st, 2nd, …) for rewards. | Must | BR-CRE-06, 08 |
| FR-CRE-05 | Creators have a dashboard: reviews, votes received, pool earnings per product, Electrons balance, cash-out (section 6.11). | Must | BR-CRE-07 |
| FR-CRE-06 | Creator rewards are calculated with the pool formula in section 7.4. | Must | D-15 |
| FR-CRE-07 | The home page "For Content Creators" page explains the programme, criteria and rewards, with a call to apply. | Must | BR-ACC-02 |

## 6.14 Promoter programme (PRO)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-PRO-01 | Promoter registration (individual or company) collects identity or company details, the startup(s) invested in, and proof of investment (for example share certificate or investment agreement), plus acceptance of promoter terms. | Must | BR-PRO-01 |
| FR-PRO-02 | Verification needs both an admin check of the documents and confirmation by the startup's seller account that the promoter is an investor. | Must | BR-PRO-02, A-12 |
| FR-PRO-03 | A verified promoter can press **Promote** only on products of startups they are verified for; the product then lists them under "Promoted by". | Must | BR-PRO-03, 04 |
| FR-PRO-04 | Sellers can optionally set a promoter reward per product: Electrons per sale or a profit share %. Rewards accrue on delivered sales after the return window and are recorded in the ledger. | Must | BR-PRO-05 |
| FR-PRO-05 | Promoters have a dashboard showing promoted products, sales and rewards. | Should | BR-PRO |

## 6.15 Sellers (SEL)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-SEL-01 | Seller registration: business type (individual or company), legal name, PAN, GSTIN, registered and pickup addresses, bank account (penny-drop check via adapter), and documents (for example certificate of incorporation). An admin verifies before approval. | Must | BR-SEL-01 |
| FR-SEL-02 | Sellers manage listings (create, edit, pause), inventory, prices, warranty terms and images, and the company profile. | Must | BR-SEL-02, 03 |
| FR-SEL-03 | Sellers fulfil orders (FR-ORD-04) and handle returns (FR-ISS-02). | Must | BR-ORD |
| FR-SEL-04 | Payouts: each delivered order line becomes payable once its return window closes. Weekly payouts (every Monday) pay the sum of payable lines minus the category commission and any refunds or adjustments, with a downloadable statement. | Must | D-07, D-08 |
| FR-SEL-05 | Siliconics issues a monthly commission invoice to each seller. | Must | D-07, NFR-COMP |
| FR-SEL-06 | **Verified tag:** recalculated daily; granted automatically when the seller's delivered, non-returned sales across all products exceed **₹4,00,000 in the last 12 months** (A-13). | Must | BR-SEL-04 |
| FR-SEL-07 | Sellers can approve or decline creator demo requests and confirm promoters (FR-CRE-03, FR-PRO-02). | Must | BR-CRE-05, BR-PRO-02 |
| FR-SEL-08 | Sellers see a dashboard with sales, orders to fulfil, returns, ratings, feedback and payouts. | Must | Q-07 |

## 6.16 Discovery and recommendations (DIS)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-DIS-01 | Home page sections: hero (current or upcoming launch deal), Products of the week, Local picks, Popular products, Recommended for you (signed in) or Trending (guests), categories, and "For Content Creators" / "For Promoters" panels. | Must | BR-ACC-01, 02 |
| FR-DIS-02 | **Products of the week** are recalculated every Monday 00:00 IST from the previous 7 days, using a score that combines units sold and a Bayesian average rating (weights configurable). | Should | BR-DIS-01 |
| FR-DIS-03 | **Recommendations** in v1 are rule-based: frequently bought together, same category and price band as past purchases, and recently viewed. The design allows a machine-learning model later. | Should | BR-DIS-02 |
| FR-DIS-04 | "Similar and related products" on the product page uses the same rules (same category, close specs and price, frequently bought together). | Must | BR-PDP-05 |

## 6.17 Notifications (NOT)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-NOT-01 | Notifications are sent through four channels: **email, SMS, WhatsApp and in-app** (a bell with unread count, updated live). | Must | D-19 |
| FR-NOT-02 | Transactional messages are always sent; marketing messages (launch alerts, offers) only with opt-in, and users can change channel preferences. | Must | NFR-PRIV |
| FR-NOT-03 | Sending happens in the background worker with retries; failures never block the user's action. | Must | NFR-REL |
| FR-NOT-04 | Moved to paid-later/paid-services-plan.md (SMS and WhatsApp go-live: DLT registration and template approval). | — | D-24 |
| FR-NOT-05 | In the prototype, SMS and WhatsApp go to a **test inbox** that shows each message (including OTPs) by phone number. It is protected by a shared tester password, clearly marked TEST, and switched off in production. | Must | D-21 |

### Event catalogue

| **Event** | **Email** | **SMS** | **WhatsApp** | **In-app** |
|:---|:--:|:--:|:--:|:--:|
| OTP for sign-in | – | Yes | – | – |
| Order confirmed / shipped / out for delivery / delivered | Yes | Yes | Yes | Yes |
| Order cancelled, refund processed | Yes | Yes | Yes | Yes |
| Return / issue status changed | Yes | – | Yes | Yes |
| Electrons available / expiring soon | Yes | – | – | Yes |
| Launch deal starting (opted-in members) | Yes | – | Yes | Yes |
| Membership pre-debit notice, renewed, failed, lapsed | Yes | Yes | Yes | Yes |
| Role application approved / rejected | Yes | Yes | – | Yes |
| Seller: new order, return requested, payout sent | Yes | – | Yes | Yes |
| Creator: demo approved, cash-out paid | Yes | – | Yes | Yes |
| Admin: health check failed | Yes | Yes | Yes | Yes |

## 6.18 Admin console (ADM)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-ADM-01 | Approval queues for sellers, creators and promoters, with documents, checks and decision history. | Must | BR-ADM-01 |
| FR-ADM-02 | Launch management with the deal-unit calculator (FR-LAU-01, 02) and live launch dashboard (units held, sold, remaining, queue length). | Must | D-11 |
| FR-ADM-03 | Configuration screens for: commission per category, Electrons rates and thresholds, membership fee, COD limit, creator pool sizes and weights, launch defaults, rate limits. Every change is versioned and audit-logged. | Must | D-07, BR-REW |
| FR-ADM-04 | User management: search, view, suspend, reactivate; view orders, issues and ledger of any user. | Must | BR-ADM |
| FR-ADM-05 | Issue and return handling with assignment, internal notes and response-time tracking. | Must | BR-ORD |
| FR-ADM-06 | Payout batches (sellers, creators, promoters): review, approve and release; view statements. | Must | D-08, D-16 |
| FR-ADM-07 | Reports: sales, commission, launch P&L, Electrons liability (pending, available, expiring), memberships, creator and promoter rewards, exportable to CSV. | Must | BR-ADM |
| FR-ADM-08 | The legal documents (terms for buyers, sellers, creators and promoters, privacy policy) are versioned; users must re-accept when a new version is published. | Must | BR-ADM-02 |
| FR-ADM-09 | An immutable audit log records every admin action, role switch, configuration change, approval and ledger adjustment. | Must | D-02, NFR-SEC |

## 6.19 Health monitoring (HLT)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| FR-HLT-01 | Synthetic checks run against the **live prototype every 5 minutes**: home page, search, product page, phone-OTP sign-up and sign-in, Google sign-in configuration, add to cart, checkout with a simulated payment, order cancellation, and role dashboards. | Must | BR-ADM-03 |
| FR-HLT-02 | Synthetic checks use dedicated **synthetic accounts and a hidden synthetic product**. All synthetic records are flagged and excluded from stock, sales reports, Electrons, verified-tag totals, recommendations, products of the week and payouts. | Must | BR-ADM-04 |
| FR-HLT-03 | The admin-only health dashboard shows: overall status, each check's result history, uptime, request rate, latency (p50/p95/p99), error rate, payment success rate, database and Redis health, queue depth, and active users. | Must | BR-ADM-03 |
| FR-HLT-04 | A failed check (2 consecutive failures) alerts all admins by email, SMS and WhatsApp, and records an incident. | Must | BR-QUA-07 |
| FR-HLT-05 | Only admins can see the health dashboard. | Must | BR-ADM-03 |

# 7. Business rules and calculations

These calculations must be implemented exactly, covered by unit tests using the worked examples below, and use integer arithmetic in paise.

## 7.1 Launch deal units

Inputs: **N** = units Siliconics bought, **C** = cost per unit, **P** = normal selling price, **D** = deal price = P × (1 − 0.80), **m** = minimum profit on cost (0.04).

Revenue if k units are sold at the deal price and the rest at the normal price: **R(k) = k × D + (N − k) × P**. The rule requires R(k) ≥ (1 + m) × N × C. Solving for the largest whole k:

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr>
<td><p>k = floor( (N × P − (1 + m) × N × C) / (P − D) )</p>
<p>k = min(k, N) // cannot exceed units bought</p>
<p>if k &lt; 0: k = 0 // launch not viable at this price; block (FR-LAU-02)</p></td>
</tr>
</tbody>
</table>

### Worked example (from the client)

| **Item** | **Value** |
|:---|:---|
| Units bought (N) | 20 phones |
| Normal price (P) | ₹20,000 |
| Seller discount / cost per unit (C) | 30% / ₹14,000 |
| Total cost | 20 × ₹14,000 = ₹2,80,000 |
| Minimum revenue for 4% profit | 1.04 × ₹2,80,000 = ₹2,91,200 |
| Deal price (D) | ₹20,000 × 20% = ₹4,000 |
| k | floor((4,00,000 − 2,91,200) / 16,000) = floor(6.8) = **6** |
| Plan | **6 units at ₹4,000** and **14 units at ₹20,000** |
| Revenue / profit | ₹3,04,000 / ₹24,000 (**8.57%** of cost) |

*Check: 7 deal units would give revenue ₹2,88,000 and profit ₹8,000 (2.86%), below the 4% minimum, so 6 is the correct maximum. Whether amounts are taken including or excluding GST is open (Q-06).*

## 7.2 Electrons earned on purchases

| **Buyer status at order time** | **Minimum eligible amount** | **Rate** | **Rounding** |
|:---|:---|:---|:---|
| Standard buyer | ₹2,500 | 0.5% | Rounded **up** to a whole Electron |
| Electra Member | ₹800 | 2% | Rounded **up** to a whole Electron (A-14) |

**Eligible amount** (A-15) = the order's item value after discounts, minus the part paid with Electrons; excluding shipping charges and membership fees. Electrons are earned per order, allocated to items in proportion to their value so that returns reverse exactly the right amount.

| **Case** | **Eligible amount** | **Electrons** |
|:---|:---|:---|
| Standard buyer, ₹2,000 | ₹2,000 | 0 (below ₹2,500) |
| Standard buyer, ₹2,500 | ₹2,500 | ceil(12.5) = 13 |
| Member, ₹799 | ₹799 | 0 (below ₹800) |
| Member, ₹899 | ₹899 | ceil(17.98) = 18 |
| Member, ₹1,20,000 laptop, pays ₹2,000 with Electrons | ₹1,18,000 | 2,360 |
| Member, launch deal phone at ₹4,000 | ₹4,000 | 80 (A-16) |

## 7.3 Cash on delivery eligibility

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr>
<td><p>// 800000 paise = ₹8,000 (A-05); launch-deal orders excluded (A-06)</p>
<p>cod_allowed = buyer.is_electra_member</p>
<p>AND order.item_value_after_discounts &lt; 800000</p>
<p>AND NOT order.contains_launch_deal_units</p>
<p>AND shipping.pincode_supports_cod(address.pincode)</p></td>
</tr>
</tbody>
</table>

## 7.4 Creator reward pool

Each product has a creator reward pool of Electrons per settlement period (monthly by default). The pool size and funding are admin configuration (Q-02). A creator's share depends on how many **verified** buyers agreed with their review in that period and on their review's rank (when it was published relative to other creators).

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr>
<td><p>// weights are configurable; shares use largest-remainder rounding</p>
<p>weight(rank) = 1.00 (1st), 0.75 (2nd), 0.50 (3rd), 0.25 (4th+)</p>
<p>score_i = verified_agrees_i_in_period × weight(rank_i)</p>
<p>share_i = pool × score_i / Σ score_j</p></td>
</tr>
</tbody>
</table>

| **Creator** | **Rank** | **Verified agrees** | **Weight** | **Score** | **Electrons from 1,000 pool** |
|:---|:--:|:--:|:--:|:--:|:--:|
| A | 1st | 120 | 1.00 | 120 | 414 |
| B | 2nd | 200 | 0.75 | 150 | 517 |
| C | 3rd | 40 | 0.50 | 20 | 69 |
| Total |  |  |  | 290 | 1,000 |

*Electrons from the pool are Pending until the period closes and then Available (subject to the 12-month expiry). Disagree votes are shown publicly but do not reduce the score in v1. If no creator has a score in a period, the pool is not spent.*

## 7.5 Payouts

| **Payout** | **When** | **Amount** |
|:---|:---|:---|
| Seller | Weekly (Monday) for lines whose return window closed | Line value − commission % (by category) − refunds/adjustments |
| Creator cash-out | Weekly (Monday) for requests up to Sunday | Requested Electrons × ₹1 − TDS where applicable; minimum ₹250 |
| Promoter reward | Weekly (Monday), if paid in money (Q-03) | Per-product rule set by the seller |

# 8. Non-functional requirements

|  |
|----|
| These are the targets for this free build (D-20). The client's original production targets (1,000 requests per second at launches, 99.9% uptime, multi-zone redundancy, managed firewall, KMS, point-in-time recovery, penetration test) apply at the paid launch and are kept in paid-later/production-hosting-plan.md. Correctness requirements (money, stock, Electrons, security checks, accessibility) are the same in both. |

## 8.1 Performance (PERF)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-PERF-01 | 95% of all requests complete in **under 3 seconds** end to end (client requirement). | Must | NFR doc |
| NFR-PERF-02 | Engineering targets (stricter, to leave headroom): API reads p95 \< 300 ms, API writes p95 \< 800 ms, checkout and payment initiation p95 \< 1.5 s, search p95 \< 500 ms. | Must | BR-QUA-02 |
| NFR-PERF-03 | Mid-range Android phone on 4G: LCP \< 2.5 s, INP \< 200 ms, CLS \< 0.1 (Core Web Vitals "good"). | Must | BR-QUA-01, 02 |
| NFR-PERF-04 | Images are served in modern formats (AVIF/WebP) at responsive sizes, cached by Cloudflare once a domain exists; JavaScript per page under 200 KB compressed for buyer pages. | Should | BR-QUA-02 |

## 8.2 Capacity and scalability (CAP)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-CAP-01 | Handle normal traffic of **5–10 requests per second** on the free VM. | Must | NFR doc |
| NFR-CAP-02 | During launches, handle the measured capacity of the free VM (aim for at least **100 requests per second**) with NFR-PERF-01 met. **Zero oversold units is proven with 5,000 concurrent buyers** in automated tests. | Must | NFR doc, BR-LAU-07 |
| NFR-CAP-03 | Two copies of the web app and API run behind Caddy so load is shared and deploys restart one copy at a time; the launch scheduler warms caches 15 minutes before a launch. | Must | BR-QUA-04 |
| NFR-CAP-04 | Database starts with at least **200 MB** of storage on the VM block volume; images and documents are in object storage, not the database. | Must | NFR doc |

## 8.3 Availability and reliability (REL)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-REL-01 | Availability measured by the synthetic checks; target **99% a month** on free hosting. | Must | NFR doc |
| NFR-REL-02 | No single point of failure inside the app: two copies of web and API, containers restart automatically. The single free VM is an accepted prototype limit. | Must | BR-QUA-03 |
| NFR-REL-03 | Zero-downtime deployments (rolling or blue/green) and backward-compatible database migrations. | Must | BR-QUA-03 |
| NFR-REL-04 | Backups: nightly encrypted database dump to object storage, kept 14 days; restore tested monthly. Recovery point ≤ 24 hours, recovery time ≤ 4 hours (A-17). | Must | BR-QUA-03 |
| NFR-REL-05 | Calls to external providers use timeouts, retries with backoff and circuit breakers; a provider outage degrades only the affected feature. | Must | BR-QUA-03 |
| NFR-REL-06 | Money, stock and Electrons operations are transactional and idempotent; no double charges, double refunds or lost Electrons under retries or failures. | Must | BR-LAU-06 |

## 8.4 Security (SEC)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-SEC-01 | API rate limits are always on, and Caddy sets security headers. Once a domain exists (Q-11), Cloudflare's free managed firewall rules sit in front, with custom rules for the OTP and checkout endpoints. | Must | NFR doc |
| NFR-SEC-02 | Build to **OWASP ASVS Level 2**. No OWASP Top 10 vulnerabilities, checked by automated scans and a nightly OWASP ZAP baseline. | Must | BR-ADM-05 |
| NFR-SEC-03 | TLS 1.2+ everywhere, HSTS, secure cookies, Content Security Policy, CSRF protection, strict CORS. | Must | BR-QUA-05 |
| NFR-SEC-04 | Authorisation is checked on the server for every request (role and ownership), with automated tests for each role in the permission matrix. | Must | BR-ADM-05 |
| NFR-SEC-05 | Encrypted VM disks. KYC documents, PAN, bank details and TOTP secrets are additionally encrypted by the app (AES-256-GCM envelope encryption), access-logged and visible only to admins who need them. | Must | BR-ADM-05 |
| NFR-SEC-06 | Secrets are kept in GitHub encrypted secrets and a root-only environment file on the VM; none in code or images; rotated manually. | Must | BR-QUA-05 |
| NFR-SEC-07 | Dependency, container and static-code scanning on every build; critical findings block release. | Must | BR-QUA-05 |
| NFR-SEC-08 | Personal data is masked in logs; no OTPs, tokens or payment data are ever logged. | Must | BR-ADM-05 |

## 8.5 Rate limiting and load balancing (RATE)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-RATE-01 | Caddy load-balances across the two copies of the web app and API, with health checks. | Must | NFR doc |
| NFR-RATE-02 | Rate limits are enforced in the API (per IP, user and device) using Redis counters, and by Cloudflare per IP once a domain exists. Exceeding a limit returns HTTP 429 with a Retry-After header and a friendly message; it never crashes servers. | Must | NFR doc |
| NFR-RATE-03 | Under overload the system sheds load gracefully: waiting room for launches, lower-priority work (recommendations, reports) paused first, essential flows (checkout, payment webhooks) protected. | Must | NFR doc, BR-QUA-04 |

| **Endpoint group** | **Default limit (configurable)** |
|:---|:---|
| Send OTP | 3 per phone per 15 minutes; 10 per IP per hour |
| Verify OTP | 5 attempts per OTP; 20 per IP per hour |
| Sign-in / token refresh | 20 per IP per minute |
| General API (signed in) | 120 per user per minute |
| General API (guest) | 60 per device per minute |
| Launch deal reserve / buy | 5 per user per minute |
| Review, vote, issue creation | 20 per user per hour |
| Payment webhooks | Not rate-limited; signature verified |

## 8.6 Privacy (PRIV)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-PRIV-01 | Comply with India's Digital Personal Data Protection Act 2023: clear notice and consent, purpose limitation, data-principal rights (access, correction, erasure, grievance), and breach notification. | Must | BR-ADM-05 |
| NFR-PRIV-02 | Personal data is stored in an Indian region (VM and storage); it is masked before logs, traces or error reports leave the VM. | Must | BR-ADM-05 |
| NFR-PRIV-03 | Collect only data needed for a feature; retention periods are defined per data type and enforced by scheduled jobs. | Must | BR-ADM-05 |

## 8.7 Accessibility and usability (ACC)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-ACC-01 | Meet **WCAG 2.2 Level AA**. | Must | NFR doc |
| NFR-ACC-02 | **Colour-blind friendly**: no information is shown by colour alone (statuses also use icons and text), text contrast at least 4.5:1, and screens are checked with protanopia, deuteranopia and tritanopia simulation. | Must | NFR doc, BR-QUA-06 |
| NFR-ACC-03 | Fully usable by keyboard and screen readers; all images have alt text. | Must | BR-QUA-06 |
| NFR-ACC-04 | Responsive layout from 360 px phones to large desktops; works on the latest two versions of Chrome, Safari, Firefox, Edge and Samsung Internet. | Must | D-04 |
| NFR-ACC-05 | Premium, smooth feel: skeleton loading states, no layout jumps, motion respects "reduced motion" settings. | Must | BR-QUA-01 |
| NFR-ACC-06 | All user-facing text is in translation files so new languages can be added without code changes. | Should | A-01 |

## 8.8 Observability and maintainability (OBS)

| **ID** | **Requirement** | **Priority** | **Traces to** |
|:---|:---|:--:|:---|
| NFR-OBS-01 | Structured logs, metrics and distributed traces for every request across web, API and worker (OpenTelemetry), kept for the free-tier retention (about 14 days). | Must | BR-QUA-07 |
| NFR-OBS-02 | Alerts on availability, error rate, latency, queue backlog, payment failure rate and synthetic check failures. | Must | BR-QUA-07 |
| NFR-OBS-03 | Automated test coverage of at least 80% for the launch, Electrons, checkout, payment and payout modules; every pull request is reviewed and passes CI. | Must | NFR-REL |
| NFR-OBS-04 | API documented with OpenAPI 3.1; architecture decisions recorded as ADRs in the repository. | Must | — |

# 9. Data model overview

Main entities and their key fields. Detailed schemas are maintained in the codebase as migrations.

| **Entity** | **Key fields / notes** |
|:---|:---|
| Account | id, role, phone (verified), google_sub, email, name, status, created_at. Unique (phone, role) and (google_sub, role). Admin count ≤ 3 enforced by constraint/trigger. |
| Session | account_id, refresh token family hash, device, IP, expiry, revoked_at |
| Address | account_id, name, phone, lines, city, state, PIN code, is_default |
| Membership | account_id, status, started_at, expires_at, auto_renew, mandate_id |
| Mandate | account_id, provider ref, method (UPI/card), max amount, status |
| SellerProfile | account_id, business type, legal name, PAN (encrypted), GSTIN, bank (encrypted), verification status, verified_tag, rolling_12m_sales |
| CreatorProfile / CreatorSocial | account_id, niche, terms version; platform, URL, followers, evidence, last_active |
| PromoterProfile / Investment | account_id, type; startup seller_id, proof document, admin_verified, seller_confirmed |
| KycRecord / Document | owner, type, storage key (encrypted object), check result, reviewed_by |
| Category | parent_id, name, spec schema, commission_bps |
| Product / Variant | seller_id, category_id, name, model, specs (JSONB), MRP, price, flags (local, launch_exclusive), origin country, warranty, status |
| InventoryLot | variant_id, owner (seller or Siliconics), quantity, unit_cost (for Siliconics launch stock) |
| Launch | product_id, seller_id, units_bought, unit_cost, normal_price, deal_price, min_profit_bps, deal_units, deal_remaining (CHECK ≥ 0), per_member_limit, starts_at, status |
| LaunchClaim | launch_id, account_id, quantity, order_id, status (held/paid/released), held_until |
| Cart / CartItem | owner (account or device), variant, quantity |
| Order / SubOrder / OrderItem | buyer, totals (paise), Electrons used, payment method, status; sub-order per seller/owner; item price, tax, Electrons allocation |
| Payment / Refund | order_id, provider ref, method, amount, status, raw webhook ids |
| Shipment / TrackingEvent | sub_order_id, provider, AWB, status, ETA, COD amount; events with time |
| ReturnRequest / Issue / IssueMessage | item, type, reason, photos, status, assignee, timestamps |
| Review / ReviewPhoto / HelpfulVote | order_item_id, rating, text, status |
| CreatorReview / CreatorVote | creator, product, rating, text, media links, published_at, rank; voter, value (+1/−1), verified flag |
| RewardPool / PoolSettlement | product, period, size, weights; per-creator scores and shares |
| ElectronLot / LedgerEntry | account, type, amount, status (pending/available/spent/expired/reversed), available_at, expires_at, source ref |
| Payout / PayoutLine | beneficiary (seller/creator/promoter), period, gross, deductions, TDS, net, provider ref, status |
| Notification / Preference | account, channel, template, status; per-channel opt-ins |
| Config / ConfigVersion | key, value, version, changed_by |
| AuditLog | actor, acting_as_role, action, target, before/after, IP, time (append-only) |
| SyntheticRun | check name, result, latency, error, time (synthetic records also carry is_synthetic = true) |

# 10. Integrations and simulated providers

## 10.1 Provider adapters

Every external service sits behind an interface in the API. This build ships realistic simulators so the whole product can be built, tested and demonstrated end to end without contracts or real money.

| **Interface**    | **Implementation in this build (free)**             |
|:-----------------|:----------------------------------------------------|
| PaymentProvider  | Simulated gateway (sim-pay)                         |
| ShippingProvider | Simulated aggregator (sim-ship)                     |
| PayoutProvider   | Simulated bank payouts (sim-payout)                 |
| KycProvider      | Simulated PAN check and penny-drop (sim-kyc)        |
| SmsProvider      | Simulated; test inbox (D-21)                        |
| WhatsAppProvider | Simulated; test inbox (D-21)                        |
| EmailProvider    | Brevo free tier (log adapter locally)               |
| ObjectStorage    | Cloudflare R2 free tier or MinIO on the VM (S3 API) |
| Google sign-in   | Real (OpenID Connect), free                         |

*Settings, limits and test inputs: docs/free-services.md. Paid replacements are planned in paid-later/ and are not part of this build.*

## 10.2 Simulated payment gateway

- Runs as a separate service with its own hosted checkout page (UPI, credit card, net banking), so the browser flow matches a real gateway: create order → redirect/overlay → result → signed webhook.

- Deterministic test inputs: UPI IDs success@sim, failure@sim, pending@sim; test card numbers for success, decline and timeout; a bank list for net banking with configurable outcomes.

- Configurable delays and random failure rate; webhooks signed with HMAC-SHA256 and retried with backoff, including duplicate deliveries to test idempotency.

- Supports refunds (full and partial), recurring mandates for membership auto-renewal, and a daily settlement report for reconciliation.

- Clearly labelled "TEST MODE – no real money" on every screen it renders.

## 10.3 Simulated shipping aggregator

- PIN-code serviceability and COD availability from a seeded table of Indian PIN codes; delivery estimate by zone (same city, same state, metro, rest of India).

- Create shipment → returns tracking (AWB) number and a printable label PDF; schedule pickup.

- A scheduler advances shipments through realistic statuses (picked up, in transit with hub scans, out for delivery, delivered) with configurable timings, and sends signed webhooks for each event.

- Configurable exceptions: delivery attempt failed, address issue, RTO, damaged in transit; COD collection and remittance reports.

- Supports return pickups and demo-unit shipments to creators.

## 10.4 Simulated payouts and KYC

- PAN format and name-match checks with test PANs for pass and fail; penny-drop bank verification with test account numbers for valid, invalid and name-mismatch.

- Payout batches return per-line success or failure with reasons, and a bank reference number.

# 11. API and engineering standards

| **Topic** | **Standard** |
|:---|:---|
| Style | JSON over HTTPS, REST, versioned under /api/v1; documented with OpenAPI 3.1 and generated TypeScript client for the web app. |
| Errors | RFC 9457 problem details with a stable error code, user-safe message and request ID. |
| Idempotency | Idempotency-Key header required on order placement, payment initiation, refunds, cash-out and payouts. |
| Pagination | Cursor-based, default 20, maximum 100 items. |
| Money and points | Integers only: paise for money, whole Electrons. Never floating point. |
| Time | ISO 8601 in UTC in the API; IST in the UI. |
| Concurrency | Optimistic locking (version column) for edits; row locks or atomic conditional updates for stock and ledger. |
| Webhooks | HMAC-SHA256 signature + timestamp, idempotent processing, stored raw for audit. |
| Background jobs | Redis-backed queue with retries, dead-letter queue and admin visibility. |
| Code quality | Linting and formatting enforced in CI (golangci-lint, ESLint, Prettier); conventional commits; pull-request review required. |
| Feature flags | Configuration-driven flags to release features gradually and switch providers. |

# 12. Environments, deployment and operations

## 12.1 Prototype hosting (free tier)

|  |
|----|
| Free plans change their limits often; each one is checked again at sign-up. Nothing in this table needs a paid plan. |

| **Component** | **Free service** | **Notes** |
|:---|:---|:---|
| Web app, API, worker, simulators, PostgreSQL 16, Redis 7, HTTPS proxy (Caddy) | **One Oracle Cloud Always Free ARM VM** (up to 4 cores, 24 GB RAM), Mumbai or Hyderabad region, Docker Compose. Web and API share one HTTPS address, so sign-in cookies and live updates work as in production. | Always on, so no slow first request. Oracle asks for a card to verify identity but does not charge it (Q-09). Idle free VMs can be reclaimed; the 5-minute health checks keep it active. |
| Fallback if no card is used | Vercel Hobby (web) + Render free web service (API, worker and simulators in one process) + Neon free PostgreSQL + Upstash free Redis | Sleeps after about 15 minutes idle (slow first request); scheduled jobs are triggered by GitHub Actions; Redis command quotas limit job polling. Works, but is less smooth. |
| Object storage | Cloudflare R2 free tier (10 GB) or MinIO on the VM | Both use the S3 API, so the code does not change. |
| Email | Brevo free tier (about 300 emails a day) | Real delivery to testers. |
| DNS, CDN, firewall | Free subdomains first; Cloudflare free plan once a domain is bought (Q-11) | Rate limiting in the API is always on. |
| Monitoring | Grafana Cloud free, Sentry free, UptimeRobot free + built-in health monitor | Personal data masked before sending. |
| CI/CD and images | GitHub Actions + GitHub Container Registry | Free for public repos; about 2,000 CI minutes a month for private repos (Q-10). |
| Backups | Nightly database dump to object storage, kept 14 days | Restore tested monthly. |

## 12.2 Environments

| **Environment** | **Purpose** | **Data and providers** |
|:---|:---|:---|
| Local | Developer machines (Docker Compose) | Seed data; all providers simulated, including email |
| CI | Throw-away stack per pull request inside GitHub Actions | Seed data; all providers simulated |
| Preview (optional) | Vercel Hobby preview of the web app for each pull request (non-commercial use) | Uses the prototype API; for reviewing UI changes only |
| Prototype | Shared online environment on free hosting (12.1) for demos and testing | Test data; payment, shipping, payouts, KYC, SMS and WhatsApp simulated; real email and Google sign-in |

## 12.3 Continuous integration and delivery

- Every pull request runs **parallel jobs**: linting, Go unit tests, web unit tests, integration tests against PostgreSQL and Redis containers, end-to-end tests split across runners, security scans, and a check that generated code is up to date. All must pass before merging (D-23).

- Merging to main builds the images, deploys them to the prototype VM, runs database migrations, then smoke and synthetic checks, and rolls back automatically if they fail.

- A nightly run adds the full browser matrix and the load and concurrency tests. Load tests run against the local Docker Compose stack in CI, never against free hosted services.

- Working rules for parallel fixes (short-lived branches, timestamped migrations, feature flags) are in docs/dev-workflow.md.

- Database migrations run automatically, are backward-compatible and reversible.

- Runbooks exist for launches (pre-scaling, waiting room, monitoring), incidents, restores and provider outages.

- Before each scheduled launch: load-test rehearsal on Staging, capacity pre-scale, admin on call.

# 13. Testing and acceptance

| **Test type** | **What must be covered** | **Exit criteria** |
|:---|:---|:---|
| Unit | Business rules in section 7, using every worked example; ledger, COD, permission checks | All pass; ≥ 80% coverage in core modules |
| Integration | API with PostgreSQL, Redis and simulated providers; webhooks, retries, idempotency | All pass |
| End-to-end (Playwright) | Main journeys for every role, including launch deal, return, cash-out, membership auto-renew | All pass on Chrome, Safari, Firefox; phone and desktop sizes |
| Load (k6) | Launch scenario against local Docker Compose in CI: thousands of members competing for deal units, ramped to the measured VM capacity | NFR-PERF-01 met; **zero oversold units**; no per-member limit breached |
| Security | Automated scans and nightly OWASP ZAP baseline (free tools) | No critical or high findings open |
| Accessibility | axe-core in CI; manual screen-reader and colour-blindness checks | WCAG 2.2 AA; no colour-only information |
| Health monitor | Synthetic checks leave no trace in stock, reports, Electrons or payouts | Verified by report comparison |
| User acceptance | Client checks each BRD requirement using the traceability table (section 16) | Client sign-off |

# 14. Legal and regulatory compliance

|  |
|----|
| These legal obligations apply once real money moves (the paid launch). They must be confirmed by the client's legal counsel and chartered accountant before then; the system is built to support them. |

| **Area** | **What the system must support** |
|:---|:---|
| Consumer Protection (E-Commerce) Rules, 2020 | Seller name, address and contact on listings; country of origin; total price breakdown; return/refund policy display; grievance officer details; complaint acknowledgement within 48 hours. |
| GST | GSTIN capture for sellers; GST-compliant invoices; commission invoices to sellers; e-commerce operator tax collected at source (TCS) records and returns data. |
| Income tax | TDS on creator cash-outs and seller payouts where applicable; payout statements. |
| DPDP Act 2023 / IT Act 2000 | Consent, privacy notice, data-principal rights, breach handling, reasonable security practices. |
| RBI e-mandate rules | Pre-debit notification at least 24 hours before each auto-renewal charge; easy cancellation of the mandate. |
| TRAI (DLT) | Registered sender IDs and templates for SMS; opt-out handling for promotional messages. |
| Legal Metrology | MRP and required product declarations shown on listings. |

# 15. Assumptions and open questions

## 15.1 Assumptions (the team will proceed on these unless the client corrects them)

| **ID** | **Assumption** |
|:---|:---|
| A-01 | English only at launch, with all text kept in translation files so Hindi and others can be added later. |
| A-02 | Admins switched into a role can test and support, but cannot move real money or approve on a user's behalf; their purchases are synthetic. |
| A-03 | Only Indian mobile numbers (+91) can sign up. |
| A-04 | Accounts created with Google must verify a mobile number before ordering or applying for a role. |
| A-05 | The ₹8,000 COD limit applies to the order's item value after discounts, before Electrons and excluding shipping. |
| A-06 | Launch-deal orders must be prepaid (no COD), to prevent fake orders blocking deal units. |
| A-07 | Issues get a first response within 24 hours. |
| A-08 | Cancelling auto-renewal keeps benefits until expiry; the current membership period is not refunded. |
| A-09 | After the deal units sell out, admins choose whether the normal-price launch stock opens immediately or at a scheduled time. |
| A-10 | Electrons cannot be transferred between accounts. |
| A-11 | Creators who receive a demo unit should post a review within 30 days. |
| A-12 | Promoter verification needs admin document review and confirmation by the startup's seller account. |
| A-13 | The verified tag uses a rolling 12-month sales total and is removed if the total falls below ₹4,00,000. |
| A-14 | Member Electrons are rounded up, like standard-buyer Electrons. |
| A-15 | Electrons are earned on item value after discounts minus Electrons used; shipping and membership fees earn nothing. |
| A-16 | Launch-deal purchases earn Electrons on the amount paid. |
| A-17 | Recovery targets for the free build: data loss ≤ 24 hours, service restored ≤ 4 hours. |
| A-18 | The prototype uses the Oracle Cloud Always Free VM (a card for identity verification is acceptable); otherwise the fallback in 12.1 is used. |
| A-19 | Free subdomains are used until a domain is bought. |
| A-20 | CI is sized to fit about 2,000 free minutes a month (private repo), using path filters, caching and cancelling outdated runs. |
| A-21 | Testers get the test inbox password and read OTPs there; real phone OTPs are not sent in the prototype. |

## 15.2 Open questions for the client

| **ID** | **Question** | **Needed by** |
|:---|:---|:---|
| Q-01 | What commission % applies to each product category? | Before seller onboarding |
| Q-02 | Who funds the creator reward pool (Siliconics or the seller), and how large is it per product per month? | Before creator launch |
| Q-03 | Can promoters also cash out Electrons to their bank, on the same terms as creators? | Before promoter launch |
| Q-04 | Should debit cards and wallets be accepted in addition to UPI, credit cards and net banking? | Before payment build |
| Q-05 | TDS rates and thresholds for creator cash-outs and seller payouts (to be confirmed with a CA). | Before payouts go live |
| Q-06 | Is the launch profit calculation done on prices including GST (as in the client's example) or excluding GST? | Before launch module build |
| Q-07 | Any further seller dashboard or report needs beyond FR-SEL-08? | Before seller portal design |
| Q-08 | Who receives returned launch-stock units: Siliconics (resell) or the seller? | Before returns build |
| Q-09 | Is adding a card for identity verification on Oracle Cloud's free tier acceptable (no charge)? | Before the prototype is deployed |
| Q-10 | Is the GitHub repository public (unlimited free CI minutes) or private (about 2,000 a month)? | Before CI is set up |
| Q-11 | Will a domain be bought later (needed for Cloudflare's free firewall and CDN)? | Before public demos |

# 16. Traceability to the BRD

| **BRD area** | **BRD requirements** | **Covered by** |
|:---|:---|:---|
| Product range | BR-CAT-01 – 04 | FR-CAT-01 – 06 |
| Home, browsing, accounts | BR-ACC-01 – 10 | FR-AUTH-01 – 09, FR-ROLE-01 – 09, FR-DIS-01 |
| Product page | BR-PDP-01 – 05 | FR-PDP-01 – 08 |
| Electra Membership | BR-MEM-01 – 07 | FR-MEM-01 – 07, FR-CHK-06 |
| Member launch deals | BR-LAU-01 – 11 | FR-LAU-01 – 12, section 7.1, NFR-CAP-02 |
| Electrons | BR-REW-01 – 09 | FR-REW-01 – 09, FR-CO-01 – 05, section 7.2 |
| Checkout and payments | BR-PAY-01 – 05 | FR-CHK-01 – 10, FR-PAY-01 – 08, section 7.3 |
| Orders, issues | BR-ORD-01 – 05 | FR-ORD-01 – 06, FR-ISS-01 – 06 |
| Reviews and feedback | BR-REV-01 – 03 | FR-REV-01 – 05 |
| Creators | BR-CRE-01 – 09 | FR-CRE-01 – 07, FR-CO-01 – 05, section 7.4 |
| Promoters | BR-PRO-01 – 05 | FR-PRO-01 – 05 |
| Sellers | BR-SEL-01 – 07 | FR-SEL-01 – 08, section 7.5 |
| Discovery | BR-DIS-01 – 03 | FR-DIS-01 – 04 |
| Notifications | BR-NOT-01 – 02 | FR-NOT-01 – 04 |
| Administration | BR-ADM-01 – 05 | FR-ADM-01 – 09, FR-HLT-01 – 05, NFR-SEC, NFR-PRIV |
| Service quality | BR-QUA-01 – 07 | Section 8 (all NFRs) |

# 17. Change history

| **Version** | **Date** | **Changes** | **Author** |
|:---|:---|:---|:---|
| 1.0 (Draft) | 23 Nov 2026 | First version from the three source documents, the BRD v1.0 and the client decisions D-01 – D-19. | Project team |
| 1.1 (Draft) | 23 Nov 2026 | Aligned with BRD v1.1: traceability table updated for the new BRD requirement IDs. | Project team |
| 1.3 (Draft) | 24 Nov 2026 | Paid and production material moved to paid-later/ (D-24): production figure, production targets, paid provider candidates and FR-NOT-04 removed; NFRs restated for the free build. | Project team |
| 1.2 (Draft) | 24 Nov 2026 | Prototype and production architecture figures (2.1). Free-tier prototype: decisions D-20 to D-23, prototype targets (8.0), free providers (10.1), prototype hosting, environments and CI/CD (12), FR-NOT-05 test inbox, A-18 to A-21, Q-09 to Q-11. | Project team |
