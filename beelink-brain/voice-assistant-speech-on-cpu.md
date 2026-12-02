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
