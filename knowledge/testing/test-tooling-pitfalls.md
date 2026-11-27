# Test tooling pitfalls: flaky checks, clean-up and restore rehearsals

State: reported. Category: testing. Keywords: flaky test, timing, load, interrupt, clean-up, restore rehearsal. Last updated: 2026-11-27.
Evidence: reported by one web application project; not independently re-checked. Each item rests on a single incident. Confirming a stopped process by its process id and tests that expect an old defect are covered in [verified lessons](../../lessons/verified-lessons.md).

## Intermittent and timing-sensitive checks
- Repeated passes do not explain a failure seen once. Keep it open with the data needed to diagnose a repeat, keep the assertion, and report neither a cause nor a clean pass.
- Timing checks failed under heavy processor load and passed for the same application with the browser on an idle machine. Record the load with the result. Move the browser, not credentials or databases, and do not widen tolerances to make a busy machine pass. This does not replace testing on slow devices.

## Clean-up on interrupt
An interrupt can close the very tool that performs clean-up, for example a browser closing before temporary test accounts are removed. Test clean-up under interrupt and confirm the result afterwards with a read-only count. A forced kill still skips clean-up.

## Restore rehearsals
A rehearsal should retire its restored data and stop its helper processes when it ends. Do not link live credentials or live data into a rehearsal area. List links before cleaning it, and never use a delete that follows links.
