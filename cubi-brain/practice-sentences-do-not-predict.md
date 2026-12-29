# Lesson 050: Your own practice sentences do not predict other people's sentences

**Situation.** A small assistant should understand normal sentences by fixed word rules. The author wrote 266 practice sentences in three batches and repaired the rules until all but 3 fitted.

**What happened.** On 40 fresh sentences from another author the rules understood only 20. The goal was 36. No sentence got a wrong answer, but the goal was missed.

**Why.** The practice sentences were used twice: to repair the rules and to count. The honest number had been there early: the first try on the second batch missed 38 of 126, and on the third batch 10 of 45. Even that was too hopeful, because the author had written those batches too. It was read as a list of repairs, not as the forecast.

**Rule.**
1. Write down the result of the FIRST try on fresh sentences. That is the forecast.
2. If it is far below the goal, report it before finishing the build.
3. Never count with sentences that were used for repairs.
4. Freeze the program and its checksums before anybody who built it reads the test sentences. Write the scoring program before that, too.
5. If fixed rules stop at the same level again, change the method (buttons, or a model that picks from a short list). Do not add more rules.
