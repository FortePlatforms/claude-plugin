# Payments

Forte's Payments API charges your end-users through Stripe, with Forte as the orchestration layer
(it handles webhooks, tax calculation, and chargeback tracking; disputes are answered in the console). Your company becomes the merchant of record
after completing **Compliance Registration** in the console.

`createPayment` is for one-time purchases. For a plan, use `createSubscription`; for one-time items and a plan in one charge, use `createCheckout`. See `references/checkout.md`.

## Prerequisites

- The project owner has completed compliance registration (`forteplatforms.com/console/compliance`).
- **Live** projects require compliance in the `APPROVED` state, or Forte rejects payment calls with
  `PAYMENTS_REQUIRE_APPROVED_COMPLIANCE`. **Sandbox** projects bypass this gate and run against
  Stripe Test mode — no separate flag, routing is automatic. See `api-surfaces.md` for sandbox mode.

## Two operations × two surfaces

| Operation | Purpose | Side effects |
|---|---|---|
| `createPaymentPreview` | Compute subtotal, tax, total **without** charging. Call repeatedly as the user edits the cart. | None — nothing persisted. |
| `createPayment` | Create a Forte `Payment` + Stripe PaymentIntent, ready to confirm with Stripe Elements. | Persists a payment, creates the PaymentIntent + tax calculation, writes the user's audit trail. |

Each has a client-side route (signed-in user pays for themselves) and a server-side route (your
backend charges a user it authenticated some other way). See `api-surfaces.md` for the full model.

- Client-side: `forte.users.usersCreatePaymentPreview` / `forte.users.usersCreatePayment`
- Server-side: `forte.projects.projectsCreatePaymentPreview` / `forte.projects.projectsCreatePayment` (both take `userId`)
- The SDK method names carry the surface prefix (Python: `projects_create_payment`). `refundPayment` has no prefix.

## Preview (read-only, for cart pages)

```typescript
import { ForteClient } from "@forteplatforms/sdk";

const forte = new ForteClient(); // browser: relies on the session cookie

const preview = await forte.users.usersCreatePaymentPreview({
  projectId,
  createPaymentPreviewRequest: {
    currency: "usd",
    lineItems: [
      { description: "Pro plan", unitAmountCents: 2500, quantity: 1, taxCode: "txcd_10000000" },
    ],
    customerAddress: {
      line1: "354 Oyster Point Blvd", city: "South San Francisco",
      state: "CA", postalCode: "94080", country: "US",
    },
  },
});

const { subtotalCents, taxCents, amountCents } = preview;
```

- Response: `subtotalCents`, `taxCents`, `amountCents`, `currency`, and per-line `taxAmountCents`.
- Omit `customerAddress` → no tax computed, `amountCents == subtotalCents`.
- `taxCode` is a Stripe product tax category (e.g. `txcd_99999999` general goods, `txcd_10000000`
  digital goods). Tax is always **exclusive** (added on top of the unit price).
- Shipping charges: use `txcd_92010001`. Forte sums any lines with this code and reports the total
  as shipping cost so tax is computed correctly (Stripe taxes shipping separately from goods).

## Create (the "Pay" click)

Same payload, optionally with `description`. The `userId` in the URL (server-side) must match the
user being charged.

```typescript
const result = await forte.users.usersCreatePayment({
  projectId,
  createPaymentRequest: {
    currency: "usd",
    description: "May 2026 invoice",
    lineItems: [
      { description: "Pro plan", unitAmountCents: 2500, quantity: 1, taxCode: "txcd_10000000" },
    ],
    customerAddress: { line1: "...", city: "...", state: "...", postalCode: "...", country: "US" },
  },
});

const { payment, stripeClientSecret, stripePublishableKey, stripeConnectedAccountId } = result;
```

The `payment` object includes `id`, `state` (starts `DRAFT`), `amountCents`, `stripePaymentIntentId`.

## Payment methods (card vs. ACH) & off-session charges

- A payment accepts **cards only** by default. To offer ACH bank debit, pass
  `supportedPaymentMethods: ["CREDIT_CARD", "ACH_DIRECT_DEBIT"]` on `createPayment`. ACH requires
  `currency: "usd"` (else `PAYMENT_ACH_REQUIRES_USD`). Apple Pay / Google Pay ride on the card rail
  automatically — they aren't separate values. The field is ignored when `paymentMethodId` is pinned.
- **ACH settles asynchronously**: the payment sits in `PROCESSING` for several business days
  (including bank verification — instant bank-link, or a microdeposit fallback Stripe handles via an
  emailed hosted page) before `COMPLETED`/`FAILED`. Forte never cancels a `PROCESSING` payment; only
  unconfirmed `DRAFT` is swept. React to triggers, not the create response — don't grant access on
  `PROCESSING`.
- **Off-session (server-initiated) one-off charge**: pass `offSession: true` + a saved
  `paymentMethodId` to charge with no customer present (requires `paymentMethodId`, else
  `PAYMENT_OFF_SESSION_METHOD_REQUIRED`). Cards complete/decline synchronously (decline →
  `PAYMENT_DECLINED`); ACH returns `PROCESSING` and resolves via webhook. For recurring billing use
  Subscriptions (card-only), not a timer.
- **Saving a bank account**: the setup ("Add payment method") flow saves a `us_bank_account` the same
  way as a card; it lists with `type: "us_bank_account"`, `bankName`, `last4`, `accountType`. Charge
  it on-session (pinned) or off-session once verified.

