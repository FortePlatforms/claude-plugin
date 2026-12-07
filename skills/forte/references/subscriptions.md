# Subscriptions

Forte's Subscriptions API charges end-users on a recurring **monthly or yearly** schedule through
Stripe, with Forte as the orchestration layer. You define an inline price (the same line items as a
one-off payment); Forte saves the card on the first charge, re-charges it off-session each cycle,
retries failures during a grace period, and keeps you in sync via triggers. **Every renewal is an
ordinary Forte `Payment`**, so existing payment reporting and `PAYMENT_COMPLETED` triggers just work.

Subscriptions are **card-only** — ACH direct debit settles over several business days, which doesn't
fit a fixed renewal-and-grace schedule, so use ACH for one-off payments (`references/payments.md`), not
recurring billing.

## Prerequisites

- Same compliance/sandbox rules as Payments (live needs `APPROVED`; sandbox bypasses). See `payments.md`.

## Lifecycle

`state`: `INCOMPLETE` (first charge unconfirmed) → `ACTIVE` → `PAST_DUE` (a renewal failed; in the
grace window) → `CANCELLED` (terminal). The first charge is confirmed **on-session** with Stripe
Elements (and saves the card); renewals are **off-session** and automatic.

- `interval` is `MONTH` or `YEAR` only (charged once per interval — no "every N"). Other cadences:
  point the customer at support.
- `startTime` (optional, default now): a **future** start defers the first charge off-session to that
  time and **requires** a saved `paymentMethodId` (`SUBSCRIPTION_PAYMENT_METHOD_REQUIRED` otherwise).
  **Free trial** = `startTime` at trial end (no separate setting). It stays `INCOMPLETE` with no trigger
  until the first charge, so grant trial access on create, not on `ACTIVE` or `PAYMENT_COMPLETED`. To
  collect a new card for a trial, use `createCheckout` (`checkout.md`).
- `endTime` (optional): the last charge is the last cadence point ≤ `endTime`, then it cancels. Omit =
  bill forever.

## Create + confirm

Client-side (`forte.users.usersCreateSubscription`) or server-side with `userId`
(`forte.projects.projectsCreateSubscription`; Python: `projects_create_subscription`).

```typescript
const result = await forte.users.usersCreateSubscription({
  projectId,
  createSubscriptionRequest: {
    currency: "usd",
    interval: "MONTH",
    description: "Pro plan",
    lineItems: [{ description: "Pro plan", unitAmountCents: 4900, quantity: 1, taxCode: "txcd_10000000" }],
    customerAddress: { line1: "...", city: "...", state: "...", postalCode: "...", country: "US" },
    // paymentMethodId optional: omit to let the customer enter a card now (auto-saved for renewals).
  },
});
const { subscription, stripeClientSecret, stripePublishableKey, stripeConnectedAccountId } = result;
```

Confirm `stripeClientSecret` with Stripe Elements exactly as for a one-off payment (see `payments.md` —
`stripeAccount` is required). That single confirmation charges period 1 **and** saves the card. The
subscription flips `INCOMPLETE` → `ACTIVE` automatically. `createSubscriptionPreview` is the read-only
quote (returns totals + estimated `nextRenewalAt`); like create, it's on both surfaces
(`forte.users.usersCreateSubscriptionPreview` / `forte.projects.projectsCreateSubscriptionPreview`).

## Manage

- **Change card**: `PATCH .../subscriptions/{id}` `{ paymentMethodId }` (re-validated as the user's own;
  if `PAST_DUE`, charges the new card immediately to recover).
- **Change price**: `PUT .../subscriptions/{id}/items` with the **full** `lineItems` list → staged,
  effective next renewal (current period frozen).
