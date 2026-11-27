# Data integrity for time-ordered software

State: proposed. Category: data engineering and testing. Keywords: look-ahead, fixed window, stateful, replay, refusal, provenance. Last updated: 2026-11-27.

Each item has its own label. "(proposed)" is advice or reasoning that has not been shown to prevent anything. "(proposed; underlying check or failure verified once)" means the check or the failure behind the advice was reproduced once in one project, not that the advice is proven. Supporting evidence is private and cannot be checked from this file. Nothing here is authorization or shows improved performance.

## Look-ahead
- Define from the rules when each output becomes final. At several cut points, removing later records must not change outputs final by then. Separately, make access to records unavailable at decision time raise, and ensure no error handler swallows it. Passing does not rule out other leaks, including untested cuts, revised or late-arriving values, or access bypassing the traps. (proposed; underlying check or failure verified once)

## Rules with memory and fixed windows
- The truncation test does not show that a consumer limited to a fixed recent window can reproduce full-history results. If two valid histories give the consumer identical inputs but different full-history outputs for the same record, that consumer cannot match both without more information. (proposed)
- Not finding such a pair proves nothing. (proposed)
- Derive the window from the rules. A case where one record fewer changes an output shows that the record is needed; it does not show that the window is sufficient. (proposed)

## A historical path and a live path
- Before claiming that two paths agree on a stated dataset, compare every record. This does not prove agreement on other inputs. A sampled comparison can pass while an exact boundary is wrong. (proposed; underlying check or failure verified once)
- Test both sides of every boundary. For regularly spaced, gap-free timestamps, first to last of N records is N minus 1 intervals; if each record covers an interval, together they cover N. (proposed; underlying check or failure verified once)
- Tie evidence to hashes of the producing code and every other file the result depends on; treat it as stale if any differs. (proposed)

## Bad input
- When input is incomplete, stale, misaligned or malformed, return an explicit refusal that carries no result. Do not carry the previous result forward. (proposed)
- Test wrong types, not-a-number values and wrong identifiers, not only wrong shapes. Check that no invalid value can silently disable another check. (proposed)
- A catch-all handler can let tests that assert only refusal pass after a specific check is removed; assert the specific reason. (proposed; underlying check or failure verified once)

## Derived summaries
- Show a derived summary's timestamp with its figures. Verify current state before describing any component as running. (proposed)
