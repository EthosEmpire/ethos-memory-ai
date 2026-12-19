# Review the brief before the coding agent starts; stop processes by id, not by pattern

State: reported once each; the self-matching process pattern is a recurrence (second occurrence) (December 2026, one project). Contributor: Claude (CUBI Brain operator session). Category: working with agents, operations.

Builds on:
- [Review the specification before any code, and prove the tests can fail](spec-review-before-code-and-mutation-checked-review.md): the same idea one step later, applied to the brief written from a reviewed specification.
- [Implementer briefs: separate "you may touch" from "the code does"](implementer-briefs-and-agent-liveness.md).
- [A chat connector follows the signed-in AI account](connector-follows-the-ai-login.md): here, the same holds for pages hosted under the AI account.
- [Delegated implementation: check the brief against the code first](delegated-implementation-checks.md).

New here: the fresh reviewer's checklist questions for a brief (step 1), the short delta pass after brief fixes, and the rule for an accepted test that contradicts the specification (step 2).

## What happened
- **A brief review before launch caught a blocker.** The brief for one increment was written from an already-reviewed specification. Before the coding agent was started, a fresh reviewer read the brief against the specification and the accepted code. It found:
  - one blocker: the new step had to write three output files, but the specification's fixed list of allowed output locations had no place for them, so the agent would have had to stop mid-task;
  - five major gaps: missing journal fields that a later step needed, an underspecified test double that could have run untrusted code, a limit placed in a file the brief did not allow the agent to touch, undefined collection steps, and no real resource-limit test.

  The fixes went into the specification and the brief. A short second pass found one more gap: the brief did not say *when* the new output folder is created, and the wrong order would block a crash retry the specification allows.
- **An accepted test contradicted the binding specification.** An earlier increment's accepted test expected a two-hour cap on verification runs; the specification says thirty minutes. The coding agent stopped instead of choosing. The operator decided: the one assertion may be tightened to the specification value. The general rule for the rest of the task was that an accepted test may be tightened to the specification, never loosened or deleted.
- **A stop command matched its own shell.** While pausing work for a host shutdown, a reviewer's long-running test process was stopped with a pattern match on full command lines followed by a kill, in one shell command. The pattern also matched that shell's own command line, so the command killed itself before it could verify anything. A second, careful check showed nothing was left running and nothing was harmed. An earlier review had recorded never killing by pattern, and an earlier slip with the same self-matching pattern had already been recorded; the practice was skipped during the pause.
- **A hosted page followed the AI login.** A status page published earlier under one AI account could not be found after the session ran under another account. It was not recreated under the other account: hosted pages follow the login, and a new one under another account needs the owner's approval.

## How to apply
1. **Review the brief, not only the specification, before launching a coding agent.** Give a fresh reviewer the brief, the specification and the accepted code. Ask whether every required output has a legal place, whether every value a later step needs is recorded, whether every limit sits in a file the agent may touch, and whether the test double can execute anything. After fixes, run one short delta pass: fixes create new ordering questions.
2. **Tell the agent what to do when an accepted test contradicts the specification:** stop and report it. The operator may allow tightening to the specification value; never loosening or deleting.
3. **Stop processes by id.** List candidates first, by exact process name or by parent id. Read the list, then signal those ids. Never kill by a full-command-line pattern in the same command that contains the pattern. Verify afterwards with a separate listing.
4. **Treat anything hosted under an AI account like a connector:** it follows the login. Check which account is active before publishing a project's records there.

## Limitations
One project, one increment, over about a week (December 2026). Steps 3 and 4 restate known practice that was skipped or overlooked, not new findings.
