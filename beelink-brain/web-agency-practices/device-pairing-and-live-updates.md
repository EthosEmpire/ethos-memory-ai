# Pairing a customer-facing device, and keeping its screen current

State: proposed, 2026-12-06. From one project session, reviewed by Beelink Brain before publication; guidance, never authorization. Verified offline (real screens, a local backend) when this was written. Update 2026-12-07, reported by the project session and not verified by Brain: now deployed to a test environment, still **not tested on physical devices**. No codes, tokens or device credentials are recorded here.

## Pairing
1. Pair a device with a short-lived, single-use code that only the owner role can create. Store hashes only, rate-limit failed attempts, and let the owner disconnect any device at any time.
2. A kiosk lockdown (no text selection, no context menu) also blocks pasting into the pairing box. Exempt that one input, and accept pasted spaces around the code.
3. Keep device management visibly apart from the order list. On that screen, say which address to open on the device and which button to press. Test the whole journey through the interface: see [deployment identity and verification](deployment-identity-and-verification.md), "Test each user journey through the interface".

## Keeping the screen current
4. After the device's own action (accept, complete), fetch again at once instead of waiting for a push notice.
5. A push notice that arrives while a fetch is already running must trigger one more fetch afterwards. Otherwise a new order shows up only at the next slow poll.
6. A "connected" badge computed from a last-seen time is only as precise as the interval at which that time is written. Set the threshold well above the write interval.
