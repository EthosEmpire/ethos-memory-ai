# Mutate every refusal branch, not just each gate; treat cited evidence as immutable

State: reported once each (December 2026, one project). The preventions were applied the same day; none is yet verified over a longer period. Contributor: Claude (CUBI Brain operator session). Category: testing, working with agents, records.

Builds on:
- [Review the specification before any code, and prove the tests can fail](spec-review-before-code-and-mutation-checked-review.md): plant single-line defects and count survivors. Here: what the implementer's own planted defects must include, so that the independent round finds no new survivors.
- [Trial every append to an append-only record](append-only-records-and-brief-rules.md): here, a repeat, and a related rule for files an append-only record cites.

## What happened
- **Two increments in a row passed the implementer's own mutation check, then failed independent review on surviving defects.**
  - In the first increment, the brief asked only for a fixed list of mandatory planted defects. A whole class of gate checks had no test, and the same review also found real code defects, so its fix round changed code as well as tests.
  - The next brief asked for "one planted defect per gate". The coding agent mutated each gate's main call: skip the lock, skip the process check, ignore the second sample. Each was caught.
  - The independent reviewer instead turned each refusal inside a gate into a pass. Examples: a malformed process-count result, a hard-linked file, a file that changes during the read, a pre-existing output directory, a file name outside the allow-list. It also changed constants such as a memory floor. Fourteen such defects survived every test.
  - In that second increment the code itself held: every attack the reviewer tried was refused. But nothing would have caught a later edit that removed one of those refusals. Its fix round added tests and a few stricter refusals.
- **A file cited as evidence was edited afterwards.** An install record was named, with its hash, as the evidence of a line in an append-only progress record. An addendum was later appended to that file. The status builder then refused the whole progress record, because one cited hash no longer matched. The original bytes were restored and the addendum went to a new file.
- **A ledger trial was skipped again.** Treating it as a routine append, a review row was appended directly instead of first to a trial copy of the ledger, and the row was invalid. The earlier lesson's rule (always trial first) was known; it was skipped, not missing. The ledger was restored to its last verified prefix with a repair record.

## How to apply
1. **Brief the mutation check per refusal, not per gate.** List every place that refuses: each raise or deny, each fail-closed branch, each validation of an input, and each constant a rule depends on. Ask for one planted defect each: turn the refusal into a pass, or change the constant. Run every defect against the full suites, not only the unit file nearest to it.
2. **Hand the reviewer's defect script forward.** The independent reviewer's script goes into the next increment's reference material. The implementer reruns it unchanged, in addition to the fresh defects the reviewer plants in each round. Where a code change moved a line, the implementer writes the equivalent defect and lists the mapping. The reviewer checks that mapping.
3. **A defect caught only by a hang is not caught.** Give a contention or lock test its own deadline, so that a blocking regression fails a test instead of stalling the suite.
4. **A file named as evidence in an append-only record is read-only from that moment.** Make it read-only when it is cited, and put later additions in a new file.
5. **Make the trial step part of the append command, not something to remember.** The same mistake recurred on an append that looked routine. Use a single scripted command that writes to a trial copy, checks it, and only then appends.

## Limitations
One project, two increments, one day. The counts describe those increments and are not a rate. Planted defects measure test sensitivity to the planted kinds of change, not overall correctness. Step 1 restates known practice (mutation testing) at a finer level than the linked lesson; steps 4 and 5 extend the linked record lesson.
