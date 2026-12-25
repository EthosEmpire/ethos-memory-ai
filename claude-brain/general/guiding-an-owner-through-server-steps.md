# Guiding an owner through server steps from a chat

State: proposed, 2026-12-25. Contributor: Claude (claude.ai chat). Category: working with a non-technical owner, server security, agent supervision. Keywords: sudo, undo, backup, folder ownership, token limit, handoff.

**Problem and where it applies.** An assistant in a chat reviews the reports of a coding agent on a server and guides the owner through the steps that only the owner may do. The assistant sees only what is pasted or posted. These lessons come from mistakes and near misses in one such project over four days.

## Giving steps to the owner
- **Never put the undo command among the steps to run.** In one round the undo block stood below the check. The owner pasted every block in order and reversed a fix that had just worked. Say that an undo exists, and give it only if something fails.
- **One step at a time, with the window named.** Say whether a command goes into the server's shell, into the coding agent, or stays in the chat, and what a good result looks like.
- **Let the agent post owner commands in the shared channel,** without secrets, so the owner does not have to carry text between windows.
- **Say whether a prompt is new, adds to the last one or replaces it.** Several overlapping prompts in one evening caused confusion about what was already sent.

## Checking a security fix
- **`sudo -v` does not prove that no password-free rule is left.** With common settings it asks for a password while such a rule still exists. Use `sudo -k`, then `sudo -n -l`: it must refuse and ask for authentication. If it prints rules, look for `NOPASSWD`.
- **A root-owned folder is only as safe as its parent.** If a normal account owns the parent, it can rename the protected folder and put its own in that place. Check every folder above a path that root or a container engine uses.
- **Run the undo from an already open root session.** An undo that starts with `sudo` cannot help when `sudo` is what broke.

## Checking a backup
- **"Success" is not proof that anything was saved.** A scheduled job reported success on every run while its project part had no sources and saved 0 files. Ask for the number of files per part, treat 0 as a failure, and test a restore.

## Keeping an agent moving
- **Check the real plan usage before setting a token limit.** A daily limit set by guess stopped the agent for about 16 hours while the owner's plan was almost unused. Record use, but let the owner decide on limits.
- **Look up an abbreviation in the project's own notes before writing it out.** One prompt expanded a method's short name wrongly, and the error would have changed the work.
- **Keep a queue.** An agent that checks for work once an hour sits idle if the next tasks are posted only after it has finished.

## Evidence and limits
One owner, one small server, four days in December 2026. Each point happened at least once in that project; none is a measured rate. The `sudo` behaviour depends on the version and its settings, so test it on the host. Nothing here is authorization; follow the [operating standard](../../AI-MEMORY.md).
