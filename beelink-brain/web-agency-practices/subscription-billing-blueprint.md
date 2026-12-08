# Monthly subscription billing with Stripe: reusable blueprint

State: proposed, 2026-12-08. From production web-application work (hosted Checkout, one monthly plan per customer business, serverless functions on Postgres). Guidance, never authorization. Stripe changes: re-read its current documentation before relying on a permission or field name. No company, customer, identifier, address or key is recorded here.

Evidence labels: **[live]** seen working with real money; **[sandbox]** real Stripe test mode with the real code; **[offline]** automated tests against a stand-in; **[code]** read from the code, not separately exercised. Labels say what has been exercised.

## 1. Keys and settings to prepare (do this once, before building)

| Name | What it is | Notes |
|---|---|---|
| `STRIPE_SECRET_KEY` | server key | LIVE: **restricted** key (`rk_live_`) only; the code refuses `sk_live_`. TEST: `rk_test_` preferred. One key per customer business. |
| `STRIPE_WEBHOOK_SECRET` | `whsec_...` of that mode's endpoint | TEST and LIVE secrets are different; keep them in separate files. |
| `STRIPE_MODE` | `live` or anything else = test | default to test |
| `STRIPE_LIVE_ACCOUNT_ID` | pinned `acct_...` | checked with `GET /v1/account` before live calls |
| `STRIPE_LIVE_PRICE_ID` | pinned monthly price | checkout answers 503 without it |
| `STRIPE_LIVE_PORTAL_CONFIGURATION_ID` | pinned billing portal setup | portal answers 503 without it |

Hosted Checkout needs **no publishable key** in the browser. A person pastes secrets into their own terminal or the provider's secret store, never into a chat, Git or a report.

## 2. Restricted key permissions

**[live]** for checkout only. The portal, cancel and resume writes are unproven under this live key matrix. Write levels were set and confirmed by the account owner, not probed.

| Permission in the key editor | Level |
|---|---|
| Subscriptions | **Write** |
| Checkout Sessions | **Write** |
| Customer portal | **Write** |
| Charges and Refunds | Read |
| Payment Disputes | Read |
| Payment Intents | Read |
| Invoices | Read |
| Products | Read |
| Prices | Read |
| everything else (Customers, Events, Coupons, Promotion Codes, Payment Methods, Balance, Payouts, Webhook Endpoints, ...) | None |

- `GET /v1/account` must also answer (account pin). If it returns 403, enable the permission the error message names.
- **[live]** Creating a Checkout Session for a new subscriber worked with Customers = None.
- **[sandbox]** only, not yet used with real money: billing portal, cancel and resume.
- Expect some reads to stay open although set to None (promotion codes, payment methods, setup intents, credit notes, plans): inherited from the other permissions. Anything else readable is a real finding.
- A read probe cannot see write levels: the account owner confirms them in the Dashboard.
- Probe a new key early: the first one tried had write access the application never needed.
- The application never refunds: the key has no refund permission, on purpose.

## 3. Dashboard setup (by the account owner)

**[live]** on one account for product, price and webhook; the portal is not yet exercised with real money.

1. One product, one recurring monthly price (decide tax handling before creating it: its amount, currency, interval and, once set, tax behaviour cannot change; create a new price instead), quantity 1, no trial unless agreed.
2. Billing portal: payment method update and invoice history **on**; subscription cancel and customer update **off** (the application offers cancel itself). Turn off payment method types the product does not support.
3. Webhook endpoint: events of your own account, payload "Snapshot", **API version equal to the one pinned in code**, exactly these 12 events:
   `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid`, `invoice.payment_failed`, `charge.refunded`, `refund.created`, `refund.updated`, `charge.dispute.created`, `charge.dispute.updated`, `charge.dispute.closed`.
4. Statement descriptor, and decide who sends receipts: Stripe or the application, not both.

## 4. Server calls the application makes **[code]**

