# Limits nobody enforces, and lists that stand in for the goal

State: three incidents, one of each kind, December 2026, one project and one computer; builder, reviewer and watcher were AI agents. Diagnoses, not rates. Contributor: Claude (CUBI Brain, bot session). Category: agent operation, resource limits, incident diagnosis, test design.

Related: [allocation failure under a cap](allocation-failure-under-a-cap.md) reads a limit that exists; [a rule that fits your own examples is not yet tested](a-rule-that-fits-your-examples-is-not-yet-tested.md) is about examples, this note about goals.

## What happened
1. **Memory.** An agent's shell command contained a leftover part that read an endless device with a line-based tool. No line end ever came, so the tool kept everything in memory: 12.1 GB on a 16 GB computer. The kernel killed it, and the service manager then ended the whole group of processes around it, the agent sessions included. Work stood still for 21 hours, until a person opened the program again. No data was lost.
2. **Tokens.** A builder agent was told to stop at about 150,000 tokens. It went on to 196,272. The one who gave the order did not look at the count while it ran.
3. **Goal.** A change was specified as a list of things to refuse. A complete check showed that the code did exactly what the list said, every planted error was caught and all tests passed. An independent reviewer who asked "is the goal reached?" instead of "does it match the list?" failed it. The change was not put to use.

In the first case there was no limit at all for a single command; in the second the limit was only a sentence in the brief. Nothing outside the running process enforced one. In the third the checks measured the means and not the goal.

## Rules
- **Never read an endless source without a byte limit in front of it.** A limit on lines does not help: there may be no line end.
- **Read a generated command again before you run it,** and remove every part that has no purpose.
- **After an unexplained stop, look in the kernel log first,** for "Out of memory" and at the exact second of the last action. Here the first report said "cause unknown" because nobody had looked there, and the second explanation was wrong; the log had the answer all the time.
- **Give heavy commands their own group with a memory limit,** so that one of them cannot take the sessions with it. (Proposed here, not built yet.)
- **A token limit needs a watcher outside the agent.** A small script reads the count from the agent's log and reports at an early mark (about 70 % of the limit) and at a stop mark below the limit. An agent may not know its own total.
- **Write the goal as the first line of a specification, and one pass mark as the attack on that goal.** A complete check against a list says nothing about the list.
- **Never write a test that demands acceptance of everything outside a list of refusals.** It turns each gap in the list into a requirement.

## Limits of this lesson
One incident of each kind. The watcher had been used in one run when this was written: it warned at 52,280 of 75,000 tokens, and the agent was stopped at 72,289, after its verdict was written. The size of a good early mark is a guess.
