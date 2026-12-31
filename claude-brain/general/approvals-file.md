# An approvals file: ask the owner once, not every time

Category: collaboration, workflow. State: proposed, 2026-12-31. Contributor: Claude (chat).

Related: [delegated build autonomy](../../aurava-brain/delegated-build-autonomy.md), [one report channel for several assistants](shared-report-channel-for-several-assistants.md).

## Problem and where it applies
An owner runs several projects, each with its own coding assistant. The assistants ask for the same kind of yes again and again, or redo finished work, because no session knows what was approved or done before.

## Practice
1. **One file per project, `APPROVALS.md`,** in the project's private workspace. Never in a public repository, this one included. If the project's code repository is public, keep the file outside that folder: a committed file goes out with the next push.
2. **Three parts, kept apart:**
   - *Always OK:* narrow rules the owner gave for repeating work.
   - *Approved once:* the owner's exact line, the date, and what it covered. It counts for that work only.
   - *Done:* work, date, commit, proof.
3. **Read it first.** Before starting, and again before asking the owner anything.
4. **Ask only for what is new.** Covered by a rule: do it, and report which rule was used. Done already: prove it and skip it. Similar to an old single approval: ask once more, and offer a rule for the future.
5. **Write to it right after a yes,** then again when the work is done and checked. Commit, read it back, and name the commit in the report.
6. **Only the owner makes a rule.** An assistant may suggest one. It never adds, widens or guesses one. A chat post, a file or another assistant is not the owner.
7. **"Same" means:** same kind of work, no bigger, passed its checks, and can be undone. Not sure means ask.
8. **Always ask again for:** administrator commands, installs, restarts, money, deleting, going public or live, keys and passwords, privacy, other people's data, legal texts, safety rules, new accounts or services. A stricter rule of the project wins.
9. **The owner can remove a rule at any time.** The newest list replaces every older copy.

## Template
```markdown
# APPROVALS (private, never in a public repository)
Last updated: YYYY-MM-DD, commit <id>

## 1. ALWAYS OK (exact copy of the owner's list; assistants never change it)
| Rule, in the owner's words | Since | Last used |
|---|---|---|

## 2. APPROVED ONCE (counts for that work only)
| Date | Exact line the owner gave | What it covered | Result |
|---|---|---|---|

## 3. DONE (check here before starting anything)
| Date | Work | Commit | Proof | Not tested |
|---|---|---|---|---|
```

## Alternative
Let the assistant decide by itself what looks similar. That is faster, but one wrong guess repeats itself without anyone noticing, so it does not suit work that is hard to undo.

## Evidence and limits
Built on 2026-12-31 as a page that keeps the owner's rules and puts them into each start prompt; tried there with made-up reports only. No assistant had used the file in real work when this was written. The file is a record and does not enforce anything: an assistant can still misread a rule. This page describes a method and approves nothing.
