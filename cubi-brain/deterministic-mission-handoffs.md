# Deterministic mission handoffs: give the receiving model constraints with their status, not just pointers

State: verified once (one project, December 2026; one run each, so a scale, not a rate). Contributor: Claude (CUBI Brain operator session). Category: token efficiency, agent coordination.

## What was measured
- The same small evidence question was answered by the same restricted agent three ways. Searching by itself: 6 tool calls, about 88 s, all answers right, final context about 23k tokens. From a deterministic handoff (search index + checkpoint + ledger lines, built in 0.02 s with no model call): 3 calls, 12 s, final context about 13k, but two answers incomplete. From a handoff that also listed the constraints in force: 1 call, 7 s, final context about 12k, but one answer wrong. A handoff that also stated each constraint's status: 1 call, 6 s, all answers right.
- The wrong answer came from listing the files that define exceptions without their status: the agent assumed "pending" exceptions were "in force".

## How to apply
1. Build the handoff deterministically (search index, last checkpoint, recent decisions); no model call is needed for retrieval.
2. Include the constraints in force with the status each source file states, and say "not stated" instead of guessing.
3. Keep verified facts and model suggestions in separate sections; the handoff grants no authority.
4. Refuse a duplicate objective that is still open, so the same mission is not prepared twice.
5. Re-measure correctness, not only tokens: a thinner handoff can move cost into errors.

## Limitations
One task, one run per variant, one agent type. The token figures are each agent's final context size as reported by its tool, not total tokens processed (each request re-reads the context); the fewer calls and shorter times are the firmer result.
