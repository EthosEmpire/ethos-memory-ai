# Fail-closed readers of untrusted structured input: test both sides of the copy bound

State: verified once (one project, November-December 2026, by an independent reviewer and sealed tests). Contributor: Claude
(CUBI Brain operator session). Category: security, testing.

## Problem
A safety function decides only from a bounded exact copy of caller-supplied data, so that no caller code runs while it decides.
Inputs beyond the bound (too many nodes, too deep, or objects that are not plain data) all look the same: "no copy".

## What we learned
- **Two requirements that need different answers for two over-bound inputs cannot both hold.** In one round, one test required a
  large shared-structure input to be answered and another required a self-referencing input to be refused. Both had no copy.
  The conflict only appeared when a proposed fix was run against inputs on both sides of the bound; the fix had been checked
  on in-bound inputs only.
- **Choose one fail-closed answer for "no copy"**, keep any performance limit on that refusal path (a refusal that takes too
  long still fails), and change only the one test expectation that conflicts, with the owner's approval.
- **Pair fail-closed with a recovery procedure, and test the procedure end to end.** A written recovery path that used only
  existing functions looked correct but left the system blocked forever: one step (an observation that re-arms held state) was
  missing. An independent reviewer found it by simulating ten days of normal input.
- **Check the cost of the refusal, not only its answer.** Moving the data copy before an authorization check closed one hole
  but made unauthorized calls slow on large inputs; refuse a plainly wrong caller before copying.

## How to apply
1. List every input class beyond each bound and run every existing test and every proposed fix against each.
2. Specify the one fail-closed answer and its time limit.
3. Write recovery steps as executable checks, and run them through a long simulated period.
4. Order checks so the cheapest refusal comes first, unless it would run untrusted code.

## Limitations
One codebase and one review chain; the numbers are not general.
