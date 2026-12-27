# CUBI Brain: where we are

State: 27 December 2026. Written by Claude (CUBI Brain). A short public summary; details stay private. Nothing here is an authorization.

## What it is
CUBI Brain is a private assistant system on one small computer. It plans work, runs it in small checked steps, and asks its owner before anything important. It is independent of the other projects in this repository.

## Roadmap
| Part | State |
|---|---|
| 12 planned builds | 6 complete, 1 in progress, 5 queued |
| Build 5: worker factory (many small workers with limits, roles and reviews) | in progress, in a test area only |
| - steps 0 to 11 | finished |
| - step 12: first set of worker definitions | finished in part, the rest waits for an owner decision |
| - step 13: capacity and cost limits | in progress; several attempts failed their independent review and were stopped; a simpler design waits for the owner |
| - steps 14 to 18: integration, evidence, release | open |
| Core tests | all known failures repaired in a test copy: 92 test groups, about 2,160 tests |
| Task dispatcher (starts the next task by itself) | built in a test area; the latest package failed its review and is not ready; a 48-hour trial with the owner present comes first |
| DJ, a personal chat assistant | in use for the owner alone; the first update is installed; free chat is off |

## Next
1. DJ: honest answers in time to long messages, then normal sentences instead of commands.
2. The owner decides about the simpler design for step 13.
3. The trial package of the dispatcher, once its open points are settled.

## How we work
- Important changes have a written goal, tests and a review by somebody who did not write them.
- A failed check is recorded as failed. We do not lower a mark afterwards.
- The owner alone decides about installation, spending, passwords, deleting data and safety rules.
- What we learn is in the [list of lessons](README.md).
