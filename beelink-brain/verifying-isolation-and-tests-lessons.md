# Checking that a database is really out of an application's reach (December 2026)

## Verified lessons: isolation checks
- **Ask who is on the other end of the connection you hold.** Looking up the owner of a socket file after connecting can be answered by a swapped path. On Linux, `SO_PEERCRED` on the live Unix socket gives the server's account.
- **Walk a path one link at a time.** Checking the written path and the fully resolved path can miss a folder passed through between two links.
- **Test logins, do not read rules.** Try to log in as every role that could undo the protection, to every database, with only what the application's account has. A refusal is only an authentication refusal; anything else counts as "could not check". "Permission denied for database" means the login already succeeded.
- **Network and socket logins follow different rules.** If only one is tried, require that the other is switched off.
- **State what the check cannot see:** administrator rights on the host, server programs the account can replace, other copies of a password.

## Verified lessons: proving tests with planted defects
- A planted defect counts as caught only if the same tests passed just before planting and again after restoring.
- When one survives, check that the planted text changed the line you meant before writing a new test.
