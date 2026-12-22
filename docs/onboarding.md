# Onboarding: your first day

## 1. Run it on your computer (about 30 minutes)

You need Docker, Go 1.27, Node 26 and git. Put the repositories side by side:

```bash
git clone https://github.com/raghavkhandelwal11/Siliconia.git siliconia && cd siliconia
git clone https://github.com/raghavkhandelwal11/Siliconia_Backend.git siliconia_backend
git clone https://github.com/raghavkhandelwal11/Siliconia-Frontend.git siliconia_frontend
```

Backend (API, worker, simulators, database) on http://localhost:8080, with demo products:

```bash
cd siliconia_backend && make up && make demo
```

Web app on http://localhost:3000:

```bash
cd siliconia_frontend && cp .env.example .env.local && npm ci && npm run dev
```

Sign in with any 10-digit mobile number. No SMS is sent: the code is in the test inbox, linked from the
sign-in page. For an admin, run `make admin PHONE=… NAME=…` in the backend and open
`/auth/sign-in?role=ADMIN`; shoppers are not shown that page.

## 2. Follow one order

Buy something as a buyer (pay with `success@sim`), pack it as the demo seller, and watch it being delivered.
The [tester guide](tester-guide.md) has the steps and test numbers. Then read the same journey in the code:

| Step | Backend | Web app |
|---|---|---|
| Quote and place the order | `internal/checkout/quote.go`, `place.go` | `components/checkout` |
| Payment result arrives | `internal/payment`, then `internal/checkout/payments.go` | `/checkout/result` |
| Seller packs, courier delivers | `internal/orders`, `internal/shipping` | `components/seller/orders` |
| Electrons are earned | `internal/electrons` | `components/membership` |
| Return and refund | `internal/returns`, `internal/payment` | `components/support` |

## 3. How the backend is laid out

- `cmd/` programs: `api`, `worker` (background jobs), `migrate`, `seed`, `demo`, `admin`, and the simulators.
- `internal/<area>` one folder per business area, with its service and its HTTP handler.
- `internal/provider` payment, shipping, message and identity services behind interfaces; `internal/platform` shared plumbing.
- `db/migrations` the schema, `db/queries/<area>.sql` the queries. Run `make generate` after changing them.

Three ideas explain most of the code:

1. **Money and stock change in one database transaction.** Messages to the outside go through the outbox table
   in the same transaction ([ADR 3](adr/0003-transactions-and-outbox.md)).
2. **Everything can arrive twice.** Webhooks, jobs and clicks are safe to repeat.
3. **Electrons are a ledger.** Balances are never edited, only entries added ([ADR 4](adr/0004-electrons-ledger.md)).

## 4. Where to look when something is wrong

- Admin → Health: the regular checks, open incidents, payment and search status.
- Logs on the server, and Sentry when `SENTRY_DSN` is set. Each error answer carries a `request_id` found in the logs.
- [Runbook](oracle-setup.md): restart, restore a backup, change a key, deploy, go back a version.

## 5. Your first change

Pick a small [open issue](https://github.com/raghavkhandelwal11/Siliconia/issues) and follow [CONTRIBUTING](../CONTRIBUTING.md).
