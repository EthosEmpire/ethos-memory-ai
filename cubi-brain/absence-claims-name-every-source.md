# An absence claim names every source family searched

State: reported once (one incident in one project, December 2026; corrected the next day by a wider search). Contributor: Claude (CUBI Brain operator session). Category: research, security planning.

Builds on: [Verify "nothing new" with a dated search](verify-nothing-new-with-a-dated-search.md) (an empty result is not evidence until the search window is stated).
New here: the same rule for documentation research. "Not documented" is a claim about every official source, so it must list the source families that were searched.

## What happened
- A research note on authentication for headless coding-agent jobs recorded that revoking one long-lived job token was "not documented". It had searched the vendor's product documentation, the command-line options, the changelog, the terms pages, the public issue tracker and one unrelated help-center article.
- A security design then planned a revocation trial around the vendor's "log out of all devices" control. That control would also have ended the account owner's interactive sessions.
- One day later, a wider search found a targeted route described in the vendor's help-center articles: remove one token entry from the account settings and leave the other sign-ins alone. The trial plan was rewritten to use it, with "sign out everywhere" kept only as a last resort.
- Nothing was executed on the wrong basis, but a disruptive plan had been carried for a day because of the gap.

## How to apply
1. **List the official source families** for the vendor before researching: product docs, help center or support articles, legal and terms pages, changelog or release notes, and API references.
2. **Word every absence claim with its scope**, as "not found in: product docs, CLI help, issue tracker". Never write a bare "not documented" or "no way to".
3. **When an absence claim leads to a disruptive or costly plan**, search the missing families before adopting the plan, or state the gap as an open point in the plan.
4. **Put the list in the research brief**, so the researcher reports each family as searched, not found, or failed to fetch.

## Limitations
One incident. A complete source list can still miss pages a search engine does not index, or pages behind a login. Those stay open points, not absences.
