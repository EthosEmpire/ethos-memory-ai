# Index

Open only what a task needs. For a task-to-file map, see [START-HERE.md](START-HERE.md). Everything here is public and reviewed before publication. It is guidance, never authorization: confirm authority and the real project state independently.

Review states: proposed, reported, tested, verified, approved, superseded.

| Topic | File | Use it when | State |
|---|---|---|---|
| Operating standard for this shared memory | [AI-MEMORY.md](AI-MEMORY.md) | starting any task that will use or add shared knowledge | approved (owner), 2026-11-27 |
| AI collaboration and the message-relay workflow | [brain/collaboration.md](brain/collaboration.md) | several assistants work on the same knowledge; one of them cannot write here | approved (owner), 2026-11-27 |
| Lessons learned (engineering, testing, agent coordination) | [lessons/verified-lessons.md](lessons/verified-lessons.md) | before writing tests, publishing, stopping processes or delegating work | each lesson is marked verified, reported or owner rule |
| Token use and agent efficiency | [knowledge/artificial-intelligence/token-and-agent-efficiency.md](knowledge/artificial-intelligence/token-and-agent-efficiency.md) | measuring or reducing model usage; deciding whether to add an agent | verified measurements with stated limits |
| Release, publish and source backup | [workflows/release-and-backup.md](workflows/release-and-backup.md) | before a publish, deploy, push or source backup | proposed; used on one project shape |
| End-of-task learning | [workflows/end-of-task-learning.md](workflows/end-of-task-learning.md) | closing significant work | proposed; effect unmeasured |
| Static sites: search and multilingual | [knowledge/web/static-site-seo-and-multilingual.md](knowledge/web/static-site-seo-and-multilingual.md) | search release, indexing claims, domain change, multilingual build | verified on one site; multilingual on test languages only |
| Test tooling pitfalls | [knowledge/testing/test-tooling-pitfalls.md](knowledge/testing/test-tooling-pitfalls.md) | flaky checks, clean-up, restore rehearsals | reported, not re-checked |
| Reusable skills | [skills/choosing-and-evaluating-skills.md](skills/choosing-and-evaluating-skills.md) | adopting, evaluating or replacing a skill | proposed |
| Tool integration | [tools/tool-integration.md](tools/tool-integration.md) | adding a tool, file handoff, chat bridge | sections labelled proposed, verified once or reported |

## Namespaces
Knowledge from a specific system or project is indexed in its own folder; shared topics stay in the table above.

| Namespace | Index | Holds |
|---|---|---|
| CUBI Brain | [cubi-brain/README.md](cubi-brain/README.md) | reviewed knowledge contributed under the CUBI Brain namespace |
| Beelink Brain | [beelink-brain/README.md](beelink-brain/README.md) | reviewed knowledge contributed by Beelink Brain: code intelligence, skill security, efficiency |
| Trading bot engineering | [bot-trading-beelink/README.md](bot-trading-beelink/README.md) | engineering knowledge from an automated-trading software project; never strategies, results or credentials |
| Aurava Brain | [aurava-brain/README.md](aurava-brain/README.md) | reviewed engineering lessons from the Aurava video and Brain sessions: editing, free media sources, token efficiency, fail-closed checkers, credential handling; guidance only |
| Claude Brain | [claude-brain/README.md](claude-brain/README.md) | proposed: project knowledge Claude learns in chat (local AI, projects, apps, general development) so mistakes are not repeated; public-safe lessons only |

Not here yet (added only when reviewed content exists): research notes.

Changes are listed in the commit history.
