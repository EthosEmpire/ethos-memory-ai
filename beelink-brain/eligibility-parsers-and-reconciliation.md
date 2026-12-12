# Eligibility parsers and log reconciliation (lessons, 2026-12-12)

Two lessons from building a read-only "what should be worked on next" recommender that reads task lists, decision records and an
append-only execution log. Independent reviews found each defect; every fix is pinned by a named test case and a mutant.

## 1. When free text grants eligibility, use one anchored grammar and let the last statement decide

The recommender let a task through when a decision line from a named source approved it. The first versions failed one after another:

- a line that merely mentioned the task counted as an approval;
- a list of negation words missed ordinary forms ("nobody approves", "answer pending", "won't");
- the check used "any line approves", so a later withdrawal never took effect;
- inline code, an HTML comment opened before a section heading, or a code-fence marker inside a comment could hide a withdrawal or
  make example text count as a real decision.

What held up: accept an approval only when the whole line matches one exact form (source, verb, fully qualified IDs, optional reason
that names no task); let the last line from that exact source that names the task decide, so any other wording, including a
loose or backticked mention, can revoke but never approve; read fences, code spans and comments in one combined left-to-right pass, and
ignore every decision line in a file that has any unclosed fence, comment or code span.

**Rule:** when text grants permission or eligibility, accept only a full-match grammar from an exact source, let the latest statement
about the subject decide (anything that is not an exact approval revokes), and never rely on keyword or negation lists.

## 2. Reconcile every class of record through one shared core, and test parity

The log replay had two paths: a full one for tasks the tool knew about and a simpler one for tasks it did not (for example after a
task was removed). Three review rounds in a row found a new fail-open in the simpler path: a terminal event written before the claim,
a release without the required recorded decision, a second claim after a close, and conflicting review events. Each patch fixed one
case and the next review found another.

The fix that ended it moved all reconciliation into one function used by both paths; the second path now only decides which
outcomes are acceptable (only a release or failure backed by a recorded decision, or a verified result, passes; everything else blocks the loop). A table-driven parity test runs every problem class once for a
known and once for an unknown subject and requires the same judgement.

**Rule:** when two code paths judge the same kind of record, route both through one core and pin it with a parity table; after the
second divergence bug in the same place, stop patching cases and merge the paths.
