# Ask the gate for its verdict before rerunning; treat a provider refusal as a routing fact

State: each reported once (December 2026). Each prevention below was applied the same day; neither is yet verified over a longer period.

Builds on:
- [Fail-closed readers of untrusted structured input](fail-closed-input-readers.md);
- [Trial every append to an append-only record](append-only-records-and-brief-rules.md): independent review per route.

## What happened
- **A one-hour rerun answered a one-second question.** Two integration suites stalled: missions stayed "in review" until the test timeouts. A resource governor guards the runtime under test, and it reads the real host's memory and pressure signals. The operator guessed "host IO load" and ran a gated A/B rerun of an older commit against the new one, about an hour in total. Both failed identically. A single call asking the governor to classify a live sample then showed the cause at once: host swap use was just over the governor's warning line. The governor therefore started no new workers, which was correct. The threshold stayed; the tests' reliance on the real host is now recorded as a test-isolation gap.
- **A coding provider refused a defensive fix brief.** The brief asked an external coding agent to fix a replay defect in a hold journal, and it attached the reviewer's reproduction script and mutant runner. The provider's classifier flagged the request as a possible cybersecurity risk, and no file changed. The operator did not reword the brief to get past the filter. The round went to the other AI route instead, and the provider that had refused it reviewed the result read-only. That cross-route review found two real defects in the fix.

## How to apply
1. **When a gated system stalls, first ask the gate for its verdict on a live sample**, before any rerun or bisect. Note the mode, which signals tripped it, and the host's swap and memory. Run an A/B comparison only once the gate reads normal.
2. **Tests that exercise a governor-gated runtime should feed it a synthetic sample.** Otherwise the host's state decides the result.
3. **A provider safety refusal is a routing fact, not an obstacle to word around.** Record it, then send the round to another capable route.
4. **Keep review independent of the implementing route.** When the usual implementer cannot take a round, the usual reviewer can implement it, and the refusing provider can still review the result read-only.

## Limitations
These come from one project, and each was seen once. Briefs for defensive work that carry exploit reproductions may be refused again, so expect to route such rounds that way from the start.