- **Discounted first period** (no coupon setting; line items can't be negative): default to
  `createCheckout` with the discounted period as a one-time line and the full-price subscription
  `startTime`d at that period's end (see `checkout.md`, Future start). One call, works client-side.
  **Alternative** when the sub must be `ACTIVE` from the first charge: `createSubscription` with the
  discounted price, e.g. "Pro plan (first month 50% off)" at `2450`, then
  from the backend, right after create returns, `forte.projects.putUserSubscriptionItems({ projectId,
  userId, subscriptionId, putSubscriptionItemsRequest: { lineItems: [/* full price */] } })`. The
  on-session first charge bills the discount; the staged full price starts at the first renewal. Skipping
  the `PUT` = discount forever. Items route is server-side only. Several discounted periods: `PUT` after
  the last discounted period's `PAYMENT_COMPLETED` (`SUBSCRIPTION_CHARGE_IN_PROGRESS` 400 → retry
  shortly). Future-dated sub: its first charge bills the staged price, so `PUT` after that first charge.
- **Cancel at period end**: `PATCH` `{ cancelAtPeriodEnd: true }`; before a future `startTime`, it cancels on
  that date without charging. **Cancel now**: `DELETE` (no refund of the current period). Acting on a
  `CANCELLED` sub → 400.
- **Dunning**: a failed renewal → `PAST_DUE` + retries over a grace window; updating the card recovers
  immediately; exhausting retries → `CANCELLED`. `paymentMethodExpiresBeforeNextRenewal` + the cached
  `cardBrand/cardLast4/cardExp*` let you warn before failure.
- **Refund**: refunding a subscription charge through the API or console **cancels the subscription by
  default**, even a partial refund. `keepSubscriptionActive=true` keeps billing, on full refunds too.
  A partial refund made in the Stripe dashboard does **not** cancel it; a full refund there or a lost
  dispute does.
- **Plan plus one-time items**: use `createCheckout` (see `references/checkout.md`,
  [forteplatforms.com/docs/guides/checkout](https://forteplatforms.com/docs/guides/checkout)) for one
  charge covering one-time lines and up to 10 subscriptions.

## Triggers (reuse Payment Triggers)

Every renewal is a `Payment`, so configure normal payment triggers. **One** new event,
`SUBSCRIPTION_STATUS_CHANGED`, covers the lifecycle moments payment events don't. **There is no
"subscription created" event** — activation is the first `PAYMENT_COMPLETED`.

| Event | When |
|---|---|
| `PAYMENT_COMPLETED` | First charge AND every renewal AND every recovery charge (grant/extend access). |
| `SUBSCRIPTION_STATUS_CHANGED` | Transition to `PAST_DUE` (prompt to fix card) or `CANCELLED` (revoke). `state` says which. |
| `PAYMENT_REFUNDED` | A subscription charge refunded/disputed via Stripe (same rules as payments). |

Exact sequences:
- **Create/activate** → one `PAYMENT_COMPLETED`. (No "created" event.)
- **Each renewal** → one `PAYMENT_COMPLETED`.
- **Renewal fails** → one `SUBSCRIPTION_STATUS_CHANGED` `state:"PAST_DUE"`, fired **once** on
  `ACTIVE→PAST_DUE` (not per retry). When a retry/card-fix succeeds → a single `PAYMENT_COMPLETED` (no
  separate "recovered" event).
- **Cancel** (any cause: DELETE, at-period-end, grace exhausted, `endTime`) → one
  `SUBSCRIPTION_STATUS_CHANGED` `state:"CANCELLED"`; plus `PAYMENT_REFUNDED` if a refund/dispute caused it.

Trigger body adds `event` (the event name), `subscriptionId` (on subscription events), and `state`
(`COMPLETED`/`REFUNDED`/`PAST_DUE`/`CANCELLED`); `paymentId` is on payment events. `PAYMENT_COMPLETED`
for a subscription's first charge or a renewal carries both `paymentId` and `subscriptionId`. A checkout
sends one `PAYMENT_COMPLETED` with a `subscriptionIds` array (plus `subscriptionId` when exactly one). Make handlers idempotent on
`(event, paymentId|subscriptionId, state)`. Delivery/headers/retries identical to payment triggers.

Canonical doc: [forteplatforms.com/docs/guides/creating-subscriptions](https://forteplatforms.com/docs/guides/creating-subscriptions)
