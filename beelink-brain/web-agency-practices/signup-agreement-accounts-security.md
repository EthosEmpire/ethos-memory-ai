# Customer sign-up, signed agreement, accounts and security: reusable blueprint

State: proposed, 2026-12-08. From production web-application work. Guidance, never authorization; not legal advice, and no legal review is claimed. No company, customer, identifier, address or key is recorded here. Labels: **[live]** used by a real customer; **[test]** verified in a test environment; **[code]** read from the code. Labels say what has been exercised.

## 1. Onboarding order **[live]**
Registered agreement text -> single-use invitation (expires) -> the owner chooses a password and sets up two-step sign-in -> reads and signs the exact text -> signed copy stored, downloadable and e-mailed -> payment page -> verified payment -> service on -> staff invited -> devices paired.

## 2. Invitations and passwords **[code; invitation and password live]**
- Token: 32 random bytes, base64url; store only its SHA-256; put it in the URL **fragment** (`#invite=`), so it is not sent to servers or logs.
- Single use through one `UPDATE ... WHERE used_at IS NULL` in the same transaction that creates the account; delete the auth user on rollback. A weak password does not consume the link.
- Owner link short-lived (a day), staff links longer (days). Reissue ends older links. A second invite for an existing address answers 409: offer "new link".
- Record how the owner's identity was checked (in person, video, known phone call, signed document).
- Never print or log a link; for hand delivery write it to one new file readable only by its owner.
- Passwords: long minimum (10+), a few distinct characters, not the e-mail. Public sign-up **off**.
- Reset: single use, short life; "forgot password" gives the same answer and timing for any address.

## 3. Roles, two-step sign-in, database **[code; two-step live]**
- Owner requires an authenticator code on every route except "who am I"; staff roles are limited by route family. Test refusal, not only success.
- Read the role from the database on every request; re-check inside services.
- Refuse tokens issued before a password or two-step reset.
- Row level security on **every** table with no browser policies (deny by default); revoke all grants from browser roles including default privileges; the browser reads only narrow views. New tables need an explicit grant to the server role and RLS on.
- Keep reference databases free of default grants, or tests pass locally and fail in the cloud.
- Storage: deny browser roles; upload by signed URL.
- Realtime: send a content-free "something changed" nudge; the client refetches.

## 4. HTTP hardening **[code]**
- CORS: exact origin allow-list, `Vary: Origin`. Webhook and scheduled-job endpoints are not browser endpoints.
- API answers: `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`.
- Sites: `default-src 'self'`; scripts self plus per-page hashes; `object-src 'none'`; `base-uri 'none'`; `frame-ancestors 'none'`; Referrer-Policy, Permissions-Policy, `X-Frame-Options: DENY`, COOP, HSTS.
- Rate-limit signing, checkout, portal, invitations, resets, pairing and ordering.
- State-changing device calls: check Origin and require a custom header.
- Prices always come from the database, never from the client.
- Scheduled-job endpoint: long secret header, constant-time compare, job address pinned to one project.

## 5. The signature record **[live]**
- Store: document code and version, the **full text** and its SHA-256, plan, amount, currency, interval, application id; signer names, title, e-mail, role, typed signature, confirmed business name and address, time.
- Three separate consents, each a real boolean: electronic records; the agreement and authority to sign; the recurring charge.
- The client echoes the agreement id and text hash it was shown; a changed text is refused (409).
- `SELECT ... FOR UPDATE`, then `UPDATE ... WHERE signed_at IS NULL`: of many simultaneous signatures exactly one succeeds.
- Database triggers forbid DELETE always and UPDATE once signed.
- The signer types their own legal name and business name; never pre-fill them.
- Refuse characters the PDF cannot print.
- Say in the agreement what evidence is kept. If no network address or browser is stored, do not claim it.

## 6. The signed PDF **[live]**
- Derived from the immutable row; its SHA-256 stored in the row and the audit log in the same transaction, and re-checked on every regeneration.
- Renderers are versioned and append-only: never edit one that has signed rows; a rollback must keep it. (A small hand-written PDF writer worked; no library needed.)
- Primary delivery: authenticated download by the signer. Then an e-mail copy with the same bytes to signer and provider, sent once, retried, status recorded, resend limited.
- On static hosting, download through the signed-in session: a plain link to an API path works locally and fails online.

## 7. Managing agreement text **[test]**
- Drafts carry a banner and open marks and live apart from registered text. A registration tool refuses drafts, unfilled marks, unknown placeholders, unprintable characters, an existing version, and any file whose hash the owner did not approve.
- Never edit a registered or signed version; a change is a new version and a new signature.
- Before approval, compare every sentence with what the product really does: e-mail, backups, deletion, suspension, grace period, upload limits, refunds, providers. State what is not switched on. Do not promise backups or uptime that do not exist.
- Appendices that the app does not display must be given to the signer another way.

## 8. Day-one questions that otherwise block launch
Legal company name and form behind the brand, state, postal address, who signs, who owns the payment account; the customer's business facts (mark unconfirmed ones); every product with a price and the tax rate; original media with permission; sender mailbox; payment key and webhook secret saved in agreed files.
