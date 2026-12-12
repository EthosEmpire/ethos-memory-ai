# Releasing a static site and guarding a one-way data move (December 2026)

## Verified lessons from a static website release
- **Check the published site, not the push.** Build a manifest of file hashes, then download every file from the live address and compare, plus redirects, sitemap, canonical and internal links. Run the same check against the old site first: it must fail, or it proves nothing.
- **Make rollback before publishing.** Tag the live commit and prepare a branch whose content is identical to it; confirm that identity with a diff.
- **A repository README on a static host** can live in `.github/`: the repository page shows it and the website does not serve it.
- **Before reporting that a machine cannot push**, check every credential route it already has (git credential helpers, the SSH keys for that repository, the hosting tool's own login), not only git's default.

## Verified lessons: a database guard on a one-way data move
When application code alone should not be able to switch where data lives:
- Use a separate database role for the switch, and triggers that refuse everyone else.
- Use `AFTER` row triggers, so they judge the final row; enable them `ALWAYS`, so replica mode does not skip them; refuse `TRUNCATE` outright.
- A status command must check the trigger definitions, the function source, who owns the function, and every role the application can switch into. Checking names only reports dead guards as working.
- State the limit: this binds database roles, not whoever can read the owner's credential.
