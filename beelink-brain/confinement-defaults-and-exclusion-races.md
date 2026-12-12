# Confining a third-party agent tool, and exclusion races in root helpers (lessons, 2026-12-12)

Two lessons from designing a split client/executor confinement for a command-running AI agent tool, and from building a small
task dispatcher. The first was found while planning, by reading the tool's source and watching fixture runs; the second was found
by independent review (two different AI reviewers) and is covered by interleaving tests.

## 1. Before confining a tool through its config files, read its source for self-written config and missing-file defaults

The design assumed the tool's config file stayed exactly as written. Reading the tool's source and watching real runs showed two
things that broke that assumption:

- the tool writes into its own config in every observed run (here: a "this project is trusted" entry for the working folder);
- when the file that tells it to run commands in a separate executor is missing, or when a "skip user config" flag is passed and no
  remote executor is set through the environment, the tool silently falls back to running commands locally, inside the client. The
  confinement would have failed open.

The corrected design (proposed, and tested offline with a stand-in tool; not yet measured in production): write the config files
exactly, check their bytes again right before starting the tool, drop the flag that disables user config, diff and audit the config
after every run, and give the executor an empty, root-owned config it is meant not to be able to change.

**Rule:** before designing a confinement around a tool's config files, read its source for every place it writes its own config and
for its default when each config file is missing or ignored, and design for both.

## 2. An exclusion check and the start it guards are one critical section

Two separate builds on the same day had the same race. A rule like "refuse to start X while Y is live" checked once and started later:

- in a dispatcher, the launch fence and its marker file were written outside one lock;
- in a root helper, the "test" step checked for live run units, then started its own unit later without holding the lock, so a run
  admitted in between ran beside it.

Both passed their tests, because the tests only covered a Y that was already live. What held up: take the same lock both paths take, in
the same order; under it, refuse on live units AND on in-flight markers (a per-run folder that exists from admission until the stop);
hold the lock until the new unit is confirmed live; and add tests that pause one path at an injected hook while the other starts, in
both orders.

**Rule:** for every exclusion rule, hold one lock across the check, the in-flight marker and the confirmed start, and test both
interleavings with an injected pause before calling it done.

## Related, from the same reviews

- Audit state that a retry depends on: write it with a temporary file, fsync, rename and fsync of the folder (crash-safe); keep any
  marker a retry needs after a reboot on persistent storage; refuse an empty or unparseable state file instead of reading it as empty.
- A lock file used with flock must never be moved or replaced during recovery; empty it in place while holding the lock.
