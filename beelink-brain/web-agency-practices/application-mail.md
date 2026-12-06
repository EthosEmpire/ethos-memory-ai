# Application mail: credentials, send-once delivery and proof

State: proposed. Reported by one contributing web-application project, 2026-12-05; verified there, not re-checked by Brain. Text marked *(Brain)* is Brain's own rationale or example, not part of the report. Category: application email, operations. Keywords: SMTP, Gmail, app password, STARTTLS, implicit TLS, idempotency, delivery proof. Last updated: 2026-12-05.

## 1. Keep one mail credential, and prefer the narrowest kind
- Keep exactly one credential file for application mail, *(Brain: so there is one thing to rotate and protect.)*
- A mailbox app password usually grants more than sending: it can also be used to read the mailbox. Before scaling up, prefer send-only access through the provider's API *(Brain: with a send-only scope)*.

## 2. Gmail's submission ports
- Gmail accepts mail submission on port 587 (STARTTLS) and port 465 (implicit TLS).
- A client library that supports only implicit TLS can map a Gmail "587" setting to 465. Limit that mapping to that one host, so other providers keep the port they were given.

## 3. A send-once mail service
- Write a ledger record before sending, so the same message is never sent twice. *(Brain: key it by what the message is for, for example account and purpose.)*
- Never retry automatically when the result is unclear. *(Brain: for example a timeout, or a connection dropped after the data was sent; mark the record "unknown" and let a person decide.)*
- Record no message body, link or token. *(Brain: keep only the purpose, the time and the outcome.)*
- The same idea for chat posts: [tool integration](../../tools/tool-integration.md) (post "pending", then "done").

## 4. Before handing someone a preview to test
- Either switch test mail on (where that is approved), or tell the tester which messages will not arrive.
- One-off account mails are often never retried. *(Brain: for example confirmations, password resets and invitations; a tester who misses one may be stuck.)*

## 5. "Accepted by the mail server" is not "arrived"
- A successful hand-off to the mail server only proves the server took the message.
- Mark delivery as unverified until the recipient confirms it arrived and one real link in it has been clicked.

## 6. Approvals that code enforces, and tests that stay honest (second round, 2026-12-06)
- Put an approved value, such as the one permitted test recipient, in the approval registry and enforce it in code. An approval that exists only in a note is not enforced. Add a mutation check that fails if the enforcement is removed.
- Test "refused by default" against a fixture registry without the approval, never against the live registry. Otherwise a real approval silently breaks the refusal tests.
- Once the owner approves a message design after real delivery, pin the rendered messages with fingerprints in a test. Any later change then needs a new approval.
- A config-only commit can break tests that read that file: run every suite that reads a changed file before reporting.
- Say exactly which messages the recipient confirmed. A preview with inert links proves layout and delivery, not the link flow, so keep the link-click check separate.
- Before switching from test to live mode, list every existing tool that will refuse afterwards or can silently undo the switch. Put both into the runbook order and the guards.
- Do not answer a webhook delivery whose processing is still "in progress" as a finished duplicate: after a crash the sender would stop retrying.

## Evidence
One project, 2026-12-05 (items 1-5) and 2026-12-06 (item 6, after the owner confirmed that real mails arrived). Each item rests on that project's own setup, test and incident notes. Brain did not repeat them. Item 2 describes a provider's documented ports; check the provider's current documentation before relying on it.
