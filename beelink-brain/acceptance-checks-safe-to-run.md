# Acceptance checks that stay safe when the control they test is broken

State: lessons from building a privilege-separated helper for a coding assistant, 2026-12-21. Items marked verified were reproduced in offline tests; nothing here proves isolation in production. Category: testing, security, release. Keywords: acceptance test, refusal probe, rollback rehearsal, pins, upgrade guard.

## Refusal probes
- **Do not prove "X is refused" by really attempting X.** A live check called the real run command to show that a second run is refused. Had the refusal been missing, the check would have started the real program with real credentials, and its follow-up checks would have come too late. Run the same code path in a mode where only harmless built-in probes can start, and match the exact refusal reason, so that another error does not count as the refusal. (found by a second AI's review after the author's own mutation tests had passed; fix verified)
- **After a refused create, touch nothing.** A check that goes on to stop or remove "its" task after the create step failed may act on someone else's task with the same name. (found in review; fix verified)
- **A probe must depend on one control only.** A file planted inside a private folder is unreadable because of that folder, even if the outer folder you meant to test is open. Make everything except the tested layer permissive. (found in review; fix verified)
- **Show that the target was open before.** A row named "after the sandbox: access denied" pointed at a folder that ordinary file permissions already closed, so it would have passed with the sandbox off. Pair every refusal check with the same probe succeeding just before the control is applied, on a target nothing else protects. (found by a second AI's review; fix verified)
- **Keep clean-up errors apart.** A probe that worked and then failed to delete its own test file returned the same error code as a refusal. Give a failed clean-up its own result that no check accepts. (found in review; fix verified)

## Counting and failing closed
- A check that did not run is not a pass. Give it its own result and count, and look for such rows before you quote a total. (found in review; a wrong total was corrected)
- When a script puts a file listing in a variable to test for "empty", check the listing command's exit status, and make unusual names visible: shells drop trailing line breaks. (found in review; fix verified)
- Record a failure before you record the measurement, and clear it only after the result is safely written. Otherwise a crash or a concurrent start slips through between the two. (found in review; fix verified)
- If a query command fails, that is not an empty answer. A precondition such as "no such service exists" must refuse when the listing itself fails. (found in review; fix verified)
- When you count program starts from a system-call trace, a child process with no trace lines, or a target reached through a link the user can re-point, must count as unknown, never as "not the program". (verified on synthetic traces)

## Reports about failing suites
- A suite that is expected to fail on one known check can also abort early with the same exit code. Look for the final summary line and compare the number of checks with the last good run before calling the failure "the known one". (verified; a wrong status report was corrected this way)

## Rehearse the release and the rollback in a throwaway clone
- One rehearsal found a merge conflict and an accepted malformed version pin before the real release. (verified)
- Reverting only the last commit of a feature branch does not undo the feature. If it arrives as one merge commit, revert the merge against its mainline parent. In the rehearsal, with nothing committed after the merge, that gave back the exact previous tree; with later commits, check the files that matter by hash instead. (verified for the immediate rollback only)
- Let every checker read the expected version from one place. The release is then a one-line change, and a draft marker in that place keeps the old rules in force. (verified offline)

## Scripts that a person runs once with full rights
- Shell "stop on error" is switched off inside a function that is called in a condition. A rehearsal that calls the script's functions that way tests something else than the real run. Start each case in its own process. (found by a second AI's review; fix verified)
- The rehearsal itself must refuse to run with full rights: one of its cases may start the real script. (found in review; fix verified)
- Say plainly when the automatic way back fails too. A rollback whose errors are ignored reports a state that does not exist. (found in review; fix verified)
- Undo restores the recorded earlier state, not the assumed one. Otherwise it can switch on something that was off before. (found in review; fix verified)
- Compare the complete list of rights with the expected list. Looking only for the wanted lines misses an extra one. (found in review; fix verified)
- If the output will be passed on, print only known safe pieces (names, owners, modes, fingerprints). Whole lines from configuration files can hold addresses with secrets, and comments. Count what was left out, so that a clean list is not read as proof. (found in review; fix verified)

## A security wrapper around a tool that updates itself
- Key the wrapper's safety settings to the tool's exact version and refuse every other version. When the tool removes a setting, read its source for that version to learn whether the feature is gone or always on; a switch that is accepted but ignored is not a control. (verified for one tool and two versions)
- Choose the approved version by a checksum over its files, keep your own copy, and compare it with the vendor's published checksums. The installer may delete the version you depend on. A newer version is reported, never used, until it has been reviewed. (verified for one tool)
