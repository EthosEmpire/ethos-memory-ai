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