Canonical doc: [forteplatforms.com/docs/guides/ach-direct-debit](https://forteplatforms.com/docs/guides/ach-direct-debit)

## Confirm in the browser with Stripe Elements

Pass the three Stripe identifiers from the response straight to your frontend. **`stripeAccount` is
required** on `loadStripe` — these are direct charges on the connected account, not the platform.

```typescript
import { loadStripe } from "@stripe/stripe-js";

const stripe = await loadStripe(stripePublishableKey, { stripeAccount: stripeConnectedAccountId });
const elements = stripe.elements({ clientSecret: stripeClientSecret });
elements.create("payment").mount("#payment-element");

await stripe.confirmPayment({ elements, confirmParams: { return_url: "..." } });
```

Without `stripeAccount`, confirmation fails with "no such PaymentIntent."

## Payment lifecycle

Forte maps Stripe PaymentIntent status to a `Payment.state` and updates it automatically via webhooks:
`DRAFT` → `PROCESSING` → `COMPLETED` (or `CANCELLED` / `FAILED`). A full refund moves it to `REFUNDED`;
a partial refund moves it to `PARTIALLY_REFUNDED` (still refundable) until the full amount is returned.

A `Payment` left unconfirmed in `DRAFT` for 24 hours is automatically cancelled (state → `CANCELLED`,
and its PaymentIntent is cancelled too, so it can't be confirmed afterward — create a new payment
instead of reusing the old client secret).

## Cancelling an unconfirmed payment

Cancel an abandoned payment instead of waiting 24 hours (cart emptied, plan changed, payment replaced).
It moves to `CANCELLED` and its PaymentIntent is cancelled, so the old client secret can't be confirmed.
Cancellable: `DRAFT`, and `PROCESSING` while Stripe status is `requires_action` (unfinished 3DS / ACH
verification). Already `CANCELLED` → returned unchanged (safe to retry). Anything else, or a confirmation
that wins the race → `400 PAYMENT_NOT_CANCELLABLE`; refund instead once money has moved. `INCOMPLETE`
subscriptions that start with this payment are cancelled too (future-dated ones are untouched). Both
surfaces have a route:

```
DELETE /api/v1/{projectId}/users/me/payments/{paymentId}               # signed-in user
DELETE /api/v1/projects/{projectId}/users/{userId}/payments/{paymentId} # backend
```

```typescript
await forte.users.usersDeletePayment({ projectId, paymentId });                  // browser
await forte.projects.projectsDeletePayment({ projectId, userId, paymentId });    // backend
```

## Refunds — backend only

`refundPayment` refunds a `COMPLETED` payment. By default it refunds the full remaining balance and
sets state to `REFUNDED`. Pass an optional `refundAmountCents` to refund only part of the charge —
the payment then becomes `PARTIALLY_REFUNDED` and stays refundable (repeat until fully refunded).
`refundedAmountCents` is the cumulative amount returned; `refundHistory` lists each refund.
There is **no client-side route** — only:

```
POST /api/v1/projects/{projectId}/users/{userId}/payments/{paymentId}/refund
```

```typescript
const forte = new ForteClient({ apiToken: process.env.FORTE_API_TOKEN });

// 1. Revoke the customer's entitlements in YOUR backend FIRST.
await revokeEntitlements(userId, paymentId);
// 2. Full refund (omit refundAmountCents to refund the remaining balance)...
const payment = await forte.projects.refundPayment({ projectId, userId, paymentId });
// ...or a partial refund of $10.00 → state becomes PARTIALLY_REFUNDED.
const partial = await forte.projects.refundPayment({ projectId, userId, paymentId, refundAmountCents: 1000 });
```

To refund individual lines, such as one item on a checkout, pass `createPaymentRefundRequest.lineItems`
instead of `refundAmountCents` (see `references/checkout.md`). Only `COMPLETED` or
`PARTIALLY_REFUNDED` payments are refundable (`PAYMENT_NOT_REFUNDABLE` otherwise; `PAYMENT_ALREADY_REFUNDED`
once fully refunded; `INVALID_REFUND_AMOUNT` if the amount is ≤ 0 or exceeds the remaining balance).

## Payment triggers (webhooks to your services)

When a payment changes state, Forte POSTs to one of your Forte Services over a private network. Use
it for fulfillment side effects (licenses, receipts, ledger writes).

- Events: `PAYMENT_COMPLETED`; `PAYMENT_FAILED` (terminal failure — chiefly an async ACH bounce days
  after `PROCESSING`); and `PAYMENT_REFUNDED` — on every full or partial refund, whether from your
  own `refundPayment` call (or the console **Refund** button), a Stripe-dashboard refund, or a lost dispute.
- Configured per project in the console (Project settings).
- Delivered over the private network, bypassing user auth: **don't add an auth exclusion** for the
  target path.
- Each delivery sends headers `Content-Type: application/json` and `X-Forte-Trusted: 1`, with body
  `{ userId, paymentId, paymentTime, state }`. A checkout fires one `PAYMENT_COMPLETED` that also has
  `subscriptionIds`.
- **Validate the `X-Forte-Trusted` header** — Forte strips it from any other request, so its presence
  proves the call is genuine.
- Retry policy: 5 attempts, 60s apart, 30s timeout; success = HTTP 2xx. Make handlers **idempotent on
  `(paymentId, state)`** and return 2xx in under 30s.

Test a handler against your local dev server (real payload, real `X-Forte-Trusted` header):
```bash
forte payment-triggers test            # interactive picker
forte payment-triggers test pmt_trigger_<id>
```

Canonical doc: [forteplatforms.com/docs/guides/creating-payments](https://forteplatforms.com/docs/guides/creating-payments)
