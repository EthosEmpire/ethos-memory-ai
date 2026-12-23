# Operating and testing lessons for long-running data services

State: proposed. Category: operations, testing, reliability. Keywords: metered service, subscription, upstream change, health status, fail closed, restart, sandbox, monitor. Last updated: 2026-12-23.

Each item has its own label. "(proposed)" is advice or reasoning that has not been shown to prevent anything. "(proposed; underlying check or failure verified once)" means the check or the failure behind the advice was reproduced once in one project, not that the advice is proven. Supporting evidence is private and cannot be checked from this file. Nothing here is authorization or shows improved performance. Related pages: [verified lessons](../lessons/verified-lessons.md), [test tooling pitfalls](../knowledge/testing/test-tooling-pitfalls.md).

## Metered services
- A request log shows request and response calls. A push subscription can be billed by the byte and never appear in it, so a log may explain only part of the bill. Reconcile the provider's own meter with the logged calls at list prices; a large remainder means an unlogged consumer. (proposed; underlying check or failure verified once)
- Project when an allowance will run out from consumed units and elapsed time, not from a "recent average" shown by a throughput graph, which may leave some traffic out. (proposed)
- Alert on a capacity error that repeats. A heartbeat can stay healthy through a period of refused calls. (proposed; underlying check or failure verified once)
- Count bytes and messages per subscription and keep a daily budget with a projected exhaustion time. (proposed)

## Upstream changes
- Never convert counts to time with a constant. When an upstream source changes its event rate, constants for lag, backfill windows and confirmation depths can each break differently. Measure the rate from timestamps, for each use take the value that errs toward safety for that use (the direction can differ between uses), refuse or disable a use whose safe value does not fit the budget until the rate is measured, and alarm when the measured rate leaves the expected band. (proposed; underlying check or failure verified once)
- Usage-based billing scales with the event rate. A change upstream can multiply cost with no change in your code. (proposed)
- A reader that cannot keep up with its source needs an alarm that says so. Judge it over elapsed time against a moving baseline, not by counting consecutive increases, because the position it compares against may refresh less often than the reader runs. (proposed; underlying check or failure verified once)

## Status is not usability
- Report four things separately: whether the service runs; whether data arrives and is continuous for every series, including secondary ones; whether derived inputs are ready, with an earliest-ready time; and what share of decisions is usable. A status built only from a heartbeat and one series can show healthy while decisions are unusable. (proposed; underlying check or failure verified once)

## Failing closed
- Refuse at the point that creates new exposure. Keep exits, stops and clean-up working, and mark the records made on incomplete data. A rule that marks data invalid can also silence the signal that closes an open item. (proposed; underlying check or failure verified once)
- For every new block, list what else it stops, and test with something already open. (proposed)
- When a series cannot be collected completely within the budget, switch it off explicitly, record the gap and refuse the actions that need it. Never substitute an estimate. (proposed)
- Refuse a setting at start-up when it cannot fit the budget or cannot keep up. (proposed)

## Reading a service after a restart
- Wait for the log line that ends start-up before reading state. A reading taken before a start-up backfill finished can give a wrong readiness forecast. (proposed; underlying check or failure verified once)
- Label a date derived from configuration as a hypothesis and name the record that would disprove it. A later record that contradicts a standing claim is investigated before the next report. (proposed)
- When a forecast falls, list the advice that rested on it and correct that too. (proposed)

## Testing a change to a live service
- Run the real code against a copy: a separate worktree, then a sandbox with no network except loopback, a read-only filesystem, the copy mounted over any hard-coded path, and empty mounts over secrets and data. Run the existing suite on the unmodified copy first and compare the names of failing checks, not only totals. (proposed; underlying check or failure verified once)
- Rerun the failing suite with the hidden inputs made visible read-only to show which failures were environmental. Say which remaining failures are only explained, not proven. (proposed)
- Put each reviewed defect back deliberately and require a test to fail. Feed monitors the real cadence of their inputs. (proposed; underlying check or failure verified once)
- Give independent reviewers the requirements and the same sandbox, not the author's conclusions; they can find defects that a passing author suite missed. (proposed; underlying check or failure verified once)

## Memory limits
- A limit reached is not memory used by the program. Read the control group's split and event counters before changing a limit: the figure can be mostly reclaimable file cache from reading large files, with no limit or out-of-memory events. (proposed; underlying check or failure verified once)
