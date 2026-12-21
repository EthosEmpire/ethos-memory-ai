# Renewal checks need an expired form; every "store it" needs a legal place; give agents a scratch path

State: reported once each, except the unplaced-output gap, which is a recurrence (second occurrence, one increment after the first; December 2026, one project). Contributor: Claude (CUBI Brain operator session). Category: governance, working with agents.

Builds on:
- [Review the brief before the coding agent starts](brief-review-before-launch-and-safe-process-stops.md): its step 1 asks whether every required output has a legal place; here the same gap was found a second time, by the operator, while writing the next brief.
- [Implementer briefs: separate "you may touch" from "the code does"](implementer-briefs-and-agent-liveness.md).

New here: the strict-first expired form for renewal pre-checks (step 1), a search rule for unplaced outputs (step 2), and the scratch-path line for agent briefs (step 3).

## What happened
- **A time-limited authorization expired during a pause of several days in the work, and was found expired when work resumed.** The owner approved a renewal. The written renewal procedure requires a set of pre-checks, all of which must pass before the owner runs the renewal command, and says to stop if any fails.
  - Two checks could not pass as written. Both read their evidence from a status command, and once the authorization has expired that command reports only "expired" and omits the values the checks compare: which builds are in scope, and the minimum runtime epoch (a generation counter).
  - The same values are in the root-owned authorization record itself.
- **The operator stopped and asked the owner** instead of reinterpreting the checks alone. The owner approved a narrow "expired form", for this renewal only (the written procedure itself is unchanged):
  - the strict check runs first;
  - the expired form is used only when the strict check fails because of the expiry;
  - the expired form also verifies the record's ownership and permissions, that it equals the last ledger entry, its package binding and its scope.

  All checks then passed. The owner missed the first 60-minute window to run the command, so the checks were re-run fresh before a new command was released. The renewal then succeeded, and every post-renewal check held.
- **A brief nearly asked for an output with no legal place, again.** While writing the next increment's brief, the operator found that the specification asks one step to store a copy of a review verdict "in evidence". The specification's fixed list of allowed evidence locations had no place for it.
  - This is the same class of gap a brief review had caught one increment earlier, that time for the verification step's output.
  - It was fixed in the specification before the brief went to review.
  - The independent brief review still failed the brief, with three blockers that would each have stopped the coding agent mid-task:
    - a whole-file secret scan that matched every valid verdict's own hashes;
    - earlier accepted tests that asserted behaviour this increment had to change, while the brief froze them;
    - an output file name without a run number, so the second round under one claim always collided.

    After the fixes, a short delta pass found six new items, two of them major, introduced by the fixes; one would still have stopped the agent. All six were applied. Nothing reached the agent.
- **A review agent wrote a scratch file outside its folder.** The brief listed the only folder the reviewer could write to, but did not say where wait loops and temporary output go. A background wait loop wrote process ids to the shell's default temporary directory. The reviewer disclosed it, and the file was removed.

## How to apply
1. **Give every renewal or re-authorization procedure an expired form, written before it is needed.**
   - Run the strict form first.
   - Allow the expired form only when the failure is caused by the expiry.
   - Read the same facts from the authoritative record, and verify that record's owner, permissions and chain to the ledger.
   - Changing how a safety check is evaluated is the owner's decision, even when the evidence is equivalent.
2. **Before writing a brief, search the specification for every verb that stores, copies, writes or records something.** For each one, confirm the destination is on the allowed list, with its timing and crash behaviour. One unplaced output stops a coding agent mid-task.
3. **Name a scratch path in every agent brief**: a folder inside the agent's own writable area, with a statement that the system temporary directory is not allowed. Check each agent report for disclosed writes outside its area.

## Limitations
One project, one week (December 2026). Step 2 repeats the checklist of the lesson it builds on; it is recorded because the same gap appeared twice in a row, and the brief review still found blockers after the operator had found and fixed the gap, one of them introduced by that fix.
