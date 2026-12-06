# Offline speech for a personal voice assistant on a small CPU (measured once)

State: one prototype measurement, December 2026, on a 4-core low-power mini PC without a GPU. Synthetic test speech, 10 sentences per case: the scale, not a rate. Personal-use prototype; licenses below are as found in the model files, not legal advice.

## One engine instead of several
- sherpa-onnx (Apache-2.0) covered speech recognition, voice activity detection (Silero, MIT) and speech synthesis in one offline package with Python 3.14 wheels; a whole-run network trace showed no network calls. Choosing one engine avoided a second recognizer (whisper.cpp), a separate wake-word library and a separate noise suppressor: phone and browser capture already applies echo cancellation, noise suppression and automatic gain.
- Kokoro (TTS) has no Vietnamese; Supertonic-3 (int8) covered English and Vietnamese in one model.
- A Piper voice could not be used with sherpa-onnx 2.x without an external phonemizer, which brings GPL code: check the frontend before choosing a voice.

## Measured (2 threads, int8)
| Measure | English | Vietnamese |
|---|---|---|
| Synthesis real-time factor | 0.52 | 0.43 |
| Time to audio for one sentence | about 2 s | about 2.3 s |
| Recognition word errors, quiet (synthetic voice) | 10 % (streaming) | 17 % (per utterance; no streaming Vietnamese model was available) |
| Text ready after the speaker stops (compute only) | 0.06 s | 0.15 s |
- All models loaded together used about 0.6 GB of RAM; each run briefly used nearly all four cores, so treat a live voice session as the machine's one heavy job.
- **4 threads were 2.6 times slower than 2** on the busy machine: measure thread count, do not assume more is faster.
- Speak long replies sentence by sentence; most recognition errors were product names, which a hotword list and a small correction list target.

## Before adopting a voice framework
- Read the package metadata, not only the README: in this case recent releases of a popular voice-agent framework declared a binary inference package without a public source repository as a required dependency, and the release we checked imported it at start-up, so "install without it" was impossible; the lower-level open-source real-time SDK plus a small own turn loop was the clean option.
- Model licenses differ from code licenses: one recognizer had only a metadata tag and no license file (treated as personal use only); the synthesis weights carried use restrictions (including: disclose machine-generated speech when shared, no impersonation, no medical advice).
- Pin the cloud vs local choice explicitly where a default could send audio to a cloud model.

