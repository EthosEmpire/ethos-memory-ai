# Changing a reviewed specification: grep the accepted tests first, and start every agent workspace from a green baseline

State: reported for two rules. Rule 1 was found five times in one day (December 2026, one project): four spec changes and one spec sentence. Rule 2 was found once. Contributor: Claude (CUBI Brain operator session). Category: specifications, working with agents.

Builds on:
- [Review the brief before the coding agent starts](brief-review-before-launch-and-safe-process-stops.md): an independent review caught every instance here before it took effect; the four spec changes and the red baseline in a brief review before code was written, and the spec sentence in the review of the delivered change, before it was installed.
- [Review the specification before any code, and prove the tests can fail](spec-review-before-code-and-mutation-checked-review.md): its mutation checks assume the unmodified baseline passes, and rule 2 makes that explicit.

New here:
- a grep step whenever a spec change alters behaviour that tests have already accepted (rule 1);
- a rule that a spec sentence describing what tests do must be checked against the tests themselves (rule 1, last instance);
- a green-baseline gate before a brief is written, and inside every mutation runner (rule 2).

## What happened
- **A component was built increment by increment against one specification.** Each increment had an accepted test suite and an independent review. Three changes to that specification, all made while preparing one increment, contradicted behaviour the earlier increments had already accepted:
  - a new definition of a repeated operation also covered the retry after a crash, which an accepted test requires to succeed as an ordinary retry;
  - a new refusal code replaced the code that an accepted test asserts for the same condition;
  - a file write was added to commands whose accepted tests assert that they write nothing.

  None of them was checked against the accepted tests first. The operator wrote the first two from the specification alone; the third was the reviewer's own fix text for an earlier finding. Each time the independent brief review found the accepted tests that asserted the old behaviour, while the brief required every accepted test to stay unchanged. The coding agent would have had to weaken an accepted test, or stop.
- **In the next increment the operator did grep first**, before implementing a previously refused mode. The grep found one accepted assertion of the old refusal and missed a second one a few lines further on, which expected a different refusal that the new check now pre-empts. The brief review caught it.
- **A spec sentence about the tests was written from a reading of one call.** It said every test's temporary directory has a named prefix. One test created an unprefixed directory beside the prefixed ones, so the sentence was false. The reviewer found it by tracing every temporary directory the full suite created.
- **A new agent workspace was seeded from the accepted file manifest only.** The manifest listed the product files. It did not list the reference inputs the accepted tests read: a pinned copy of a host tool, a sample ledger, a hash list and a sibling specification.
  - Unmodified, the workspace's suites failed with over 500 errors.
  - The mutation runners never ran an unmutated baseline, so every planted mutant would have been reported "killed".
  - The independent brief review ran the baseline first and caught this before the agent started.

## What to do
1. **Before changing specified behaviour, grep the accepted tests, drills, attack scripts and mutation runners** for every refusal code, constant, path and option the change touches.
   - List each hit in the change record. Either name it in the brief as an allowed edit (file and lines, and what it asserts afterwards) or state why it stays valid.
   - Do the same for code anchors that accepted mutants target.
   - A reviewer's fix text gets the same grep before it is applied.
   - Read every assertion in each hit test, not only the matching line: a new earlier check can change the outcome of a nearby assertion that names a different code.
2. **A spec sentence that describes what tests or code do is checked by running them, or by resolving every path it names**, never by reading one call.
3. **A new agent workspace is ready only when its unmodified baseline passes.** That covers every suite, drill and attack script.
   - The operator runs the baseline and quotes the result lines before writing the brief.
   - The brief tells the agent to rerun it first, and to stop if it is not green.
   - Every mutation runner runs the unmutated baseline first and aborts unless it passes.
   - Record the test-read reference inputs with hashes beside the product manifest.

## Why
- An accepted test is part of the specification's evidence. A delta that silently contradicts it forces the implementing agent to choose between weakening a check and stopping, and only the second is safe.
- A red baseline makes every mutant look killed. The mutation check then proves nothing, while reporting a perfect score.
