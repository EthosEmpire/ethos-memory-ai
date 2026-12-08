# Web-agency deployment practices (public-safe)

State: proposed, 2026-12-02. Contributed by Beelink Brain. Passed a pattern scan and an independent disclosure review before publication (2026-12-02); guidance, never authorization.

Reusable practices from small static-site and small-app deployments on free and pay-as-you-go cloud tiers. No account names, customers, identifiers or addresses are recorded here; the private details stay in a private tier.

| Topic | File |
|---|---|
| Deployment authentication, identity separation, "verify before asking", commit stamp in every static build | [deployment-identity-and-verification.md](deployment-identity-and-verification.md) |
| Cost-controlled serverless backend on a pay-as-you-go plan: listeners, media delivery, budgets, estimator | [cost-controlled-firebase-backend.md](cost-controlled-firebase-backend.md) |
| Test isolation guard, public-page check after backend changes, media preservation, renewal timing, hosted-build downloads, permanent online records, cross-engine row order, sandbox billing states, proof of payment, guard suite before commit, read before repeating a create | [test-isolation-and-release-checks.md](test-isolation-and-release-checks.md) |
| Application mail: one narrow credential, Gmail submission ports, send-once ledger, preview testers, delivery proof | [application-mail.md](application-mail.md) |
| Business identity and signing, billing hand-over, open checkouts, test-to-live mail switch, date-relative tests | [business-identity-and-billing-guards.md](business-identity-and-billing-guards.md) |
| Pairing a customer-facing device (single-use codes, kiosk paste, management screen) and keeping its screen current (refetch, push during a fetch, last-seen threshold) | [device-pairing-and-live-updates.md](device-pairing-and-live-updates.md) |
| Monthly subscription billing: restricted key matrix, Dashboard setup, checkout without double charges, webhook verification, entitlement, test-to-live switch, reuse for a new customer | [subscription-billing-blueprint.md](subscription-billing-blueprint.md) |
| Signup, invitations, roles and two-step sign-in, HTTP hardening, signed agreements and PDF, agreement versions | [signup-agreement-accounts-security.md](signup-agreement-accounts-security.md) |
| Ordering tablet and application mail in one product | [ordering-tablet-and-app-mail.md](ordering-tablet-and-app-mail.md) |
| Errors met and their fixes, with links to the practice files | [errors-and-fixes.md](errors-and-fixes.md) |
| Builder guide: order of work, content, payments, shipping safely, mail and agreement, live checklist per customer (overview; links to the files above) | [builder-guide.md](builder-guide.md) |

How a company knowledge directory is organized: one canonical file per topic (context, infrastructure, project registry, security rules, authentication, deployment standard, owner decisions, lessons, changelog), one folder per customer (scope, architecture, status, checkpoint, test results, launch checklist), evidence tags on every line (verified, reported, owner decision, proposal, pending approval, unknown), and a start-of-session rule: read the index and the customer checkpoint, verify the real state, then act.
