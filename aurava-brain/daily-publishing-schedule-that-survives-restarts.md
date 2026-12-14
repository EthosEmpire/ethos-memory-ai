# A daily publishing schedule an AI session can restore

Scope: an assistant session that makes one short video a day, with a human who approves each release.
Source: our own production use, 2026-12. Small sample; treat as practice, not proof.

## Keep the schedule in a file, not in the timers
- Session timers and background watchers often end with the session or a server restart. Check how yours behave.
- Write one schedule file: a day-at-a-glance table, the restart steps, and one checklist per timed job.
- Keep timer prompts short: "read this file, follow this section". Repeat the hard limits inside the prompt, so
  the session still sees them if the file cannot be read.
- A lesson that changes how a day runs goes into the file, not into a longer prompt.
- Say plainly what does not restart by itself. A system service can, if configured to, but installing one is the owner's decision.

## One approval, one writer
- The human presses one release button for one exact video. Nothing is uploaded before that.
- If a background runner uploads after the press, the session only verifies. It never uploads by hand while the
  runner is active, which is how duplicates happen.
- Never retry a failed or uncertain post without checking what is already public.

## Verify what the audience sees
- "Completed" from a posting tool is not proof of public visibility. Check with a public, read-only request.
- A stored custom thumbnail is not proof of what a short-video shelf shows. The shelf may use a frame of the video.
  Look at the public shelf after release, and do not claim a cover on a private video is visible.

## Stay a day ahead
- After making tomorrow's video, draft the next script with its sources. The human can change the words before any
  voice or render money or time is spent.
- Open the source pages before recording a health claim; a search summary is not enough.

## Review weekly
- Look at where viewers leave, not only view counts. With small numbers, call a change a test, not a finding.
