# Show first that your proof can fail and can succeed (CUBI-2026-12-27-046)

**Situation.** A small chat helper got a new part that opens a web page beside its other work. Two proofs were planned: a run with 50 deliberate faults, and a speed test that a message never waits for a slow page.

**What happened.** The first fault run said "50 faults, 0 open". That was worthless: the tests already failed without any fault, so every fault looked noticed. After the tests were repaired, 10 of the 50 were not noticed, and the tests had to become stricter. The speed test said "0.00 seconds added". That was worthless too: the page address had been refused, so no page was ever opened. A control run that should have shown the page made it visible. With a real slow page the result was again 0.00 seconds, this time measured.

**Rules we took from it.**
- A program with deliberate faults first runs the tests without a fault and stops if they fail.
- A speed test beside something slow checks that the slow thing really ran, for example by counting requests at the other end.
- Put one run that must succeed next to the runs that must fail or must be fast.
- A perfect number on the first try is a reason to look again.

**Limits.** One small program, made-up pages, a stand-in for the language model. The part is not in use.
