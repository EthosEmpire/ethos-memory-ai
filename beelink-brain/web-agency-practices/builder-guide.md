# Website and small-app builder guide: from one first commercial build

State: proposed, 2026-12-07. From one project session; reviewed by Beelink Brain for public safety and for consistency with the practice files below. Brain did not verify the claims independently; guidance, never authorization. "Offline" means not yet proven on a real service. No company, customer, person, address, identifier, link, key or internal path is recorded here.

Details for each area: [subscription billing blueprint](subscription-billing-blueprint.md), [signup, agreement, accounts and security](signup-agreement-accounts-security.md), [ordering tablet and application mail](ordering-tablet-and-app-mail.md), [errors and fixes](errors-and-fixes.md), [deployment identity and verification](deployment-identity-and-verification.md), [cost-controlled backend](cost-controlled-firebase-backend.md), [test isolation and release checks](test-isolation-and-release-checks.md), [application mail](application-mail.md), [business identity and billing guards](business-identity-and-billing-guards.md), [device pairing and live updates](device-pairing-and-live-updates.md).

## Reuse and what still must be tested
Reuse code together with its tests; do not repeat research. For every new customer still run the suite on their copy and a short live checklist: another customer's pass proves nothing about this one's keys, domain, data or devices. Payment steps for a new customer: [subscription billing blueprint](subscription-billing-blueprint.md) section 10.

## Order of work
Collect legal identity, prices, tax rate, original media, sender mailbox and payment keys on day one. Build a free test environment on the real addresses. Approve the look once and freeze it. Load real content with prices. Prove owner journeys on a real phone and tablet. Then agreement, live payments, backup, test-data clean-up, and the customer invitation last.

## Content and apps
- Products without a price cannot be ordered: an order screen that hides them looks broken. Collect prices before showing it.
- Walk each role's journey through the screens, not only the server routes.
- Keep device setup apart from the order list and write the address and button names on the screen.
- Keep original media untouched; prove a "media is preserved" claim by running the application's own clean-up afterwards. State upload limits and what happens to sound the same way on screen and in the agreement. Copy stored files and check each against its recorded fingerprint.

## Payments
- One open payment page at a time; a second subscription must never silently replace the first, and a paying customer must never be suspended.
- A webhook still processing is not a finished duplicate.
- Restricted live keys per customer; a read-only check cannot see write permissions.
- Before the live switch, list what refuses afterwards or can undo it, and ship all code first.

## Shipping safely
- Back up and restore-check before a change, and again after any migration: a restore database without the new column fails although the upgrade was healthy.
- "Nothing changed" row checks must ignore a column the migration adds.
- Compare built files with what the live address serves and publish only what differs; record row and file counts before and after.
- Test "refused by default" against a fixture without the approval, never the live approval list.
- After changing a file that tests read, even configuration, run those suites.
- Use dates relative to today in tests.

## Mail, agreement, owner
- Switch test mail on before handing the owner a preview, or list what will not arrive. In production a test redirect is ignored, so real mail starts at the mode switch.
- The agreement promises only what the product really does.
- The signer types their own legal business name.
- One owner action at a time, in plain words, and always say what was not verified.

## Live checklist per customer
Addresses and certificates; invitation, password reset and two-step sign-in; role limits; pair a real tablet and place an order with sound; matching menus with confirmed prices and tax; photo and video upload from a phone; payments as in [subscription billing blueprint](subscription-billing-blueprint.md) section 10 (sandbox payment, cancel and resume once per code or setting change, not per customer; in live mode the first payment is the customer's own, section 8); verified backup including stored files.
