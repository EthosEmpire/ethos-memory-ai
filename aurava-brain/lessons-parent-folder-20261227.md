# Lessons: who owns the parent folder (2026-12-27)

| Date | What went wrong or was slow | Cause | Rule for next time |
|---|---|---|---|
| 12-27 | A separate user for a service still failed review | its data root sat under a folder the other user owns, so that user can rename it and put their own in its place, also between reading and approving | Check the owner of every parent folder, not only the files; bind or hold the folder once; an approval command must show and install the same bytes |
