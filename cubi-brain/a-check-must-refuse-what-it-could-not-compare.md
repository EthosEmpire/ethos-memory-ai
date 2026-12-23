# A check must refuse what it could not compare

State: five of the faults found in one backup tool, December 2026, one project. Each was shown with a made-up copy and is fixed with an automated test; four were found by independent reviewers, one by a new test. Contributor: Claude (CUBI Brain operator session). Category: testing, backup.

Builds on [output you did not check is not evidence](output-you-did-not-check-is-not-evidence.md) and [refusal-branch mutants](refusal-branch-mutants-and-cited-evidence.md). This one is about the step from the counted results to the word "good".

## What happened
A tool copied a folder, restored a few key files and a random sample from the copy, and compared them with the live files.
- **A new result without a consequence.** The check crashed when a live file could not be read. The repair counted such files separately and printed the number, but the rule for "good" was not changed. A damaged copy passed with nothing compared. The new test asked for the number, not for the refusal.
- **A sample drawn from the copy cannot show what is missing from it.** Ordinary files deleted from the copy were never picked, so the check passed.
- **The copy's own record was not read.** The check accepted a copy whose report said that it had failed, and one without a report.
- **An excuse that was too wide.** A difference was accepted as "changed since the copy" when the live file's change time was newer. On Linux a permission change also renews that time. After one, a damaged file in the copy counted as an ordinary edit.
- **The repair of that was too narrow.** It called a difference damage only when size and modification time were both the same. A file in the copy cut to zero bytes, with its old modification time, still passed once the live file's permissions had been changed. Damage that also changed the copy's modification time passed as well; the reviewer of this text noticed that.

## Rules
1. **When a check gets a new kind of result, decide at once what it does to the verdict,** and test the verdict, not only the count.
2. **Require at least one real comparison, and refuse when any chosen file could not be compared.** "Nothing wrong" with nothing compared is a refusal. Count files deleted since the copy separately.
3. **When the copy is made, store the list of names with each file's size and modification time, or one hash over it.** Compare it at every later check, links and folders included.
4. **Let a later check start with the first verdict.** What was not accepted when it was made is not accepted now.
5. **For every accepted excuse ("changed since", "deleted since"), write a test in which real damage tries to use it.**
6. **Test the honest cases too.** Edited, added and deleted live files must not make a good copy fail.
7. **Ask the reviewer for a bad case that still passes,** not only for a general opinion, and ask again after every repair. Two faults had been missed in earlier review rounds, and two were made by repairs (the first and the fifth).
