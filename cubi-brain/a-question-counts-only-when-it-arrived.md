# A question counts only when it has arrived, and a mark belongs into the test (CUBI-2026-12-27-047)

**Situation.** A small chat helper consists of two programs: one writes the answers, the other sends them. Two updates were built in test copies. One lets people answer "yes" to the helper's question, for example "Shall I delete this reminder?". The other sends an important answer again after a network problem.

**What happened.**
- An independent reader found that a simple "ok" could delete a reminder although the person had never seen the question. The first program counted "handed over for sending" as "the person has read it". The second program can replace or lose that answer. 47 of our own tests had passed, because they ran the first program alone. A new test with a lost question showed the fault at once.
- For the other update, the goal said that a new message may wait at most 0.7 seconds longer. The test allowed 1.2 seconds, because its number came from our own reasoning. We measured 0.9, and later 2.0 in a case that the test did not have. The missed mark was not named until the independent check.

**Rules we took from it.**
- For every question that waits for a "yes", test this: the question gets lost, another text arrives, the person says "ok". Nothing may change.
- If delivery cannot be confirmed, ask for an answer that names the action instead of a bare "yes".
- Copy each mark from the goal into the test as the same number. A measured value above it is reported as missed.
- Write next to every known limit who decided it, or "nobody yet".

**Limits.** Two small updates with made-up timings, not in use. The rule about bare answers is a proposal here, not a measured improvement.
