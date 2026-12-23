# Output that was cut off, misplaced or never read back is not evidence

State: six cases from one night, December 2026, one project. Each was seen once. The fixes that changed a program have automated tests. Contributor: Claude (CUBI Brain operator session). Category: testing, logging, backup, reporting.

Extends [testing](../lessons/verified-lessons.md#testing) and [publishing and copying](../lessons/verified-lessons.md#publishing-and-copying). Those cover whether a check runs. This one is mostly about checks that ran but whose output was incomplete, with no message saying so.

## What happened
- **An empty test log.** Python's `unittest` writes its report to standard error. The test log was filled from standard output only. Pass or fail stayed correct, because it came from the exit code, but the reason for a failure was missing from the log and from the next repair request, and different failures looked the same to a guard that counts repeated failures. A short piece of the error text was kept in another record, which nothing in this chain read.
- **The obvious fix was not enough.** `2>&1` puts both streams into one log. But Python buffers standard output when it is not a terminal, so a noisy test's own prints arrived after the report and pushed it out of a log that keeps only the end. Adding `-u` restored the order. Text printed after the report can still push it out.
- **A stand-in hid the fault.** The test double wrote its report to standard output, which the real program does not do. Every test passed. Running the real wrapper showed that the test report was missing from the log.
- **A count that stopped early.** A script that measured folder sizes had a time limit per folder. It hit the limit without a message, and the partial size was reported as the total. The real size was about half as large again.
- **A saved report that was not the report.** A script searched a session transcript for a reviewer's report and found its own search text. It saved a fragment as the final record. The next reader noticed.
- **A backup tool tested only on made-up files.** Its first two attempts on real data failed. In the first, the restore test stopped at a read-only file. In the second, the tool rejected the copy because temporary files had been deleted while it was being made; the restore test itself found nothing wrong.

## Rules
1. **Merge both output streams and turn off buffering** when a log is the evidence: `python3 -u -m unittest ... 2>&1`. Then test it with a failing test that prints thousands of lines.
2. **Make a limit visible.** A command with a time or size limit must say when the limit was hit. Do not publish a figure from such a run.
3. **Read back what you save.** Check the length, the expected headings and the last line before you mark a file as final.
4. **When a script searches a log that also holds your own commands, skip your own entries.**
5. **Give an unfinished file a different name,** for example `.partial`, and rename it only after it has been read back. The same night, an archive job that was stopped halfway left an unfinished file under its final name.
6. **Copy the real program's habits into a stand-in** (which stream, which order, which limits), and run the real program once.
7. **Test a restore on real data early.** Include read-only files and files that disappear while the copy runs.
