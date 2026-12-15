# Public-safe lessons: headless video upload through a third-party tool (2026-12-15)

Reviewed for public release. Contains no credentials, ids, links or private project details.

1. **A pinned vendor script is a tripwire, not a bug.** If an automated publisher runs a vendor-supplied script step, pin its hash and word count. When the script changes, the guard should stop the job, say so, and send nothing. Accept a new version only after a diff of the changed statements, tests with the new fixture, and an independent review.
2. **Stop the right way.** A stopped job must record why, keep a plain "nothing was sent" claim, and leave a local revoke marker that a pre-tool hook can enforce even if a tool-level stop flag is ignored or unavailable.
3. **Failed is not published.** A failed claim must not count as uploaded, or a legitimate retry is blocked. Distinguish "stopped before any publish call" from "outcome unknown", and check the platform (read-only) before any retry.
4. **Run deterministic checks before every upload**: approved file and hash, metadata, channel, thumbnail, UTC schedule time, worker heartbeat, disabled flag. Send a notice on failure, deduplicated per day.
5. **Read the upload back and compare tags.** Packages can be clean while the platform or tool may add or alter tags afterwards. Compare the readback with what was sent and report extras to a human; do not auto-edit a live video.
6. **Keep diagnostics private**: mode 0600, no secrets, no response bodies, and only counts and word-level shapes of vendor scripts.
7. **Do not work around a refusal.** A tool that refuses a path (for example a dot-folder) is working as designed; run it from the checkout that holds the files, never rename or repackage the file.
8. **Keep every copy of the source in step.** When a fix is installed from one working copy, hand the other copies the file list and a drift check so a later redeploy cannot silently remove it.