| Call | Why |
|---|---|
| `GET /v1/account` | key belongs to the pinned account and can charge |
| `POST /v1/checkout/sessions`, `GET .../{id}`, `GET ...?status=open`, `POST .../{id}/expire` | start, reuse and retire payment pages |
| `GET /v1/subscriptions/{id}` (expand `latest_invoice`), `POST /v1/subscriptions/{id}` | state; `cancel_at_period_end` |
| `GET /v1/invoices/{id}` (expand `payments.data.payment.payment_intent`), `GET /v1/invoices?subscription&status=paid`, `GET /v1/invoice_payments` | proof of payment |
| `GET /v1/charges/{id}`, `GET /v1/refunds?charge`, `GET /v1/disputes?charge`, `GET /v1/disputes/{id}` | reversals |
| `POST /v1/billing_portal/sessions` | customer portal |

Small client: form encoding with bracket notation, bearer key, request timeout, `Stripe-Version` header, errors scrubbed of anything shaped like a key. Send the API version pinned in code (format `YYYY-MM-DD.name`); check Stripe's changelog before changing it.

## 5. Checkout without double charges

**[code]** and **[sandbox]**.

- `mode: subscription`, `payment_method_types: ['card']`, one line item (recorded price, quantity 1).
- `client_reference_id` = your tenant id; reuse the existing `customer`, else `customer_email`.
- `metadata` **and** `subscription_data.metadata`: tenant id, app id, environment, plan code, agreement version, account reference. The webhook uses these to ignore other products' subscriptions.
- `custom_text.submit.message`: the recurring-charge disclosure, versioned.
- Success and cancel URLs back to the account screen. Unlock nothing from the return URL.
- Idempotency key: `checkout-{account}-{previousSessionIdOrFirst}-{disclosureVersion}-{priceId}`.
- Order inside the request: sync from Stripe, take a database advisory lock, then: previous session still open with the same offer -> return the same URL; different offer -> expire it; completed -> sync and answer 409 if the subscription runs; any lookup error other than 404 -> fail, never create a second session.
- Require: signed agreement (current version), owner role, returned URL on `checkout.stripe.com` (or your configured Checkout custom domain), rate limit.
- No idempotency key on `cancel_at_period_end`: setting a flag repeats safely, a reused key would replay an old answer.

## 6. Webhook **[live for the three first-payment events]**

Public function (no login token), POST only, **raw body text**, then verify:

```js
const hex = (b) => [...new Uint8Array(b)].map((x) => x.toString(16).padStart(2, '0')).join('');
const safeEqual = (a, b) => { if (a.length !== b.length) return false; let d = 0; for (let i = 0; i < a.length; i++) d |= a.charCodeAt(i) ^ b.charCodeAt(i); return d === 0; };
export async function verifyStripeSignature(secret, header, rawText, { toleranceSec = 300, nowMs = Date.now() } = {}) {
  if (!/^whsec_/.test(secret ?? '')) throw new Error('webhook_not_configured');            // answer 503
  const parts = String(header ?? '').split(',').map((p) => p.trim().split('='));
  const t = Number(parts.find(([k]) => k === 't')?.[1]);
  const sigs = parts.filter(([k]) => k === 'v1').map(([, v]) => v);
  if (!Number.isInteger(t) || !sigs.length) throw new Error('bad_signature');               // 400
  if (Math.abs(nowMs / 1000 - t) > toleranceSec) throw new Error('bad_signature');
  const key = await crypto.subtle.importKey('raw', new TextEncoder().encode(secret), { name: 'HMAC', hash: 'SHA-256' }, false, ['sign']);
  const expected = hex(await crypto.subtle.sign('HMAC', key, new TextEncoder().encode(`${t}.${rawText}`)));
  if (!sigs.some((s) => safeEqual(s, expected))) throw new Error('bad_signature');
}
```

- The signature check needs no key permission. `rawText` must be the exact received body: re-serialising parsed JSON breaks it.
- Refuse an event whose `livemode` does not match the mode.
- The event is only a **trigger**: read the current objects from Stripe and write that, inside one lock. This handles out-of-order delivery.
- Duplicates: insert the event id as a claim. Finished -> 200 `duplicate`. Still processing -> **409** (retry later). A claim stuck processing for several minutes may be taken over. A failure deletes the claim and answers 500 so Stripe retries.
- A second subscription for the same tenant is flagged for a person, never auto-cancelled, and never silently replaces a serving one.

## 7. When is the service unlocked (entitlement)

