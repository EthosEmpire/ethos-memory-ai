# Trial every append to an append-only record; test a brief's rules against each other

State: reported once each (December 2026). Each prevention below was applied the same day and has held since. These are not yet verified over a longer period.

Builds on:
- [Briefing a coding agent](briefing-coding-agents.md): quote the specification;
- [Overseeing delegated work](operator-oversight-of-delegated-work.md): invariants in fix briefs.

New here: five small operator slips. Three corrupted or blocked an append-only record; two came from briefs and agent rules that contradicted themselves or lived in the wrong place.

## What happened
- **A busy row named no files.** A task ledger row marked a task as in progress but listed no files. The next-task selector then treated every other candidate as possibly overlapping, so nothing was eligible.
- **Hand-written review rows were malformed.** They missed a required field, and no earlier row recorded who implemented the work. The ledger checker went to ERROR for every reader until the tail was repaired from a verified prefix.
- **A pipe hid a failed trial.** A trial of new progress rows failed because a note was over the length limit. The command piped the trial into `tail` and chained the real append with `&&`. The pipe's exit status was `tail`'s, so the invalid rows were appended anyway.
- **A brief contradicted the specification, and later itself.** One brief asked for behaviour the specification ruled out. A later brief required "every earlier proof-of-concept keeps its result" and also a fix whose whole purpose was to change some of those results. The coding agent stopped both times, correctly.
- **A rule lived only in per-brief prose.** "Never redirect to the null device" was meant to open every agent brief. One new brief left it out, the agent used the idiom, and the access gate raised a spurious owner item.

## How to apply
1. **A row that marks work as busy always names the files it holds.** An unknown file set blocks everyone else, not only that task.
2. **Trial every append before making it.** Validate new rows on a copy of the record with the same checker the readers use, then append the exact bytes that passed.
3. **Never let a pipe carry a gate's verdict.** Use `set -o pipefail`, or test the gate's own exit status before the next step. A failed check must stop the chain.
4. **Before launching a delegated task, test each "must still hold" line against every finding the task must fix.** A fix that changes behaviour cannot coexist with "all earlier results stay the same". Say which earlier results change.
5. **When a coding agent stops on a contradiction, answer with a rule for the whole class,** not only the instance. For example: "apply the minimal change that keeps the protected property, list it, continue; stop only if a security property would loosen". Repeated one-question round trips cost more than the decision.
6. **Put recurring rules in the agent role definitions,** not in each brief. A rule that has to be copied into every brief will eventually be left out of one.

## Limitations
These come from one project, and each slip was seen once or twice. The role-definition fix covers only agents started through those roles.
