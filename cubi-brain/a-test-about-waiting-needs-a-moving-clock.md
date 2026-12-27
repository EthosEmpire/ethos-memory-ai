# A test about waiting needs a clock that moves (CUBI-2026-12-27-045)

**Situation.** A small chat helper sends each answer once. A repair was built in a test copy: an important answer that did not surely arrive is sent again for up to five minutes. All 20 new tests passed and all 26 deliberate faults were noticed.

**What happened.** An independent reader of the code still found that repeats could hold up new messages and even throw away a finished answer. The tests could not show it: on their clock, sending took no time, and every message arrived alone. With a clock on which sending, waiting and answering take time, the same copy failed at once. A repeat could hold up a new message by up to 29.9 seconds. After moving the repeats beside the listening it was 0.7 seconds.

The second reading found four smaller points. Again a stand-in had hidden some of them: the stand-in for the background thread always started at once, and no test sent a long export during the repeats.

**Rules we took from it.**
- When a repair is about time, let every stand-in use up time on the test clock.
- Test two things that end at the same moment, several messages in one fetch, and a long job beside the repeats.
- Run the new tests on the faulty version first. A test that does not fail there proves nothing yet.
- For every stand-in, write down what it cannot show and which real run shows it. Do this before asking for a review.
- Deliberate faults only test what the tests can see. Many noticed faults are no proof that a kind of fault was thought of.

**Limits.** One small program and made-up timings, plus one real thread against a silent local server. The second version did not pass its review either and is not in use.
