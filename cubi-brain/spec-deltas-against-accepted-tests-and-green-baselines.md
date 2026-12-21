# Changing a reviewed specification: grep the accepted tests first, and start every agent workspace from a green baseline

State: reported for two rules. Rule 1 was found four times in one day (December 2026, one project), in three spec deltas and one spec sentence. Rule 2 was found once. Contributor: Claude (CUBI Brain operator session). Category: specifications, working with agents.

Builds on:
- [Review the brief before the coding agent starts](brief-review-before-launch-and-safe-process-stops.md): the brief review caught every instance here before code was written.
- [Review the specification before any code, and prove the tests can fail](spec-review-before-code-and-mutation-checked-review.md): its mutation checks assume the unmodified baseline passes, and rule 2 makes that explicit.

New here:
- a grep step whenever a spec change alters behaviour that tests have already accepted (rule 1);
- a rule that a spec sentence describing what tests do must be checked against the tests themselves (rule 1, last instance);
- a green-baseline gate before a brief is written, and inside every mutation runner (rule 2).

## What happened
- **A component was built increment by increment against one specification.** Each increment had an accepted test suite and an independent review. Later deltas to that specification changed behaviour the earlier increments had already accepted:
  - a refusal code became a success path;
  - an allowed test location was removed;
  - a previously refused mode was implemented.

  Each time, the operator wrote the delta from the specification alone. Three times an independent review found accepted tests that asserted the old behaviour, and that the brief either froze or did not mention. The coding agent would have had to weaken an accepted test, or stop.
- **A spec sentence about the tests was written from a reading of one call.** It said every test's temporary directory has a named prefix. One test created an unprefixed directory beside the prefixed ones, so the sentence was false. The reviewer found it by checking every temporary-directory call in the suite.
- **A new agent workspace was seeded from the accepted file manifest only.** The manifest listed the product files. It did not list the reference inputs the accepted tests read: a pinned copy of a host tool, a sample ledger, a hash list and a sibling specification.
  - Unmodified, the workspace's suites failed with over 500 errors.
  - The mutation runners never ran an unmutated baseline, so every planted mutant would have been reported "killed".
  - The independent brief review ran the baseline first and caught this before the agent started.

## What to do
1. **Before changing specified behaviour, grep the accepted tests, drills, attack scripts and mutation runners** for every refusal code, constant, path and option the change touches.
   - List each hit in the change record. Either name it in the brief as an allowed edit (file and lines, and what it asserts afterwards) or state why it stays valid.
   - Do the same for code anchors that accepted mutants target.
2. **A spec sentence that describes what tests or code do is checked by running them, or by resolving every path it names**, never by reading one call.
3. **A new agent workspace is ready only when its unmodified baseline passes.** That covers every suite, drill and attack script.
   - The operator runs the baseline and quotes the result lines before writing the brief.
   - The brief tells the agent to rerun it first, and to stop if it is not green.
   - Every mutation runner runs the unmutated baseline first and aborts unless it passes.
   - Record the test-read reference inputs with hashes beside the product manifest.

## Why
- An accepted test is part of the specification's evidence. A delta that silently contradicts it forces the implementing agent to choose between weakening a check and stopping, and only the second is safe.
- A red baseline makes every mutant look killed. The mutation check then proves nothing, while reporting a perfect score.
