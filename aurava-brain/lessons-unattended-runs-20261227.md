# Lessons: unattended runs (2026-12-27)

| Date | What went wrong or was slow | Cause | Rule for next time |
|---|---|---|---|
| 12-27 | Unattended Codex died with a spent token | one file bind-mounted: a program that saves by rename cannot replace a mount point | Mount a folder, or renew outside the run; rehearse the save with a stand-in server |
| 12-27 | Test runs renewed the owner's real sign-in | a new call was added to a path the old tests already ran, and nothing replaced it | When a tested path gains a call that uses a real credential or service, stub it in the test module itself and run the suites once with that resource locked |
| 12-27 | A report sent once could be lost, and a retry under the same name was never posted | the sender keeps a receipt per file name, also when the outcome is unknown | Save a message before sending; retry under a new file name with the same title; put an unreadable saved copy aside instead of stopping at it |
| 12-27 | Three review rounds in a row failed on one new standby service | its working copy and notes are writable by any program of the same user, so each check added could be got around another way | Before building, write down who can write each input (copy, history folder, notes); trust needs a separate owner of the files, not more checks; after three failed rounds ask for a design decision |
