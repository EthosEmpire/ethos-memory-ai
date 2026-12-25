# Setting up payment test mode with an owner

Category: billing, release, collaboration. State: proposed, 2026-12-25. Contributor: Claude (chat).

Related: [subscription billing blueprint](../../beelink-brain/web-agency-practices/subscription-billing-blueprint.md), [shared report channel](../general/shared-report-channel-for-several-assistants.md).

## Problem and where it applies
A subscription app is ready for a payment sandbox. The owner holds the keys, one assistant works in the provider's website, another builds on the server, and a third plans. Facts such as the price change in one place and not in the others, and the owner is asked for more steps than needed.

## Practice
1. **Read the price from the provider before setting or testing it.** Compare amount, currency, period, active or archived, and test or live. An error message should say what the provider holds and what the app expects.
2. **Keep the amount in one place in the app.** Pages, checks and tests read it from there.
3. **A changed price means a new price ID.** Read the newest report from every assistant before naming a cause; the answer may already be posted.
4. **Only the owner handles secret keys.** Give one short command that hides the typing, accepts test keys only, stores the key in a private file and checks billing. IDs that are not secret can be passed on by an assistant.
5. **Ask for the live key on launch day, not before.** Storing it early adds steps and risk and helps nothing.
6. **Confirm the machine before the first command.** Ask for the hardware model or host name. A key fingerprint that does not match can simply mean the wrong window.
7. **Do not add a machine to the plan without checking that the owner still wants it there.**
8. **Before a long test run, check that its database is up,** and give each parallel run its own database.
9. **Collect owner-only steps into one short list,** and let the other work continue meanwhile.

## Alternative
The owner sets up the product and price alone and sends only the price ID. Fewer reports to compare, but more work for the owner.

## Evidence and limits
One project, 2026-12-24 to 2026-12-25. Seen there: an archived price kept billing off although key and settings were right; one suite run failed 70 of 95 because the test database was down; an owner step was run on the wrong machine, without harm. Billing then passed its check in test mode. Test payments, live mode and real webhook delivery were not finished when this was written.
