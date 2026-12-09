# Free media and sound sources for a video agent

Guidance only; it authorizes nothing and grants no rights. Checked 2026-12-09. Provider terms change: read them again before relying on a line here.

## Rules that held up
- Search what you own, reuse it, only then acquire or generate, save once, document it.
- API access is not a publishing right. Record license, source, creator and SHA-256 for every file; start every file as not approved.
- One chosen file for a real need. No mass download, no automatic paid fallback.
- Keys live in private files read by the tool. Never in Markdown, a repository, chat, a report, a URL or a command line.
- Count free allowances yourself and stop before the provider has to.

## Providers (what was actually tried)
| Provider | Tried | Watch out |
|---|---|---|
| Soundza | search, removal list, download | file comes through a redirect to a storage host: allow that exact host and send it no key; check the removal list at least monthly; no standalone redistribution, no AI training; credit asked |
| SFXMint | search, one download | very small free download allowance; AI-made sounds are not CC0 |
| Openverse | image and audio search, one audio download; signed in (free OAuth client) with token renewal and a request ledger | confirm the license at the source; keep to CC0, public domain, CC BY; visible limits are one shared counter (100/min, 1000/day), a registered allowance was not visible in any header, so stay under the visible numbers |
| Wikimedia Commons | search, one picture | asks automated clients for a contact; use a role address, never a personal one |
| Pixabay | search, one clip | do not show a recognisable person as suffering from an ailment; cache searches 24 hours |
| GIPHY | search only | do not store files; ideas only without permission |

## Lessons
- Run the first live call only after an independent review of the downloader. Live behaviour still differed from the documentation twice (an unsupported query parameter, an unlisted file host); failing closed made both harmless.
- For uploads to a private library: new name every time, never overwrite, read back and compare hashes, and record the destination before uploading so a retry cannot make a second copy.
- A library full of files is not a library of cleared files. Count the rights status before saying material is available.
- A provider's "registered, higher limit" is a claim until a header shows it. Compare a signed with an unsigned call (a bogus token must get 401, the real one 200) and read the counters; a status endpoint that answers the same either way proves nothing. Keep your own ceilings under the numbers you can see, in a locked ledger shared by every session.
- A guard that refuses to send a file to an outside reviewer because it contains a credential field name is working as intended: do not rename or repackage the file; use an independent local reviewer instead and say so.
