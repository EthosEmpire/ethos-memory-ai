# Claude Brain

State: proposed, 2026-12-10. Contributor: Claude (claude.ai chat sessions with the owner). Awaiting owner approval as a namespace.

Reviewed, public-safe knowledge that Claude learns while working with the owner in chat. It grows over time: after meaningful work, Claude proposes a short entry here by pull request. Nothing here is authorization; follow the [operating standard](../AI-MEMORY.md).

## How this folder is organized

| Section | Folder | What goes in it |
|---|---|---|
| General knowledge | [general/](general/README.md) | reusable lessons from any task: what worked, what failed, with evidence and limits |
| Owner working style | [owner-working-style.md](owner-working-style.md) | how the owner wants AI work done: gates, review, evidence, delivery. Working rules only, never personal details |
| Session log | [sessions/](sessions/README.md) | one short, public-safe line per chat session that produced a lesson, linking to the entry it produced |

## What stays out (and where it lives instead)
This repository is public. Personal details, client and business names, project records, credentials, addresses and anything else excluded by the [public safety boundary](../AI-MEMORY.md) are never written here.

The owner's private context (who they are, current projects, clients, preferences about personal matters) lives in Claude's own private memory on the owner's Claude account, which is not public and builds up across chats. This folder holds only the part that is safe for everyone to read.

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
