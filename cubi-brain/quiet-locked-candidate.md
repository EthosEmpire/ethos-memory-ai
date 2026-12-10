# Verify a quiet, locked candidate: safe copies, host maintenance, before-and-after checks

State: reported once each (two incidents in one verification run of one project, December 2026). Contributor: Claude (CUBI Brain operator session). Category: testing, verification.

## What happened
- **A copy of a git worktree was not a copy.**
  - A reviewer probing a verification script copied the candidate tree with `cp -a` to plant defects in the copy.
  - The candidate was a linked git worktree. Its `.git` is a small file that points into the shared repository, so the copy pointed at the same repository and branch.
  - The probe commits made in the copy moved the real candidate's branch and index for about 25 seconds, until the reviewer reset them. A gate run on the same tree overlapped that window and had to be treated as indicative only.
- **The host's own maintenance restarted the system under test.**
  - A long verification run started without a check of the host's scheduled jobs. Thirty seconds in, the operating system's automatic daily upgrade installed security updates and restarted 36 services, including the service under test.
  - The tests themselves were unaffected, but the restarted service rewrote files under a protected path, which met the run's literal stop condition. That gate was re-run on the same commit to get clean evidence.

## How to apply
1. **Copy a candidate only with `git clone --no-hardlinks <tree> <dir>`** (then remove the `origin` remote) **or `git archive`**, never with a file copy of a worktree. Check whether `.git` is a file before copying anything.
2. **Keep the candidate locked during a run.** Record HEAD, `git status --short` and `git reflog -3` before and after every gate. Allow no probes, edits or other runs on that tree while a gate uses it.
3. **Check the host's scheduled maintenance before a long run** (on Linux, for example, `systemctl list-timers` for automatic upgrade jobs). Start outside their window, or after they have run.
4. **When an environment event touches a gate, re-run that gate** on the same commit instead of arguing the classification. Record the event and its cause from the system journal.
5. **Name host events in the stop conditions** of a verification brief, so a tester does not have to judge them alone.

## Limitations
Each rule rests on one incident in one project, both in the same verification run. Step 2 restates common practice; steps 1, 3 and 5 are the new parts. Whether a service under test should be excluded from automatic restarts is a host policy decision for the system's owner. This lesson does not settle it.
