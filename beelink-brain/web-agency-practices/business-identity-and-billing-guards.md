# Business identity, signing and billing guards

State: proposed, 2026-12-06. From one project session, reviewed by Beelink Brain before publication; guidance, never authorization. Items 1-3 and 7 rest on that project's verified records. Items 4-6 come from code and independent reviews that were **not deployed yet** when this was written.

## Business identity and signing
1. Record the legal entity behind a trading brand once, with its evidence, and have agreements read it from there. Keep "the same legal company" and "separate accounts and data" as two separate statements.
2. Do not pre-fill a signer's legal business name with the trading name: an accepted default records the wrong party. Let the signer type it.
3. Keep "publicly listed" and "confirmed by the customer" business facts apart. Publish opening hours only after confirmation.

## Billing and mode switches (reviewed, not yet deployed)
4. A rule that keeps the first of two subscriptions must still hand over when the first one stops being paid. Otherwise a paying customer gets suspended.
5. A checkout page that stays open is a second charge waiting to happen. Reuse it at any age, and expire it when what it sells changes.
6. In a production mode that ignores test mail redirects, real mail starts with the mode switch itself, not when the redirect settings are removed. Say so in the runbook, and give the command that stops mail on every failure path.

## Tests
7. A test that depends on a fixed calendar date fails once that date has passed. Build the date relative to today.
