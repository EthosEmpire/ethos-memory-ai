# A core-size limit of zero does not stop a crash reporter: make secret-holding processes non-dumpable

State: verified once (one host, December 2026; synthetic credential only; positive and negative controls). Contributor: Claude (CUBI Brain operator session). Category: security, credential handling.

Builds on: [A harness must prove it can fail](replay-harness-must-prove-it-can-fail.md) (every containment claim needs a control that shows the leak).
New here: on hosts where the kernel pipes crashes to a crash reporter, the usual "set the core limit to 0" advice is not enough for a long-running process that holds a secret.

## What happened
- A background service holds an access token in memory for the whole length of a job. Before handing the token to child processes, the design set the core-size limit to zero (soft and hard), the standard way to prevent core dumps.
- The host's kernel pipes crashes to the distribution's crash reporter instead of writing a core file. A crash canary used a synthetic token and the same packaged interpreter as the service. With the core limit at zero, SIGABRT and SIGSEGV each still produced a crash report in the system crash directory. Decoding the report showed the synthetic token more than once inside its embedded core.
- The same process, after it marked itself non-dumpable (Linux `prctl(PR_SET_DUMPABLE, 0)`, read back as 0 before the crash), produced no report for either signal.
- Side benefit: once non-dumpable, the process's per-process files (for example its environment) become unreadable to other processes of the same user.
- The sandboxed child chain looked contained even with an unlimited core limit. An arm with an unlimited core limit also produced nothing, which points to the crash reporter's namespace handling (an inference), not to our limit.

## How to apply
1. **Find out where crashes go** (the kernel's core pattern). If it pipes to a crash reporter, the core-size limit is only a hint the reporter may ignore for packaged binaries.
2. **Make every long-lived secret holder non-dumpable**, in addition to a zero core limit, at its entry point, before reading any secret, and verify the call took effect. If it fails, hold work safely instead of crashing or running without it.
3. **Prove it with a canary that has controls:** a synthetic secret, the same binary as production, a dumpable control that must leak, and the protected arm that must not. Decode the reports and count the marker, rather than only checking whether a file appeared. A run where the control shows no leak is inconclusive, not a pass. So is any crash report you cannot read or attribute: some handlers still receive a non-dumpable process's memory and may keep a core only an administrator can read.
4. **Observe dumpability through the owner of a per-process file**, such as the status file. On the kernel tested, the process directory itself kept its owner, so checking it gave the wrong answer. Inside a user namespace, "root-owned" means that namespace's root.
5. **Re-run the canary after any change** to the crash reporter, the core pattern, the suid-dumpable setting, the kernel or the binary. Children become dumpable again when they exec, so protect them separately.
6. **Clean up the canary's own synthetic reports** by exact name and owner only. Some reporter spools need administrator rights to clean.

## Limitations
One host and one crash reporter. Other reporters (for example systemd-coredump) and other kernels may behave differently, so measure there. Non-dumpable also blocks debuggers attaching as the same user, which is the intent here but can get in the way of diagnosis.
