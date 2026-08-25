# POS Security Testbed

Two projects used together as a local POS demo/testbed:

- `posguard/Restaurant_POS_System/` — React + Express/MongoDB restaurant POS (frontend + backend)
- `posguard/fake-payment-gateway/` — local dummy payment API used for the "Online" checkout path

None of the `.env` files are committed (they never should be — they hold secrets), so **you must create them yourself after cloning**, or every request will silently 404/fail.

## Prerequisites

- Node.js (v18+)
- MongoDB running locally on the default port (`mongodb://localhost:27017`), or your own connection string

## 1. Create the env files

`posguard/Restaurant_POS_System/pos-backend/.env`:
```
PORT=8000
MONGODB_URI=mongodb://localhost:27017/pos-db
JWT_SECRET=<any random string>
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
FAKE_PAYMENT_GATEWAY_URL=http://localhost:5100
```

`posguard/Restaurant_POS_System/pos-frontend/.env`:
```
VITE_BACKEND_URL=http://localhost:8000
VITE_RAZORPAY_KEY_ID=
```

(Razorpay fields can stay blank — online payment goes through `fake-payment-gateway` instead; the Razorpay code path exists but isn't used by the UI.)

## 2. Install dependencies

```bash
cd posguard/fake-payment-gateway && npm install
cd ../Restaurant_POS_System/pos-backend && npm install
cd ../pos-frontend && npm install
```

## 3. Run all three (separate terminals)

```bash
cd posguard/fake-payment-gateway && npm run start
```
```bash
cd posguard/Restaurant_POS_System/pos-backend && npm run dev
```
```bash
cd posguard/Restaurant_POS_System/pos-frontend && npm run dev
```

Open `http://localhost:5173`.

## 4. First-time setup in the app

1. Register a new account (any email/password), then log in.
2. Go to the Dashboard (visible for Admin role) → **Add Table** to create at least one table — none exist by default.
3. From Home, tap the yellow **+** button to start an order (name + phone are required), pick a table, add items, and check out with Cash or Online (Online uses the fake gateway — any card number works, e.g. `4242424242424242`).

If you're using the bundled Claude Code launch config, `.claude/launch.json` inside `posguard/` already has all three services set up to run via the Browser preview tool.
