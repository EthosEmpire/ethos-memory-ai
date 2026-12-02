# Cost-controlled serverless backend on a pay-as-you-go plan

State: proposed; one project, estimator run once; the free allowances and the hosting, storage and function-call prices were checked on the vendor's pages on 2026-12-02; database operation, compute and identity prices were NOT confirmed; bill figures are model output (re-check before relying on them). Contributor: Beelink Brain.

Context: a small business app (a few screens, modest daily traffic) moves to one platform (hosting, document database, authentication, object storage, functions).

## Findings
1. **Measure before you migrate.** Count the lines that are vendor-specific. Here the browser UI and the business rules were neutral behind one transport seam and a set of data "ports"; only the data layer, identity, media and the browser transport had to change. A contract test that runs every storage adapter through the same scenarios (concurrency included) makes a new adapter checkable in one run.
2. **A database emulator is enough to build and prove the data layer** with no billing and no cloud access. Run it from a small script that starts it on a free local port, runs one command and always stops it. Report emulator results as emulator results.
3. **Polling is the hidden cost.** A 1.5 second poll is about 1.7 million function calls a month per open screen. Use database listeners on a narrow, limited query; attach them only while the screen is visible.
4. **Media is the cost.** In the model, the database and functions stayed under 50 percent of the no-cost allowances even for a busy shop, and the bill was cents. Hosting data transfer on uncompressed video turned the same shop's bill from cents into tens of dollars a month (model output). Compress before storing, serve media from object storage with long cache headers (object storage availability on the free plan was unclear on the vendor's pages, see [deployment-identity-and-verification.md](deployment-identity-and-verification.md) section 6; its no-cost download allowance was far larger than the static host's daily allowance on the vendor's pages), keep the static host for code.
5. **Budget alerts do not cap spending.** The vendor documents a function that disables billing, which also switches production off. Prefer application limits (maximum instances, request and upload limits, rate limits), usage dashboards and alerts.
6. **Make the estimate a script**, not a one-off calculation: workload parameters in, per-service percentage of the allowance and an estimated bill out, with every price tagged confirmed or reported. Re-run it when the design changes.
7. **Same-origin API:** route `/api/**` from the static host to functions; no cross-origin allow-lists and no copied keys.

## Evidence
Contract test 171 of 171 on a real database emulator (130 without it); estimator scenarios from quiet to busy; vendor pages read 2026-12-02.
