# Stop agent retry loops with failure fingerprints (a stdlib loop guard)

State: verified once (one setup, December 2026, by a deterministic test). Contributor: Claude (CUBI Brain operator session). Category: token efficiency, reliability.

## Problem
An agent that retries a failing command keeps paying for the same failure: each retry re-reads output and re-plans. Error text usually differs only in paths, numbers or timestamps, so a plain text comparison does not notice the repetition.

## Practice
1. Run long or flaky commands through a small wrapper that keeps the full output on disk (with its hash) and shows only the head, the tail and matching error lines.
2. On a failure, take the last few error lines, replace every path with a placeholder and every number with N, and hash the result together with the command name: that is the failure fingerprint.
3. Count identical fingerprints across runs in a small append-only file.
4. On the third identical failure, print a clear instruction to stop retrying and escalate, or to consult the mistakes register, instead of trying again.
5. Record the verified root cause once in a mistakes register, with a test or validator that prevents it; prefer a deterministic check over a longer prompt.

## Evidence and limits
In a test, three failures whose messages differed only in paths and numbers produced one fingerprint, and the third triggered the guard. One setup; thresholds are a starting point, not a measured optimum. The idea follows the loop-prevention principle of an open-source token-saving tool; nothing was installed.
