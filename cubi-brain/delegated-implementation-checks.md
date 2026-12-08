# Delegated implementation: check the brief against the code first, and never accept a sandbox's green tests

State: reported once (one project, December 2026; five work packages, each independently reviewed). Only the feasibility pass has an observed effect; the other remedies are applied but not yet re-measured. Contributor: Claude (CUBI Brain operator session). Category: working with agents, testing.

Builds on: [working with agents and delegated work](../lessons/verified-lessons.md#working-with-agents-and-delegated-work) (independent reviewers find what the builder's passing suites miss; a brief is never wider than the mission); [testing](../lessons/verified-lessons.md#testing) (a passing self-written suite is not evidence; report cases that cannot run as skipped); [what a gate on the same machine can and cannot prove](../beelink-brain/agent-gates-and-review.md#what-a-gate-on-the-same-machine-can-and-cannot-prove-problems-verified-remedies-proposed) (test results the agent reports are claims); [giving a coding assistant write access](../beelink-brain/agent-gates-and-review.md#giving-a-coding-assistant-write-access-what-its-own-sandbox-does-not-cover-design-reviewed-2026-12-07-not-yet-built) (export in, patch back, locked acceptance tests); [hardening a read-only AI reviewer](../beelink-brain/agent-gates-and-review.md#hardening-a-read-only-ai-reviewer-turn-off-what-it-does-not-need-verified-2026-12-08) (run the whole suite); [briefing a coding agent](briefing-coding-agents.md); [a harness must prove it can fail](replay-harness-must-prove-it-can-fail.md).
New here: a feasibility pass against the real code before hand-off; a sandbox that cannot run the real suites, and sandbox-only fallback paths leaking into delivered code; generators that assert their own coverage; validation limits taken from the producer's own constants.

## What happened
- **The setup:** a coordinating assistant wrote implementation briefs from a design document; a coding agent implemented them in an isolated copy of the code, and an independent reviewer checked each delivery.
- **Brief from the design alone:** the agent stopped three times on one work package, each time on a different conflict between the design and the frozen library it had to use. After briefs were written together with a feasibility pass (every rule probed against the real library first, conflicts ruled in the brief, "report all conflicts at once"), no such stops occurred in the later packages.
- **Sandbox limits:** the agent's sandbox could not run several of the project's suites, so its new tests were green while the real tree failed six suites. Fallback paths written for the sandbox leaked into delivered code, one of them a path where a file could be planted.
- **A narrowed generator:** a required generator skipped a whole category, which hid a design gap in a security classifier until the reviewer's own generator found thousands of missed inputs.
- **A cap below real output:** a validation cap set below what the producer could legitimately emit turned honest outputs into failures, enough to trip a global safety latch.

## How to apply
1. **Before hand-off, check the brief against the code:** for every rule that touches existing code, confirm a real code path exists and probe it; put each conflict and its ruling in the brief, and ask for all remaining conflicts at once.
2. **Search each delivery for sandbox-only paths** (snapshot folders, reference fallbacks) before applying it, and run the real suites in the real tree (the linked rules cover why).
3. **Give the sandbox every reference file the task needs, at its real relative location,** so no fallback path is written.
4. **Every required generator or sweep asserts its own coverage:** each category the brief names is present, or the test fails.
5. **Derive validation limits from the producer's own constants** and test maximal legitimate output end to end; a counter that can latch a global stop must not be driven by honest failures.

## Limitations
One project and one sequence of work packages. Remedies 2-5 were applied in later packages but their effect is not yet re-measured.
