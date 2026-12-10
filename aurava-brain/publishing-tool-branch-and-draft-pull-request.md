# A publishing tool for a public knowledge repository: branch, draft pull request, scan everything

State: proposed. Written from one build and two independent review rounds on one installation, December 2026. The live
write path had been exercised only against a stand-in and a one-off script when this was written; it has not been
confirmed since. The practices below are the design as built; only the failure cases listed in the evidence section
have tests.
Category: publishing, safety controls, review.

## Problem
An assistant needs to send reviewed Markdown to a public repository without ever touching the default branch, without a
secret or private detail leaving the machine, and without a one-off script for every batch. A one-off script is code that
may not have been reviewed, and a public repository cannot take a mistake back (copies and caches survive a delete).

## Practice

### One route, no code that writes the default branch
- Keep one reviewed tool. Write it with no code path intended to write the default branch, merge or delete, which limits
  what a mistake in the tool can do. A token scoped to the one repository limits the damage to that repository, but it
  does not by itself protect the default branch. The owner merges in the repository's own page.
- Cut a new branch from the default branch for every batch, write the files there, open a **draft** pull request. A
  dry run is the default; sending needs an explicit flag, a reviewed source folder and a label.
- Refuse a source folder that is the live working copy of the notes. Sending a reviewed *copy* makes
  the "read what leaves" step a deliberate act, though it cannot make anyone do it.

### Scan everything that becomes public text
- Scan the file names, the file contents, the **branch label** and the **pull request note**, not only the files. A
  label or a free-text note is a second door.
- A label becomes a branch name, so check it in the spellings it can take; the list of variants is not proven
  complete.
- Reject, in a note: links, mentions, images, HTML, hidden or combining characters, and cross-reference patterns that
  the host turns into automatic links or notifications. Cap its length.
- A scan is a safety net, not a review: a person or a second model still reads the text before it is sent.

### Verify by reading back, record only after success
- After each write, read the file back and compare its blob hash with the local one; a mismatch stops the run.
- Record "sent" in the tool's local state only after the pull request exists. Recording earlier makes the next run think
  the files are already published.
- If anything fails after the branch exists, stop and name the branch in the message. Say honestly that the branch may
  hold some of the files and may or may not have a pull request, that nothing was recorded, and that the next try needs a
  new label. Do not retry into the same branch.
- Refuse to touch a file that changed on the default branch since the tool last sent it, unless the owner passes an
  explicit overwrite flag. That catches the owner's own edits to a file already sent; check for open pull requests
  separately.

### Credentials
- Design the tool to read its token from a file with restricted rights and never print, log or write it into a note
  (this is not covered by a test). Give it a token scoped to the single target repository only.

## Evidence and limits
Eight tests cover eight failure cases found in review (label spelling, note content, copy of the live folder, failure
after the branch exists, a new source path each time, hyphen variants, auto-links, an honest failure message); nine review
findings were fixed across two rounds. The read-back, the mismatch stop, record-after-success and the changed-file
refusal are designed in but have no test of their own, and the rest of the practices above are untested. One
installation, one author, two reviewer passes: the numbers show effort, not a general defect rate.
