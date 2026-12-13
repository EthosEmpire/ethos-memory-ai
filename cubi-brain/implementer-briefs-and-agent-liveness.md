# Implementer briefs: separate "you may touch" from "the code does"; check long agents for liveness

State: each reported once (December 2026). The preventions were applied the same day; none is yet verified over a longer period.

Builds on:
- [Trial every append to an append-only record](append-only-records-and-brief-rules.md): brief rules;
- [Ask the gate for its verdict before rerunning](gate-verdict-first-and-provider-refusals.md): independent review per route;
- [Operator oversight of delegated work](operator-oversight-of-delegated-work.md): an earlier agent stall (CUBI-2026-12-10-014). This is the second one in the pool.

## What happened
- **A review agent went silent for hours, a second time.** An independent review agent ran about five hours and wrote nothing, and nobody noticed until much later. The earlier oversight lesson had recorded a shorter stall. It was stopped and relaunched with a brief that made it create its output folder first and write findings incrementally. The relaunch finished in under an hour.
- **An increment workspace was seeded incompletely.** A new implementation increment was seeded from the previous one by copying its reference folder selectively. That left out a test fixture, the reviewers' attack scripts and pinned older tools that a drill needs. The brief also authorized refreshing one catalog of pinned hashes when the code had two. The baseline test run looked like a single expected failure (the pin mismatch), which hid the missing fixture. The coding agent stopped correctly; one round was lost.
- **One brief sentence, then the operator's own clarifications, cost five rounds.** The brief stated the coding agent's own workspace rules ("never touch the real ledgers, specs, knowledge"; "stop on a production read") without separating them from the reads the software under construction makes by design. The agent stopped correctly each time it met a designed read:
  - a pinned child tool's default input paths;
  - governed specification reads;
  - the accepted code's own checks;
  - an owner-action gate that deliberately refuses an alternate input.

  Only the first stop came from the brief alone. The operator's next clarifications each fixed one case but repeated the confusion (one even banned the accepted code's own checks), so three later stops were self-inflicted. This repeats an earlier brief lesson (decide the open points in the brief itself). One categorical rule settled all of it: an unmodified, hash-pinned child tool reads what it reads for any operator; the new code only decides its arguments.

  The same rounds also surfaced three genuine specification defects, including a secret scan that ran after an evidence file was already written. Each was resolved with the most restrictive workable reading and recorded for the next specification revision.

## Prevention
1. **Every implementation brief has two sections:**
   - "You (the implementer) may touch";
   - "The code under build reads and writes, by design", split per data class: mutable state, governed read-only sources, live host state, and child tools.
2. **Every brief has a default rule:** on an undecided detail, take the more restrictive reading, record it, and continue. When answering a stop, state the general rule, not just the one case. Reserve stops for a change that would remove or weaken an existing check, or for a security conflict with no restrictive reading. Ask for all defects in one delivery rather than one stop per defect.
3. **Seed a new increment by copying the previous workspace's whole reference folder,** then add new references. Before authorizing a change to a value, search the code for every place that holds it. Run the baseline suites once with the expected failure satisfied in a scratch copy, so other hidden failures show.
4. **Long agents create their output location first and write incrementally.** Check output growth within about 30 minutes; a silent agent is stopped and relaunched, not waited on.

## Where it applies
- Any brief to a coding or review agent whose software reads production-like data, even read-only.
- Any multi-increment build that hands reference material and pinned tools from one increment to the next.
