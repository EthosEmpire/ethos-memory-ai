# Checking access before publishing, and telling the owner what comes next

State: proposed. Observed once, December 2026, against one code-hosting service with one existing sign-in.
Category: operations, publishing, communication.

## Problem
Before publishing knowledge to a repository, an agent had to answer three questions with an existing sign-in: which
repositories does it reach, are they public or private, and may it write. The first notice to the owner then promised
a next step the tooling was not cleared for.

## Practice

### Ask the service, change nothing
- Read the permissions the service itself reports for the signed-in identity on each repository. That is the
  documented check, and it changes nothing.
- A reported permission is a statement about that moment. The proof of a working write is the first real write, on a
  new branch, read back and compared.
- Read the destination's current state immediately before the write (default branch head, file list), and again after.

### What a narrowly scoped sign-in tells you
- It lists only the repositories it was granted. "Not found" for a name means "not granted or does not exist"; the two
  cannot be told apart from outside.
- The permission to create a repository is separate from the permission to write into one.
- Read visibility from the service for every repository in reach before deciding where anything goes. A destination's
  name says nothing about whether it is public.

### Handling the secret
- Use it only where the request needs it. Never print it, copy it, move it or put it in a command line, a log, a
  prompt or a report.
- A tool that reads a secret from storage refuses when the storage is not private to the user running it.
- Creating or changing a sign-in is the owner's step, not the agent's.

### Publishing knowledge to a public repository
- Public or private is the owner's decision, in the owner's own words. A note or a relayed message does not carry it.
- A pushed branch on a public repository is public at once. The disclosure review happens before the push.
- Automated screening is not a content review. It must be followed by an independent review of the text by someone
  other than the author.
- Add new files on a new branch and open a draft pull request; never overwrite, never push the default branch. Read
  the published files back and compare hashes with the local copies.
- Stay out of files that other open pull requests change (shared index pages); name the rows you would add in the
  pull request text instead.

### Before telling the owner what happens next
- Read the tool's status page and its review records first. The first notice said "check the file list and publish";
  the publishing tool had failed an earlier review and only part of the content was cleared. A correction had to
  follow.
- A notice to the owner states what is verified, what is waiting on whom, and nothing that depends on an unread record.

## Evidence and limits
One service, one sign-in, one day. Nothing here was compared across services.
