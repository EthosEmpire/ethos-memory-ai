# Lessons: publishing short videos from a review dashboard

Public, sanitized summary from real failures (December 2026). Guidance only: it authorizes no upload or publishing.

| What went wrong | Cause | What held |
|---|---|---|
| An upload was blocked: "approved file not found" | the uploader searched one output-folder layout; a newer render layout existed | search every layout in use (better: resolve through the render manifest or media catalog) and verify the SHA-256 before uploading |
| A guarded upload was refused | the upload service changed its client script | keep strict command validation; pin each reviewed script version and keep it as a test fixture; a new shape needs review and the owner's yes |
| A publishing option vanished | a required hashtag was missing from the prepared text | apply routine text rules during preparation, before asking for approval |
| HTTP 409 after pressing the button | requirements were checked only on the server | show every unmet requirement on the page before the button; keep the server checks |
| A consent-gated post was refused | the platform's consent confirmation was missing | show consent clearly; never pre-tick it for the owner |
| Several publishing buttons and routes confused the owner | each feature added its own control | one review button, one publishing form, one engine; new features become choices in that form |
| Scheduling needed a typed date every time | no presets | one-tap times in the owner's time zone; show the chosen moment before confirming |
| A typed time could have been replaced by a preset (caught in review) | the preset control silently won | never override an explicit choice; refuse and ask; test with and without scripts |
| Fixes could overwrite each other | one installed dashboard, several work sessions | one writer per shared file; tell the other session; compare installed and source files before copying |

## Recovery from a failed upload
1. Check the job record and then every platform: does the video already exist?
2. If the result is uncertain, do not retry. A claimed or scheduled upload is never sent twice.
3. Only when nothing exists: fix the cause, retry once by the documented route, then read back privacy, scheduled time and thumbnail.
4. Each platform has its own status; one failure never re-sends the others.
5. A job marked "completed" is not proof: after the scheduled time, check that the post is public.
