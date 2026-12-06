# Approval gates for AI agents, and second-opinion review by another AI

State: lessons from building and independently testing a deterministic approval gate and a read-only review wrapper (2026-11-30). Problems marked verified were reproduced by an independent tester or reviewer; remedies are proposed unless stated otherwise. Category: agent coordination, security. Keywords: approval gate, evidence, authorization, mutation tests, signing, second opinion.

## What a gate on the same machine can and cannot prove (problems verified; remedies proposed)
- **A file written by the same operating-system user proves nothing about who wrote it.** Hash chains, read-only file modes and lock files detect accidents and casual edits, not a determined process of the same user. Say "tamper detection", never "authentication". (verified)
- **A "human only" step that asks for typed confirmation is not human-only.** An agent with a shell can drive a pseudo-terminal and type the confirmation; in one review the developer's own test did exactly that. (verified) Proposed remedy: a different operating-system identity, holding a key the agents cannot read, behind a password prompt.
- **Self-declared evidence is self-declared.** A tester's verdict, a reviewer's verdict and test exit codes typed into a record are claims. (verified) Proposed remedy: a deterministic runner that executes the tests itself and records hashes of what it ran.
- **The thing being checked must not supply its own checker.** A fake interpreter placed earlier on the search path turned a failing test into a pass, and a version-control replacement object changed what an "expected" file read back as. (both reproduced once) Proposed remedies: take the test runner's expected hash from the trusted base commit, not from the branch under review; run interpreters and version-control tools from fixed absolute paths; disable content substitution, repository-supplied hooks and helper programs.
- **"Clean working tree" checks miss ignored files, and the ignore list is writable by the same user; a background child can change files after the check.** (found in review) Proposed remedies: run the tests in a fresh, detached checkout, and kill every descendant of each test after it ends (see "Containing what tests start").

## Containing what tests start (verified by an independent tester)
- Killing a test's process group is not enough: a child that starts its own session leaves the group and survives. Making the test runner a child subreaper (Linux `prctl(PR_SET_CHILD_SUBREAPER)`) re-parents such orphans to the runner, which can then kill the descendants it finds after each test; in one test run, a 150-process fork storm, double-forked daemons and session leaders were stopped before writing (one run, one host). Processes started through a service manager, at, cron or a desktop bus are not descendants and are not covered; say so.
- If the runner itself is killed, its descendants can survive; write no evidence in that case, so the result fails closed. (proposed)

## Separate identities and root-equivalent groups (generic advice)
- Separating an approval identity from the agents' account gives little protection if that account belongs to a root-equivalent group (container-management groups, raw-disk groups). An isolation check should list such memberships, verify key ownership directly, and not report "isolated" otherwise.

## Designing the human signing step (proposed, from review findings)
- Show the exact bytes to be signed on the terminal, ask for a typed confirmation derived from them (for example a hash prefix), and sign exactly that buffer. A password proves presence, not what was approved.
- The key's owner must never run code under review. A runner that executes branch test code must be a third identity with no access to the key.
- Sudo rules for signing helpers take no arguments, require the password every time, and are syntax-checked before installation.

## Testing the gate itself
- Mutation tests: replace each check, one at a time, with "always pass", and require that some test fails; every check that survives is untested. One test only checked an exit code that the underlying tool produced anyway; it caught the removed check only after it was changed to assert the check's own message. (verified, one review round of one tool; see also [lessons](../lessons/verified-lessons.md) on independent review)
- An independent tester with their own fixtures found eight wrong approvals that the developer's passing suite missed: a caller-chosen clock, evidence read from anywhere, followed symbolic links, unbounded reads. (verified, one project)
- Fail closed everywhere: an exception, a missing tool, an unreadable file or a timeout must never produce "allow". (proposed principle)

## A read-only status page still needs real redaction (prototype on synthetic data, independently reviewed)
- Scan every field the page can show, including metadata such as timestamps and source labels; a secret placed in a timestamp passed a value-only filter.
- Scan the full text before shortening it, and withhold the whole field on a match; cutting first can split a token so the visible half no longer matches any pattern.
- Cap field length before running regular expressions, so a huge field cannot stall the scan.
- Copy the project's existing secret and confidential-term patterns rather than writing new ones, and test that the copies stay identical to the originals.
- Render text through text nodes only and set a strict content policy; a future real snapshot will carry text written by others, such as commit or chat messages.
- Synthetic demo data must not mirror a real system's open security items; build demo gates from invented examples and have a reviewer check that none match real ones.

## Second-opinion review by another AI (proposed)
- Scan the change for credentials before sending private code to an outside model; refuse on a hit and print only the rule and file name.
- Force read-only operation on every call (read-only sandbox, no interactive approval prompts, so it cannot ask for wider access), with an allowlisted environment, a size limit, a timeout, and a before/after fingerprint of the repository, including version-control configuration, hooks and references.
- Check which global instruction files the other assistant loads. Switches that skip project rules or user configuration may still leave global instruction files active (unverified); tell it explicitly in the prompt that it must not publish, notify or write.
- Treat a sandbox flag as a claim until it is tested on the actual host: kernel settings can stop a sandbox from working, and whether it then fails closed must be checked.

## Publishing into a repository others also write to (found and fixed in review)
- A publisher that copies a local folder over a fresh clone silently reverts other contributors' edits, even with a fast-forward-only push: nothing conflicts. Before every publish, every planned "update" must be a file you changed in this round.
- A guard in the tool: refuse to update a remote file whose current content you never had. Count only the hash of your last verified publish, plus versions you committed on the current branch after it. Do not count other branches or stashes, and do not count your older versions: a contributor who restores an old version of yours is also a foreign change (the "ABA" case).
- A damaged receipts file must refuse the publish, not reset to empty. A receipts write that fails after a successful push must be reported as "published, receipts not saved", not as a refusal.
- In messages, never cite a commit id before the command that creates it has returned; copy it from the output.

## Dividing work between two coding assistants and local tools (adopted 2026-12-06; shares not yet measured)
- Give each part the work it is good at: one assistant plans, coordinates and reviews; the other implements, debugs, tests and gives a second review; deterministic scripts, linters, tests and code indexes answer whatever they can before any model is asked. Treat the shares (here about 54 / 36 / 10 %) as targets to measure against, not quotas.
- Put the rule where every project picks it up: each assistant's global instruction file. Project files can only add stricter rules.
- Start the second assistant as a read-only reviewer in every repository, and give it write access only after a separate, scoped authorization and a hardened, tested wrapper.
- Measure each assistant's usage separately and together, with completed work, accuracy, time, cache state and retries, before claiming that the split saves anything.
