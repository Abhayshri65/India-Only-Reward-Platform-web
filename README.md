# EarnVideoIndia - Step-4 (Production Ready Foundation)

Step-4 upgrades the platform with:
- Razorpay payment order + verification + webhook
- Callback hardening structure for OfferToro/CPX
- Anti-fraud controls (IP/device tracking, velocity review, rate limiting)
- Withdraw security improvements
- Security middleware (`helmet`, `compression`), stricter CORS
- Logging + analytics foundations
- Deployment-ready env templates
- Legal pages (Privacy, Terms, Disclaimer)

## Core Backend APIs

### Payments
- `POST /api/payment/create-order` (auth) -> create Razorpay order for selected plan
- `POST /api/payment/verify` (auth) -> verify Razorpay checkout signature, activate plan
- `POST /api/payment/webhook` -> verify webhook signature, persist payment + activate plan

### Earning
- `GET /api/earn/providers` (auth)
- `GET /api/earn/offerwall/url` (auth)
- `POST /api/earn/watch` (auth, rate-limited)
- `POST /api/earn/mock` (auth, rate-limited, sandbox)
- `POST /api/callback/offertoro`
- `POST /api/callback/cpx`

### Transactions / Withdraw
- `GET /api/transactions/me?pageSize=10&cursor=...` (auth)
- `GET /api/transactions/summary/me` (auth)
- `GET /api/transactions/export/me` (auth, CSV export up to 2000 rows)
- `POST /api/withdraw/request` (auth)
- `GET /api/withdraw/me` (auth)
- `GET /api/admin/withdraws?limit=50` (admin)
- `POST /api/admin/withdraws/:id/approve` (admin)
- `POST /api/admin/withdraws/:id/reject` (admin)
- `POST /api/admin/withdraws/:id/mark-paid` (admin)

- `GET /api/admin/transactions` (admin)
- `GET /api/admin/transactions/summary` (admin)

## New Collections

- `payments/{paymentId}`
- `transactions/{txId}`
- `withdrawRequests/{requestId}`
- `providerLogs/{logId}`
- `payoutLogs/{payoutId}`
- `analytics/{eventId}`

Transaction document fields:
- `txId`, `uid`, `type`, `provider`, `providerTxId`
- `pointsDelta`, `pointsBalanceAfter`, `amountInr`
- `status`, `note`, `meta`, `createdAt`, `updatedAt`

Legacy support:
- Older records from `transactions/{uid}/items/{txId}` are migrated on-demand the first time a user opens `/api/transactions/me`.

## Environment Setup

Use:
- `backend/.env.development.example` for local
- `backend/.env.production.example` for production

Required vars (summary):
- `GOOGLE_APPLICATION_CREDENTIALS`
- `FRONTEND_ORIGIN`
- `SANDBOX_MODE`
- `OFFERTORO_SECRET`, `CPX_SECRET`
- `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`

## Local Run

Backend:

```bash
cd backend
npm install
npm run dev
```

Frontend:
- Serve `frontend/` using Live Server
- Example: `http://127.0.0.1:5500/frontend/index.html`

## Local Test Workflow (No real ad provider required)

1. Register/login.
2. Open `earn.html`.
3. Use **Simulate Reward** -> points should increase.
4. Open `withdraw.html`.
5. Submit withdraw request.
6. Open `admin.html` -> Withdraws tab -> approve/reject/mark paid.

## Razorpay Integration Notes

1. Add real Razorpay keys in backend env.
2. `plans.html` upgrade button calls `/api/payment/create-order`.
3. Razorpay checkout success calls `/api/payment/verify`.
4. Configure webhook URL:
   - `https://<your-backend-domain>/api/payment/webhook`
5. Set webhook secret to match `RAZORPAY_WEBHOOK_SECRET`.

## Provider Callback Hardening

- Sandbox mode:
  - Allows unsigned callbacks, localhost-only.
- Production mode:
  - Signature required (`OFFERTORO_SECRET` / `CPX_SECRET`).
  - Invalid signatures rejected.
  - Payloads logged in `providerLogs`.

## Fraud Controls

- Recent IP and device hash tracking in user profile.
- Shared-IP detection flag.
- Earn velocity detection:
  - repeated very-fast credits -> user status set to `under_review`.
- Idempotent credit via deterministic transaction doc ID.
- In-memory rate limiter on earn endpoints.

## Withdraw Security

- Minimum withdraw enforced.
- Daily payout cap enforced.
- Single pending request per user.
- Payout action audit trail in `payoutLogs`.
- KYC placeholder field included (`kycStatus`).

## Performance & Scaling

- Plans cached in-memory (5 minutes) to reduce Firestore reads.
- Transaction APIs paginated.
- Admin stats use Firestore aggregation counts.
- Frontend transactions lazy-loaded with cursor.

## Deployment Options

### Option A: Firebase Hosting + Render backend

1. Deploy frontend (static) to Firebase Hosting.
2. Deploy backend to Render.
3. Set `FRONTEND_ORIGIN` to hosting domain.
4. Update callback/webhook URLs in provider/payment dashboards.

### Option B: Vercel frontend + Railway backend

1. Deploy frontend to Vercel.
2. Deploy backend to Railway.
3. Set env vars on Railway.
4. Allow Vercel domain in `FRONTEND_ORIGIN`.

## Legal Pages

- `frontend/privacy.html`
- `frontend/terms.html`
- `frontend/disclaimer.html`

Includes:
- reward model disclaimer
- no guaranteed earnings
- fraud/termination policy

## Firestore Rules

Use `firestore.rules` from repository.
Rules protect client-side writes for sensitive collections/fields.
Backend Admin SDK remains source of truth.

## Firestore Index Guidance

The repository includes `firestore.indexes.json` with starter indexes for transactions.

Recommended composite indexes:
1. `transactions`: `uid` + `createdAt desc`
2. `transactions`: `uid` + `type` + `createdAt desc`
3. `transactions`: `uid` + `status` + `createdAt desc`
4. `transactions`: `uid` + `provider` + `createdAt desc`
5. Admin scans: `createdAt desc`

If any index is missing, Firestore returns an index creation URL in the error response and console logs.

## Transactions UI

New user page:
- `frontend/transactions.html`

New admin page:
- `frontend/admin-transactions.html`

Features:
- filters (type, status, provider, date range, page-level search)
- cursor pagination
- CSV export
- transaction details modal
