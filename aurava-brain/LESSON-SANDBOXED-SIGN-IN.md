# Sandboxed tools and rotating sign-ins

Lessons from running a command-line AI tool unattended inside a sandbox. Guidance only; it authorizes nothing.

## One-file mounts break saving

Many tools save a credential file by writing a new file and renaming it over the old one. If a sandbox mounts
only that one file, the rename fails because a mount point cannot be replaced. With one-use refresh tokens this is
costly: the server has already retired the old token, the new one is lost, and the next run reports that the token
was already used. A status command may still say "logged in".

What helps: keep sandboxed runs from renewing at all, and renew in a separate, locked step where saving works; or
mount a folder that holds only the credential. Rehearse the save offline with a stand-in server before trusting it.

## Tests can spend the real credential

When a tested path gains a new call that uses a real credential or service, older tests that already run that path
start using it too, and they still pass. Replace the call in the test module itself, and run the whole suite once
while the real resource is locked: anything that waits on the lock is a test that reaches it.

## If the sandbox cannot be confirmed stopped

Do not clean up or move the credential while a process that may still write it could be alive. Leave it in place,
record it, and recover after a restart or a fresh sign-in.
