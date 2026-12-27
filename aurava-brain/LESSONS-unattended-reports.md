# Lessons: unattended runs, reports and tests (2026-12-27)

- Save a report to disk before sending it. A sender that keeps a receipt per file name will not post that name
  again, even when the outcome is unknown. Retry under a new file name with the same title, so the server's title
  check still prevents duplicates.
- One unreadable saved file must not block the queue: set it aside and keep it.
- A stop signal during a send: hold it until the send ends, then obey it. Ignoring it keeps a stopped job running.
- Renew a one-time sign-in token outside contained runs, under one exclusive lock.
- Tests must fail on any attempt to reach the network or a real sign-in. A check inside the test process is a
  tripwire, not a boundary.
