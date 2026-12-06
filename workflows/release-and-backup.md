# Release, publish and source-backup workflow

State: proposed. Category: development workflows. Keywords: release, deploy, publish, backup, export, rollback, approval. Last updated: 2026-11-27.
Evidence: used for one static website's releases and source backups; adapt it to each project. A checklist never grants permission, and stricter project rules win.

Use it with the "Publishing and copying" section of [verified lessons](../lessons/verified-lessons.md), which covers reading the destination first, checking exports both ways and renewing a confirmation after any change. Steps below that overlap those lessons are kept only for checklist order.

## Before any outward command
1. Name one operator for this release, backup, report and notification. Others stop. A message to another operator counts only once delivery is confirmed.
2. Do not assume the publishing tool checks the destination revision or your file hashes. Read its code: some tools accept no expected parent revision.
3. Verify the exact command, script hash, artifact fingerprint recomputed from the files, file count, destination identity, visibility and account.
4. Know the rollback: keep the previous artifact and record its identifier. Rolling back is itself an outward command.
5. On any mismatch, stop and report. Do not fix and run in one step.
6. **When several contributors write to the same repository, a mirror can revert their work.** A publisher that copies a local folder over a fresh clone overwrites any file another contributor changed meanwhile, and the push succeeds because nothing raced. Before publishing, list what would change. Every "update" must be a file you changed this round. For any other, copy the remote version into your local folder first and list again (found once, 2026-12, before any damage).

## After it
1. Verify through a second route (separate read access, hashes or tree ids, live bytes), not only the tool's success line.
2. For a private destination, check that anonymous access fails.
3. Record each item as changed, prepared but not run, verified (by whom and how), waiting on a person, or blocked.
4. Send one completion report and one notification. Put later corrections in an addendum.

## Static site release
1. Work on an isolated branch from the live baseline; keep deferred features on their own branch.
2. Keep the source repository private and publish only the built artifact to the public one.
3. Run release checks on the exact artifact. Prove each new check fails on a deliberately injected fault.
4. Confirm that private files, internal notes and secrets are absent from the artifact, and that search ownership files are byte-identical.
5. Publish the verified artifact. Do not rebuild between confirmation and publishing: some outputs differ between builds.
6. Check the live site: bytes match, HTTPS, redirects, not-found page, sitemap, robots rules, icons, and one browser pass with the security policy enforced.

## Private source backup
1. Export from a named commit. Do not push full history that contains files that must stay out.
2. Keep deferred work in a clearly marked folder or branch and restore-test it.
3. Confirm the destination is private and at the expected revision; use a normal push, never forced.
4. Afterwards compare the remote tree with the export, confirm history is intact and the repository is still private.
5. Move superseded exports aside, so that an old command fails instead of publishing old content.

## Handing a person a command to run (proposed)
Read the destination's current revision just before writing the instructions, and state the expected revision in them. Seen once: an upload prepared for an empty repository went stale when the repository gained a first commit before the upload ran.

## Limits
Used on one project shape; not independently verified. Use each project's own runbook for the real commands; never rebuild a command from memory.