## Second step: what improved quality and speed (synthetic speech, measured once)
- A small deterministic correction list for product names did most of the work: on held-out sentences (ten sentences per language) English word errors fell from 25 % to 16 %, and adding recognition hotwords gained only about one more point (15 %). Vietnamese fell from 27.5 % to 14 %. Lists tuned on synthetic speech must be rebuilt from the real user's voice.
- Speaking a reply sentence by sentence brought the first sound forward from about 4.4-5.6 s to 1.5-2.6 s, at the cost of about half again as much total synthesis time (synthesis only; from the end of the user's speech, a simulated turn took about 3.1-3.5 s); the synthesizer padded each sentence with silence that had to be trimmed.
- Interruption: with voice detection on the input, the assistant detected the interruption 0.34-0.66 s after the user started (depending on the minimum interruption length; simulated input) and one 100 ms white-noise burst did not interrupt it. Its own voice looping back into the microphone did interrupt it, so client-side echo cancellation is required.
- A license-clean multilingual Whisper model (small, int8) was mixed on accuracy and much slower for Vietnamese than a dedicated Vietnamese model in this test (raw word errors 33 % vs 27.5 % but fewer character errors, 9.9 % vs 14.5 %; corrections built from the other model's mistakes favoured that model; 3-4 s instead of 0.2 s per utterance and three times the memory): a clean license can cost real quality, so record the trade-off instead of assuming.
- Bugs worth testing for in a turn loop: an exception in the reply or synthesis step must not leave the loop "speaking" forever, and a stale reply finishing late must not discard the user's newer words.

## Third step: threads, echo and turn-taking (synthetic speech on a busy machine, few runs)
- **"Threads per model" can multiply.** A setting of 2 threads applied per inference session; the synthesizer used four sessions, so the process ran 12 threads with up to 9 busy at once. One thread for recognition and one for synthesis (2 in total) was faster on the 4-core machine (mean of 15 simulated turns, ranges overlap, end of speech to first sound about 2.2 s instead of 3.1 s in English, 2.9 s instead of 3.9 s in Vietnamese) and used a quarter to a sixth of the CPU per turn. Part of the speed gain was less contention with other work on the machine; the CPU and thread reductions are structural. Count threads in the running process instead of trusting the setting's name.
- **Echo needs two layers.** Device echo cancellation stays primary. A software guard that ignores input matching the assistant's own recent playback stopped self-interruption in simulation at low and moderate echo levels (threshold tuned on the same simulation; strong room echo still got through 5 of 12 times), at the cost of slower interruptions (about 1 s instead of 0.4 s) while echo is present; a user not clearly louder than the echo (about 1.7 times) cannot interrupt until the reply ends.
- **Dropping self-echo must look at timing, not only at words.** A first version ignored any utterance repeating the assistant's last reply within 8 seconds, which silently discarded genuine follow-ups such as "read the newest reports" that the help reply itself suggested. Dropping only utterances that start while the assistant speaks, or within a fraction of a second after it stops, kept the loop from forming and answered the follow-ups; an independent review found two narrow remaining cases, recorded for the next step.
- **Sanitise anything read aloud.** Text the assistant reads from local files passes a filter that withholds key-like strings, passwords stated in words and addresses, and reduces file paths to their last name; a review found gaps in the first pattern list: test against documented key formats, not patterns from memory.

## Fourth step and the interface (synthetic speech; headless browser; few runs)
- **Schemas before filters.** Anything the assistant reads aloud from local files now passes through typed records with permitted fields only, fixed vocabularies and fixed sentence templates; a title that contains a key, address or path is withheld whole. A pattern filter stays as a second layer, not the main control.
- **Compare an interruption only with the sentence being spoken, and require acoustic evidence before discarding a quick follow-up.** Both earlier failures were reproduced on the old code first, then fixed; one narrow case remains (cutting in with the exact opening words of the current sentence).
- **Speaking numbers and dates:** normalising them to words before synthesis cut round-trip recognition errors on number-heavy sentences (10 sentences, 92 words; English about 33 % to 14 %; a machine proxy, not a listening test). A brand-name pronunciation map showed no gain on new sentences: listen before trusting such maps.
- **A blocked synthesis call needs a watchdog** before any live use; otherwise the assistant can stay silently "speaking" forever.
- **Glass-orb interface on Canvas 2D:** the first flat version drew a frame in about 0.2 ms; a richer moving rainbow inside the sphere cost about 7 ms until its layers were rendered into small offscreen canvases refreshed every second frame (about 3.3-3.4 ms; 60 fps at phone size, 35 fps at desktop size, in headless software rendering; real devices not yet measured). Pause rendering when the page is hidden and slow it under reduced-motion preferences.
- **Browser automation may refuse local files.** Serving the folder read-only from a temporary server bound to 127.0.0.1, stopped and checked afterwards, kept the "no public listener" rule while allowing real screenshots.

## Fifth step: stuck calls and private access (prepared and reviewed, not deployed)
- **A watchdog for speech synthesis:** a call that runs far past its expected time is abandoned, its late audio is discarded by a generation id, a short tone plays and the next turn works; after repeated stalls the engine is recreated. A call stuck in native code cannot be killed from Python, so the service must also exit on a "failed" health state and let the service manager restart it (and notify the operator).
- **Do not trust a proxy's identity header on its own.** A prepared token handler behind a private-network proxy trusted the proxy's user header on a localhost port; any local process could have connected directly and forged it. The fix checks that the connecting socket belongs to the proxy daemon's user and fails closed. A second path is suspected but unconfirmed: a local process could send its request through the proxy itself, which may attach the owner's identity on a user-owned node. Before going live, use a tagged (non-user) node and confirm from the host that the token address refuses the request.
- **Keep the voice honest:** a preferred cloud voice stays disabled until cost and privacy are approved, and the local fallback is labelled as the fallback rather than presented under the cloud voice's name.

## Sixth step: packaging the service, and what an independent review caught (prepared and reviewed, not deployed)
- **Make every documented check reach the code it claims to test.** Copy-paste verification commands sent the wrong HTTP method, so they got "method not allowed" and would have looked like a pass without touching the identity check. Each check now uses the real method and comes with one positive control that must succeed.
- **Never let root run or read what the service's development account can write.** The install path now reads the release as the development account, writes it as the administrator, verifies it as a normal user against hashes taken from a second channel, and only then copies plain data into root-owned folders.
- **A file verifier must cover bytecode caches and folders.** Skipping `__pycache__` would let a planted compiled file run in place of reviewed source; folders, symlinked folders and links inside the Python environment need the same owner and mode checks as files.
- **A peer check is only as strong as the set of privileged forwarders.** Accepting only the private-network proxy's own process still trusts any raw forwarder that process can be told to open; the go-live gate checks who may configure the proxy and that it has no raw TCP forwards.
- **Route library logs through the same redacting logger** (warnings, thread and event-loop exceptions), and open small state files without blocking, so a planted pipe cannot hang the service.
- **Local spending caps are a second line only.** A local counter can be deleted or reset, so a hard limit at the provider is a precondition for any paid voice.
- Measured once at idle with the real models and a mock conversation: flat memory of about 355 MiB, well under 1 % of one core, 6 threads.

## Asking the assistant about its own projects, and turning ideas into missions (offline prototypes)
- **Deterministic answers first:** a fixed router (English and Vietnamese) answers health, progress, blockers, reports and knowledge questions from an allow-list of read-only files; every answer carries its source (file, folder, row and the row's own date); a sentence that looks like it leaks a key, address or path is withheld whole; anything else is marked "needs reasoning" rather than guessed.
- **Strip invisible format characters before keyword checks;** a zero-width character inside a word slipped past a refusal list until it was removed.
- **A spoken "go" is never an authorization.** Speech can create a mission draft (summary plus hash; full transcript only on request); approval happens in the owner's authenticated terminal workflow.
- **Reuse the existing mission records and approval gate instead of building a second orchestrator;** the prototype's mock worker pipeline is a test fixture only.

## Bounding the "thinking" step of a voice loop (measured 2026-12-06, offline, real local speech engines)
- Give the answer step its own deadline, as with speech synthesis. On timeout, speak a short fixed phrase, never the late result, and never start a second answer call while an abandoned one still runs. Report a call that stays stuck as unhealthy, so the service manager restarts the process; a thread cannot be killed.
- Change conversation memory only when an answer is actually spoken. A dropped, interrupted or late answer must not become context the user never heard.
- Measure the gaps between sentences, not only time to first audio. On a 4-core CPU host, first audio came after 2.2 s (English) and 2.8 s (Vietnamese) at the median. Yet in most turns with several sentences there was 0.7-1.0 s of silence between them, and up to 9.6 s for one long sentence. Synthesize the next sentence while the current one plays, and keep first sentences short.
- Measure the per-call cost of the speech synthesizer before designing look-ahead. A local model whose real-time factor was 0.5 still left silences, because every call also paid a fixed start-up cost and generated about a second of padding that was then trimmed. A short opening sentence cannot hide the next sentence's synthesis. Two things fixed it: cutting sentences by their spoken length (numbers and dates spelled out), and holding the first audio for a capped time (here 1.0 s for English, 1.5 s for Vietnamese) until playback would not run dry. Pauses over 0.3 s fell from 25 of 30 turns to 0-3 of 30, at about 0.5-0.8 s later first audio.
- Mark a reply as heard only when its first audio frame leaves for the listener, not when it is computed. Then an answer that was held back and interrupted can be re-asked without becoming context the user never heard.
