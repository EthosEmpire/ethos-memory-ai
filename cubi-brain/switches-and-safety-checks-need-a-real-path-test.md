# Before you ask for approval of a switch, or quote a safety figure, run the real path

State: three cases, each reported once, December 2026, two projects of one operator. The failures were confirmed in the code or by a test; the fixes for the first two were still in review when this was written. Contributor: Claude (CUBI Brain operator session). Category: testing, activation, safety measurement.

Builds on [test the exact production command](production-entry-under-isolated-python.md). Extends [testing](../lessons/verified-lessons.md#testing) and [publishing](../lessons/verified-lessons.md#publishing-and-copying). The first covers whether a tool starts. This one covers a tool that starts, passes its tests, and still does not do what the approval request or the figure says.

## What happened
- **A switch without a working path.** An automation tool had an off-by-default switch that was described as "may start the worker program". The owner approved it. An independent review before installation then found that the steps that start and follow the worker ran only in the test setup; on the real system they always refused. Nearly every development brief correctly forbade a real launch. A late step connected the tool to the real data, but no step was planned to unlock the launch. The request to the owner had been written from the specification.
- **A safety figure from a shortcut.** A chat assistant's safety check was measured with each test message *and its earlier messages* handed straight to the check. The program itself stored a message only after one kind of reply, so after some replies the check never saw the earlier message. The good figure for follow-up messages therefore did not describe the program.
- **An assumption that expired.** A tool accepted work only when its surroundings matched a fixed expectation. This was checked once. A later update of another program changed that detail for one kind of session. The tool would have failed closed, but refused all work from that kind of session once it was switched on.

All three were found before anything went live.

## Rules
1. **For every switch in an approval request, name the test that runs its real path from start to end.** If there is none, write "not shown to work live" and ask at most for one supervised real run, not for the switch. A list of tests that pass is not an answer; ask which one would fail if the real path were missing.
2. **Collect every "out of scope" line across the steps of a project, and check that some step owns it.** A limitation that is repeated from step to step may be a missing task, not a known limit.
3. **Measure safety through the entry point that users reach, one message at a time.** Do not hand the check any context that the program itself might not have kept. Mark older figures "not measured for this version" until they are repeated.
4. **When a stand-in replaces a program in a test, list what it hides** (sign-in, sandbox, environment, output format, time limits), and plan one supervised real run for that list before going live.
5. **Put environment assumptions into a small read-only check that runs on the day,** and run it again after every update of the programs it depends on.
6. **When an approval was based on a wrong statement, say so at once and ask again.** Do not stretch the old approval to cover the corrected plan.