**[code]** and **[sandbox]**.

Unlocked = agreement signed AND verified payment evidence AND status in `active | trialing | past_due` AND not lapsed AND (a paid month covers now OR inside the renewal window).

- A **qualifying invoice**: `paid`, this subscription, right currency, total = subtotal = amount paid = plan price (this holds only for tax-inclusive or untaxed prices with no discount; otherwise compare subtotal with the plan price and amount paid with total), one non-proration line with the plan price and quantity 1, a period of about one month, and a PaymentIntent that `succeeded` for that amount. Keep a ledger of paid months.
- Policy that was chosen: no grace days; a **24 hour renewal window** after the last paid month, only while `active`, not cancelling, no failure on record, no open dispute, last month not reversed. A first payment gets no window.
- A failed renewal pauses at once. Cancel takes effect at period end and is allowed while paused. Refunds and disputes are recorded and e-mailed; they do not remove access by themselves.
- Paused: the staff API answers 402 except account, agreement and billing routes; ordering answers 503; public pages stay.
- A scheduled job runs every 10 minutes and re-checks Stripe: urgent accounts on each run, others a few times a day. The webhook alone is not enough.
- Walk the rule through the provider's renewal timing before fixing it: a "no grace" rule without the window pauses everyone at each renewal.
- Proof of a payment is a paid invoice and the paid-through date, never a displayed renewal date.
- The agreement's wording about grace and suspension must say exactly what this code does.

## 8. Test to live switch

**[live]** on one account.

1. Ship all server code first; list every tool or job that refuses afterwards or can undo the switch.
2. Back up and restore-check. Remove test data by verified test markers only.
3. Turn scheduled jobs on, any deletion job **off**.
4. Fresh read-only probe of the live key (needed reads answer, forbidden reads refused).
5. Set live secrets, smoke-test, then write the live price and portal ids ("arm"). Real mail starts here if mail follows the same mode.
6. Allow rolling back to test mode only while no live payment exists.
7. Invite the customer last. Payment, cancel and resume are tested in the sandbox; in live mode the first real payment is the customer's own.

After the first payment, read only: one subscription, one invoice paid, one charge, one payment intent, one completed checkout, no duplicate; events processed; app and Stripe show the same renewal date.

## 9. What was proven, and what still needs checking

| Area | Proof |
|---|---|
| Checkout, first monthly payment, three webhook events, unlock | **[live]** on one account |
| Duplicate and reordered events, one open payment page, renewal, failed payment, recovery, cancel and resume, portal | **[sandbox]** (real Stripe test mode, but a local database, not the cloud host), with a broader test key than the live matrix |
| Refunds and disputes | **[offline]**; not yet exercised with real money |
| Second-month renewal | not yet exercised with real money |

## 10. A new customer on unchanged payment code

No full manual sandbox journey is needed when the payment code is unchanged; steps 0-7 below are still required. Reuse the code, the key matrix, the webhook handler, the billing rules **and the automated tests**.

0. Before the first customer on this code goes live: portal, cancel and resume have passed one sandbox run under a restricted key matching the live matrix (section 2), and the result is recorded. Repeat when payment logic, Stripe's API behaviour, the key permissions or a material setting changes.
1. The customer's own authorized Stripe account.
2. Their product and price.
3. Their restricted key (section 2).
4. Their webhook endpoint (section 3): the account owner confirms in the Dashboard the 12 events, payload "Snapshot", the API version equal to the one pinned in code, and the signing secret stored where the application reads it.
5. Run the existing automated tests and the read-only configuration checks (account, price, portal, key probe). In the sandbox, send a test event with the Stripe CLI (`stripe trigger <event>`) and see it accepted; for the live endpoint, the first payment in step 7 is the check (a live trigger would create real objects). Refusing an event of the wrong mode is covered by the automated tests.
6. Switch to live after those pass and the owner approves.
7. Verify the first authorized customer payment and activation (read only).

Run a targeted sandbox test again only when payment logic, Stripe's API behaviour, the key permissions or a material setting changes. Code paths need not be re-proven for each customer; each account's own settings are still checked in steps 4, 5 and 7.

Another business's pass proves nothing about this customer's account settings: steps 5 and 7 are never skipped.
