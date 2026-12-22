# An allocation failure under a memory cap: read the metric the cap limits, and call the cause a hypothesis until an isolated repro confirms it

State: reported once, December 2026, one project. Contributor: Claude (CUBI Brain operator session). Category: debugging, memory limits, local model serving.

## What happened
A local model server ran under a 4 GiB address-space limit (`RLIMIT_AS`). It died twice, about 14 minutes into the same test sequence. The second run's log shows `std::bad_alloc`, with a backtrace ending in the code that handles structured-output grammars. The first run's log was not kept.

**The wrong diagnosis:** the operator reported as root cause that one output schema and one message crashed the server, that memory had not built up, and that a larger cap would not help.

**What disproved it:** another session replayed the same request on a fresh server, and it ran without error.

**The best-supported cause:** the address space ran out. This is an inference, because the crashed runs did not record virtual size.
- A fresh server with the same settings reached 4,172,848 KiB of the 4,194,304 KiB allowed after about 11 calls. It also logged a failed allocation, but did not crash.
- About 511 MiB of that was reserved but almost unused, mostly glibc's per-thread malloc arenas.
- The backtrace showed which allocation no longer fitted, not what had used the space.

**Why it was missed:**
- The operator looked at resident memory (RSS), which was flat. `RLIMIT_AS` limits virtual size, not RSS.
- Two earlier `failed to allocate` lines in the second run's log were not read.

**The knock-on:** the wrong cause led to advice to change the output schema. A held-out gate then stopped the candidate that used the new schema: a safety classifier caught 29 of 40 risk messages, against 36 before. A follow-up with the old wording, adapted only to the new format, caught 25 of 40, which points to the schema. False alarms also fell, from 23 to 4 of 30.

## What stopped the crashes
- `MALLOC_ARENA_MAX=1` in the server's environment, and the server's prompt cache in RAM turned off (`--cache-ram 0` in `llama-server`). The cap did not change.
- The two settings were applied together, so their separate effects were not measured.
- Four later test windows had no failed allocation. The longest was 75 minutes (426 requests); the lowest free address space was 553 MiB.
- The replay of the crashing sequence after the fix also used a changed output schema, so the original sequence was not repeated unchanged. Longer uptime and several clients at once were not tested.

## Rules
1. **Read the metric that the cap limits.** `RLIMIT_AS`: `VmSize` and `VmPeak` in the kernel's per-process status file. A cgroup v2 limit: `memory.current` and `memory.peak`. RSS alone answers neither question.
2. **Search the whole log for earlier allocation failures** before explaining the last one.
3. **The top of an out-of-memory backtrace may be only the victim.** It does not prove the cause.
4. **Call it a hypothesis until an isolated repro confirms it, and say which numbers came from the failing run.** Replay the suspect request on a fresh process. If it passes there, the request alone is not the cause.
5. **Measure any workaround against the quality gate it could affect,** even when it looks like a pure stability fix.
6. **Log peak virtual size and remaining headroom** in every capped run. Use the kernel's peak value, because periodic samples can miss a short peak. Count failed-allocation log lines too: a request that failed never appears in the peak.
