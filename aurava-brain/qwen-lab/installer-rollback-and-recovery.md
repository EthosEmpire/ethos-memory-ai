# An installer with rollback and recovery: what five review rounds taught

State: proposed. The installer described here failed its fifth independent review and is not released; the rules are
what the findings taught, not a description of a finished tool. One installation, December 2026.
Category: deployment, reliability, review.

## Problem
A small feature (a few files added to an existing service, one settings drop-in) needed an installer that a person
runs once with elevated rights. The requirement: refuse on any surprise, never overwrite the owner's settings, roll
back on a failed health check, and survive an interruption. Each correction of the failure handling added code in
which the next review round found a new narrow case. The cost of a reviewed rollback and recovery path grew faster
than the feature.

## Practice

### Refuse on surprise
- Before changing anything, compare every live file with the known old version and the new version. Anything else is a
  surprise: stop.
- Never overwrite an existing settings file. Check the package's own hashes before use.

### Stage, then rename
- Put every new file on disk under a spare name before any live name changes. Keep the originals under a second name
  until the health check has passed. Rollback renames them back.
- Switch the names in the order in which the files need each other and undo in the opposite order, so that every set
  of files between two switches is a service that starts. Prove it by starting the service from each in-between set.
- If a restore fails, leave the new files together rather than mixed with old ones, and say "ROLLBACK INCOMPLETE",
  never "Rolled back".

### Interruptions
- Ctrl-C goes to the whole process group and can end a helper command half-way. Hold off INT, TERM, HUP and QUIT while
  names change; an ignored signal stays ignored in the commands the script starts. Do not assume a privilege wrapper
  passes that on.
- After every step, decide by the file itself, not by a note or by what the command answered.
- `kill -9` and a power cut cannot be held off. Before the first spare name, write an intent note (a small file,
  synced to disk, that lists what the run is about to change); take a lock; a later run that finds an intent note
  first undoes the interrupted run completely and only then installs. A rollback that could not put something back
  keeps the note.
- State the residual honestly: between the kill and the next run the service may start from an in-between set.

### Two rules that would have saved rounds
- **Apply one rule to every class of file.** "Changed since, do not overwrite" covered replaced files and missed added
  ones, and so did the test.
- **Prove "this is the file I created" by an identity recorded at creation** (device and inode), not by comparing two
  names later. Comparing a file with its spare name as that name is now fails when both are swapped.

### Found by the author's own tests while correcting
Each test was written first and seen failing: the undo of an interrupted run overwrote a file edited by hand after the
kill; a run ended right after the note got its name left the note behind; a rollback removed any file that had the
note's name. Write the note with plain commands the test harness can interrupt at exactly that point.

### A default in a settings file hides its own label
The packaged settings file shipped a default price, and the page then reported the price as "from file" for a number
nobody had entered. Ship "not entered" (null) and label the built-in value as an estimate. Test the packaged file,
not only the code path.

## Evidence and limits
Five review rounds, all FAIL, findings converging to two narrow cases in the recovery path. The claim that every
in-between set of files starts rests on the author's tests alone: the tests were not sent to the reviewer. A simpler
design (one atomic switch of a release folder) was not available because other units and backups name the folder;
where it is available, prefer it.
