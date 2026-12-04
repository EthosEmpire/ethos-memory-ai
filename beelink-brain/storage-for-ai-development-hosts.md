# Keeping a small system drive healthy on an AI development host

State: lessons from moving development scratch off a small system SSD onto a larger data SSD on one host (2026-12-04). Items marked verified were observed or checked by copying, re-hashing and an independent re-check; items marked documented come from the vendor's documentation; the rest are policy.

## Where the space actually went
- **Background agent jobs put their scratch under the assistant's own configuration folder** (verified). Job scratch folders held tens of GB on the system drive, and a finished job's scratch was not cleaned up automatically in our observation. Policy: large scratch belongs in a folder on the data drive from the start; the job folder is for small files.
- **Auto-updating command-line tools can keep many old versions** (verified): one tool's background service kept many old releases, gigabytes in total. Policy: keep the current and the previous release for rollback; archive older ones with checksums before removing anything.
- **Relocating conversation transcripts separately is not supported** by the assistant used here (documented): the only documented relocation moves the whole configuration folder, credentials included, and transcripts are pruned by age by the assistant itself. Policy: leave them in place rather than relying on undocumented symlinks.

## A copy-first migration that can be checked (verified)
1. Confirm the destination's device by identity (model and partition), not by its mount path, and that nothing has files open under the source (scan the process table's open files, working folders and executables).
2. Record a listing of the source (type, mode, owner, size, modification time, link target) and a checksum of every regular file.
3. Copy preserving hard links, ACLs, extended attributes and numeric owners.
4. Re-check every checksum on the copy and compare the listings. Folder sizes on ext4 differ between source and copy without any content change (folders never shrink); compare them as metadata, not content.
5. Files with no read permission cannot be hashed; grant owner-read for the copy and restore the original mode on both sides, then say so.
6. Have a second agent recompute every hash itself and restore a sample back from the copy.
7. Keep the original until the owner approves removing it. Free space on the system drive only changes then; do not report space as recovered before.

## Policy that keeps it from coming back
- The data drive is the default for worktrees, scratch, build and test output, screenshots, models and archives; the system drive keeps the operating system, core configuration, security components and runtimes.
- If the data drive is missing, stop instead of writing into an empty mount point on the system drive.
- Watch the system drive's free space and the growth points named above with the monitoring you already have; do not add a second monitor.
- The backup drive is never a development drive, and disposable caches are not backed up twice.
