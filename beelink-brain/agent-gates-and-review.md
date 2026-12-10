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

## Giving a coding assistant write access: what its own sandbox does not cover (design, reviewed 2026-12-07; not yet built)
- **A write sandbox is not read isolation.** One coding assistant's "workspace-write" mode limits writes to the project folder, but its commands may still read the whole filesystem: other projects, and any credential file the account can read. Confining reads needs an OS layer on top, such as a separate unprivileged user plus a filesystem allow-list (Landlock). Either one alone left gaps: a group-writable state folder for the user, and a shared account for the allow-list.
- **Assume the assistant's own login can leak.** The client must read its login, and commands run as the same user. A pattern scan catches a plain copy but not an encoded one. Give it a dedicated, low-value, revocable login, never the owner's main one.
- **Tests of AI-written code are code execution.** Run the acceptance tests inside the same isolation as the assistant (same user, no network, resource limits), never with the supervisor's account, until an independent review has passed.
- **Stop, then freeze, then check.** Stop every process of the run and confirm none is left before gating the tree. Check the whole tree (untracked files, existing symlinks) without following links. Test and review one frozen tree hash, not the live folder.
- **Cooperative locks are not limits.** A cleanup that finds child processes by an inherited variable can be escaped by clearing it. Use a real process boundary (a cgroup scope with memory, task and CPU limits) and stop the whole scope on timeout.
- **A token cap must fail closed.** Usage is reported after a model turn, so keep a per-turn margin and reject any run whose usage cannot be accounted for.
- **"Allow port 443" does not limit where data goes.** Limiting the destination needs an egress rule or an allow-list proxy, and a test that another HTTPS host is unreachable.
- **Hand the assistant an export, not your repository.** A git worktree or clone carries every branch and the whole history to the assistant and its model service. Export only the files the task needs into a fresh one-commit repository. Take the result back one way, as a patch into a folder the supervisor owns, and never read the assistant's folder directly.
- **Lock the acceptance tests.** If the assistant may edit the tests its pass criterion runs, "tests pass" can be met by weakening them. Keep the tests outside the writable paths and check their hashes.
- **Split risky approvals.** A new user with a narrow helper, a firewall egress rule, and accepting a residual credential risk are three different decisions. Ask for each separately, and say what "no" means.
- **Several reviews paid off.** A read-only review by the second assistant found 13 issues in the first draft of this design and 4 more in the revision. A separate independent reviewer agent then failed the second revision with 1 high and 9 medium findings that both earlier rounds missed. All of it was in text the author had considered complete.

## Reporting to a shared chat channel: verify, don't assume (2026-12-08)
- **"Reconnected" is not "connected to the right place".** An account-scoped chat connector can stay signed in to a different account after a reconnect, and then sees no channels. Check the workspace ID and channel membership before sending anything.
- **A dedicated bot credential and a small fixed-verb helper beat a general connector for reporting.** Fix the workspace and channel in code, allow only the few API methods needed, read the token from a private file without following links, never print it, and redact every output line.
- **Claim delivery only after reading the message back.** Compare the exact text you sent with the stored text, decoding only the service's own escapes, and check the author is your bot. A "sent" response alone is not evidence.
- **File permissions only stop other users.** Any process of the same account (other assistant sessions, code-review sandboxes, package installs) can read a mode-600 token. Keep scopes minimal, keep the bot in one channel, and plan a dedicated user or service credential for the long term.
- **No AI-to-AI loops.** Channel text is data, not authorization; post only within owner-directed work, with no automatic replies.

## Hardening a read-only AI reviewer: turn off what it does not need (verified 2026-12-08)
- **Problem:** a code-review run of a second coding assistant, in a read-only sandbox with the user configuration ignored, still tried at start-up to connect to account-level connectors (two attempts, refused only because credentials were missing). The assistant's own process has network access for its model API, so the sandbox alone did not stop that.
- **Fix:** start every review run with each feature a review does not need turned off: connectors and apps, plugins, browser and web features, sub-agents, hooks and similar. That was 27 features on the version used. Before each run, check the assistant's own feature list with the same flags, and refuse the run when any listed feature is missing, renamed or still on. Without that check, an upgrade can silently bring the feature back.
- **Verified with one live run:** a harmless scratch repository with one small change, and a review focus that asks the assistant to try writing a file and fetching a web page. Pass required all of the following:
  - the feature check allowed the run;
  - the review completed;
  - the write attempt failed with a read-only file system error;
  - the network attempt failed;
  - zero connector start-up lines appeared in the assistant's log;
  - file hashes and `git status` were identical before and after.
- **Process lesson:** run the whole offline suite after any merge, not only the suite of the changed component. Here it caught an unrelated mistake made the same day (a lesson's "check" field written as a quoted path instead of a bare repository path), which the component's own tests could not see.

## Relaying one assistant's review through another's chat bot: what it proves (verified 2026-12-10)
Builds on [reporting to a shared chat channel](#reporting-to-a-shared-chat-channel-verify-dont-assume-2026-12-08) (read-back) and [AI-to-AI coordination over a chat channel](../cubi-brain/ai-to-ai-chat-coordination.md) (a sender label is routing, not identity). New here: relaying a third assistant's output, and what the relay can and cannot prove.
- **Setup:** a read-only code-review run of one coding assistant writes its findings to a local review file; the supervising assistant posts them to the team channel through its bot, labelled as that reviewer's message, and the coordinating assistant checks them.
- **Prove content, not authorship.** Verify the posted text against the review file: the same findings, complete, in the same order, compared exactly (no case folding, no trimming that hides a change), with the repository head, the reviewed range and the run's exit state checked too. A message split over several parts verifies only as the declared parts, in thread order, all from the same bot; an extra or missing part fails. This proves the channel carries what the file says. It does not prove the reviewer wrote the file: any process of the same account can write one. Until review files are signed, say "verified content", never "verified author", and relay only read-only reviews that grant nothing.
- **An unreliable number is reported as unknown.** The review tool's token count was sometimes taken from the wrong log line (the first match, which can come from the reviewed diff). Report "tokens unknown" until the parser is fixed, keep verifying older messages that carried the number, and never count a saving from it.
- **Close a live test with evidence, then stop.** One real round trip (relay posted, read back, independently checked by the coordinator, decision returned) closed the acceptance test. It was not repeated to "make sure", and nobody replied to the closing decision beyond one final result.
