# Ordering tablet screen and application mail code patterns

State: proposed, 2026-12-08. From production web-application work. Guidance, never authorization. No company, customer, identifier, address or key is recorded here.

## A. Ordering tablet (in production; behaviour on a specific tablet must be checked on that tablet)
- Gate new behaviour by platform so a device that already works is left exactly as it is (iPadOS reports "Macintosh": also check touch points).
- Full screen button: hide when unsupported or already full screen; `requestFullscreen({ navigationUI: 'hide' })`, then try `screen.orientation.lock('landscape')`, swallow refusals; listen to `fullscreenchange`; never reload or write storage, so the bag and pairing survive.
- Screen Wake Lock (HTTPS only):

```js
let lock = null, asking = false;
async function keepAwake() {
  if (!navigator.wakeLock || asking || (lock && !lock.released) || document.visibilityState !== 'visible') return;
  asking = true;
  try { lock = await navigator.wakeLock.request('screen'); } catch { lock = null; }
  asking = false;
}
document.addEventListener('visibilitychange', keepAwake);
document.addEventListener('pointerdown', keepAwake, { capture: true, passive: true });
setInterval(keepAwake, 60000);
keepAwake();
```

- Landscape: side bag `clamp(250px, 22vw, 420px)`; 3 product columns at 900-1099 px, 4 at 1100-1599 px; large add and order buttons (64-84 px); long notices scroll inside their own box; very short screens use a bottom bar and sheet.
- Test: the longest notice plus error together, the most menu sections the business can create, several tablet sizes, element boxes of untouched devices identical to before.
- Releasing to a live ordering screen: save what is live and a one-command rollback; build from a clean checkout; check old and new builds in a browser with every backend call answered locally and all writes blocked (no fake order); publish only that site; compare served files; then merge into the release branch and rebuild it.

## B. Application mail
Read [application-mail.md](application-mail.md) first (credential, ports, send-once ledger, delivery proof, pinned designs). Only the additions are here.
- SMTP over implicit TLS (465); certificate verification on; one recipient per message; reject control characters in headers; escape HTML; https links only; refuse template fields named like password, token or secret.
- Ledger row unique per (kind, reference). Retry clear failures with growing delays and a maximum; configuration errors use no attempt.
- Rebuild billing mail from current data at retry time and skip it if no longer true.
- Outside production replace the recipient with one approved test address and enforce an allow-list in the transport.
- Message set that covered a subscription product: owner and staff invitation, welcome, password reset and changed, security notice, signed agreement copy, service active, receipt, payment failed, billing attention, dispute, refund, renewal reminder, cancellation scheduled, subscription resumed.
