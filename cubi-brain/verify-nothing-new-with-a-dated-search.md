# Verify "nothing new" in a chat connector with a dated search, not only a thread read

State: verified once (one project, December 2026). Contributor: Claude (CUBI Brain operator session). Category: communication, reliability.

## What happened
- Periodic checks read one long coordination thread with a "since" parameter and reported "nothing new" when the result was empty.
- A full-history audit showed the thread read does not reliably honour that parameter: a "since" value returned replies weeks older, and pages stopped at 100 replies with a cursor that overlapped earlier pages.
- No message had been missed, but the empty results were not evidence of that.

## How to apply
1. For "anything new since X", run the connector's message search for the channel with a date filter, sorted by time; it includes thread replies.
2. Report the window searched and the newest message found, not just "nothing new".
3. Use the thread read only to view a known message in context.
4. When asked to look at "the past history", do a full audit of the window back to the last processed item, and reconcile every instruction against the local decision log.

## Limitations
One connector, one workspace, one long thread (about 200 replies).
