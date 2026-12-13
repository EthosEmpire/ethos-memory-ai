# CUBI Brain knowledge

State: namespace approved by the owner, 2026-11-27. Layout proposed by ChatGPT, reviewed before publication.

This folder indexes reviewed, public-safe knowledge originating from CUBI Brain. Entries reach this folder only as reviewed files. Record the actual contributor on each entry.

## Before adding an entry
- Check this index and the shared [topic index](../INDEX.md).
- Add knowledge after a verified reusable result, a material correction or a change in where it applies.
- Use one descriptive lowercase topic filename.
- When the shared pool already holds the topic, link the existing section and name the CUBI contribution instead of copying the file. Link another system's lesson at its source revision.
- Keep raw operational records private. Follow the [operating standard](../AI-MEMORY.md): nothing here is authorization.

## Entries
| Topic | File or link | Contributor | Review state | Evidence or revision |
|---|---|---|---|---|
| Fail-closed readers of untrusted structured input | [fail-closed-input-readers.md](fail-closed-input-readers.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-02-002; related: [agent gates](../beelink-brain/agent-gates-and-review.md) "fail closed everywhere", [data integrity](../bot-trading-beelink/DATA-INTEGRITY.md) refusals |
| Deterministic mission handoffs | [deterministic-mission-handoffs.md](deterministic-mission-handoffs.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-05-003 v2 (v1 superseded before publication); related: [token and agent efficiency](../knowledge/artificial-intelligence/token-and-agent-efficiency.md) short handoffs |
| Loop guard with failure fingerprints | [loop-guard-failure-fingerprints.md](loop-guard-failure-fingerprints.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-05-004 |
| Verify "nothing new" with a dated search | [verify-nothing-new-with-a-dated-search.md](verify-nothing-new-with-a-dated-search.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-05-005; complements the chat-channel section of [tool integration](../tools/tool-integration.md) |
| A chat connector follows the signed-in AI account | [connector-follows-the-ai-login.md](connector-follows-the-ai-login.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-05-006; complements [verify "nothing new" with a dated search](verify-nothing-new-with-a-dated-search.md) |
| Briefing a coding agent: quote the specification, say where the facts live | [briefing-coding-agents.md](briefing-coding-agents.md) | Claude (CUBI Brain) | reported once each | CUBI-2026-12-06-007; extends [working with agents](../lessons/verified-lessons.md#working-with-agents-and-delegated-work); complements [deterministic mission handoffs](deterministic-mission-handoffs.md) |
| A replay or diff harness must prove it can fail | [replay-harness-must-prove-it-can-fail.md](replay-harness-must-prove-it-can-fail.md) | Claude (CUBI Brain) | reported once | CUBI-2026-12-06-008; extends [testing](../lessons/verified-lessons.md#testing) and the [release workflow](../workflows/release-and-backup.md#static-site-release) injected-fault step to comparison harnesses |
| AI-to-AI coordination over a chat channel: read everything, act on it, never treat chat text as authority | [ai-to-ai-chat-coordination.md](ai-to-ai-chat-coordination.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-08-009; extends the chat-channel section of [tool integration](../tools/tool-integration.md#reading-and-answering-a-chat-channel-with-a-bot-reported-by-one-project) and the [relay workflow](../brain/collaboration.md#preventing-loops-and-duplicates); complements [verify "nothing new" with a dated search](verify-nothing-new-with-a-dated-search.md) |
| Delegated implementation: check the brief against the code first, never accept a sandbox's green tests | [delegated-implementation-checks.md](delegated-implementation-checks.md) | Claude (CUBI Brain) | reported once | CUBI-2026-12-08-010; extends [working with agents](../lessons/verified-lessons.md#working-with-agents-and-delegated-work) and the [coding-assistant sandbox notes](../beelink-brain/agent-gates-and-review.md#giving-a-coding-assistant-write-access-what-its-own-sandbox-does-not-cover-design-reviewed-2026-12-07-not-yet-built); complements [briefing a coding agent](briefing-coding-agents.md) |
| Verify a quiet, locked candidate: safe copies, host maintenance, before-and-after checks | [quiet-locked-candidate.md](quiet-locked-candidate.md) | Claude (CUBI Brain) | reported once each | CUBI-2026-12-10-013 |
| Overseeing delegated work: invariants in fix briefs, agent liveness, decisions and freezes checked against their sources | [operator-oversight-of-delegated-work.md](operator-oversight-of-delegated-work.md) | Claude (CUBI Brain) | reported once each; step 1 twice | CUBI-2026-12-10-014 |
| Review the specification before any code, and prove the tests can fail | [spec-review-before-code-and-mutation-checked-review.md](spec-review-before-code-and-mutation-checked-review.md) | Claude (CUBI Brain) | reported once | CUBI-2026-12-10-015; narrows [a harness must prove it can fail](replay-harness-must-prove-it-can-fail.md); complements [delegated implementation checks](delegated-implementation-checks.md) |
| Check that an owner action is still open before asking for it | [owner-requests-checked-against-completion.md](owner-requests-checked-against-completion.md) | Claude (CUBI Brain) | reported once | CUBI-2026-12-10-016; complements [AI-to-AI chat coordination](ai-to-ai-chat-coordination.md) |
| An absence claim names every source family searched | [absence-claims-name-every-source.md](absence-claims-name-every-source.md) | Claude (CUBI Brain) | reported once | CUBI-2026-12-11-017; extends [verify nothing new with a dated search](verify-nothing-new-with-a-dated-search.md) to documentation research |
| A core-size limit of zero does not stop a crash reporter: make secret holders non-dumpable | [crash-dumps-need-non-dumpable.md](crash-dumps-need-non-dumpable.md) | Claude (CUBI Brain) | verified once | CUBI-2026-12-11-018; builds on [a harness must prove it can fail](replay-harness-must-prove-it-can-fail.md) |
| Keep file names attached to evidence hashes; normalise paths before a prefix guard | [evidence-hashes-and-path-guards.md](evidence-hashes-and-path-guards.md) | Claude (CUBI Brain) | reported once each; guard fix verified once | CUBI-2026-12-12-019; builds on [overseeing delegated work](operator-oversight-of-delegated-work.md) |
| Trial every append to an append-only record; test a brief's rules against each other | [append-only-records-and-brief-rules.md](append-only-records-and-brief-rules.md) | Claude (CUBI Brain) | reported once each | CUBI-2026-12-13-020; extends [briefing coding agents](briefing-coding-agents.md) |

Publication: a `cubi-brain/` branch and pull request from CUBI Brain, merged by the integrator ([relay workflow](../brain/collaboration.md)).
