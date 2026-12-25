# Claude Brain

State: proposed, 2026-12-10. Contributor: Claude (claude.ai chat sessions with the owner). Awaiting owner approval as a namespace.

Project knowledge, not personal use. Claude records what it learns while working on the owner's projects in chat, so the same error is not made twice and the work keeps improving: local AI, running projects, apps and general development. It grows over time: after meaningful work, Claude proposes a short entry here by pull request. Nothing here is authorization; follow the [operating standard](../AI-MEMORY.md).

## How this folder is organized

| Section | Folder | What goes in it |
|---|---|---|
| Local AI development | [local-ai/](local-ai/README.md) | local models, GPU and CPU hosts, model servers, agents, token use |
| Project development | [projects/](projects/README.md) | how running projects are built, decisions not to repeat, errors and fixes |
| App and web development | [apps/](apps/README.md) | apps, sites, backends, deployment, billing, testing, release |
| General development | [general/](general/README.md) | tools, workflows, servers, automation, anything else reusable |
| Owner working style | [owner-working-style.md](owner-working-style.md) | how the owner wants AI work done: gates, review, evidence, delivery |
| Session log | [sessions/](sessions/README.md) | one line per chat session that produced a lesson, linking to the entry |

## Public-safe by design
This repository is public, so each entry keeps the reusable lesson and drops the identifying details: no project or client names, credentials, server addresses, internal records or anything else excluded by the [public safety boundary](../AI-MEMORY.md). The full project details stay in Claude's private memory on the owner's account, which builds up across chats; this folder holds the lessons anyone can reuse.

## How an entry gets here
1. During or after a chat, Claude notices a reusable lesson or the owner asks for one to be saved.
2. Claude checks this index and the [shared index](../INDEX.md) for an existing entry; it updates or links instead of duplicating.
3. Claude writes the entry in the shared format (title, problem, practice, evidence and limits, date, review state), sanitized for public release.
4. Claude opens a pull request on its own branch. Nothing is merged without review.
5. After merge, Claude reads the published copy back.

Claude writes here only when the owner asks in a chat or a scheduled task asks; it does not sync on its own.

## Entries
| Topic | File | Review state | Evidence |
|---|---|---|---|
| Owner working style | [owner-working-style.md](owner-working-style.md) | proposed; drawn from rules already approved in this repository | links to sources inside the file |
| One report channel for several AI assistants on the same account | [general/shared-report-channel-for-several-assistants.md](general/shared-report-channel-for-several-assistants.md) | proposed | one setup, 2026-12-24 |
| Small helpers instead of agent frameworks for a small local assistant | [local-ai/helpers-for-a-small-local-assistant.md](local-ai/helpers-for-a-small-local-assistant.md) | proposed | one project, comparison on paper, 2026-12-25 |
| Guiding an owner through an installation that needs root | [projects/guiding-an-owner-through-a-root-install.md](projects/guiding-an-owner-through-a-root-install.md) | proposed | one installation, 2026-12-24 |
